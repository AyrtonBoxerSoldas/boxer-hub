# Mecanismo: ordem de separação automática (EXPEDIÇÃO vs. ALMOXARIFADO)

**Origem**: implementado no Monitor de Pedidos (Boxer Soldas), pedido do
Comercial em 03/12/2026. Este documento descreve o **conceito e a lógica**
de forma portável, para reaproveitar em outro sistema — não é a
documentação do Monitor em si (essa fica em `docs/README.md`).

**Status no sistema de origem**: implementado, `tsc`/testes passando, **ainda
não testado ao vivo contra uma escrita real** no ERP (Zen) — ver nota de
cautela no §5.

## 1. O problema que resolve

Depois que um pedido é aprovado/liberado, alguém no armazém precisa separar
fisicamente os itens. No ERP de origem (Zen) e em qualquer PCP parecido,
"separar fisicamente" é modelado como uma **ordem de separação** (picking
order) — um documento que diz a um conjunto de pessoas/perfil "separe estes
itens para esta venda". Esse ERP já tinha, antes deste mecanismo, **mais de
um perfil de separação cadastrado por critério de negócio** (ex.: perfis
diferentes para venda de marketplace vs. loja física) — ou seja, a ideia de
"rotear a ordem de separação para o setor certo por um critério" já era um
padrão nativo do ERP, só não existia ainda **automação** decidindo o perfil
certo no momento da aprovação.

Antes deste mecanismo, a ordem de separação era criada manualmente, pedido a
pedido, por alguém olhando o conteúdo do pedido e decidindo "isso vai para
expedição (máquinas) ou para o almoxarifado (peças)?".

## 2. Conceito, independente de qual ERP está por trás

1. Um pedido tem uma lista de itens, cada um com uma **categoria de
   produto** e um **código de produto**.
2. Existe uma regra de classificação **item a item**: um item é "tipo A"
   (no caso de origem, "máquina"/expedição) se:
   - sua categoria estiver numa lista fixa de categorias que sempre contam
     como tipo A, **OU**
   - seu código estiver numa lista fixa de exceções — itens que, por regra
     de negócio, sempre viajam junto do tipo A mesmo não sendo da categoria
     "natural" (ex.: consumíveis que sempre acompanham a máquina na
     expedição, não o almoxarifado de peças).
3. Existe uma regra de **agregação por pedido inteiro** (não por item): o
   pedido todo recebe o perfil "tipo A" se **pelo menos um item** do pedido
   for tipo A; só recebe o perfil "tipo B" quando **nenhum** item for tipo
   A. Ou seja, a prioridade é sempre do tipo A — um pedido misto nunca é
   dividido em duas ordens de separação, vai inteiro para o perfil mais
   "forte".
4. A decisão roda **no momento da aprovação do pedido**, depois que o
   status já avançou no ERP para "aprovado" — a ordem de separação é
   criada como um passo a mais, não como pré-requisito da aprovação.
5. **Falha ao criar a ordem de separação nunca desfaz a aprovação já
   concluída, nem bloqueia a liberação do pedido** — é tratada como
   "melhor esforço": registra o erro em auditoria/log para alguém criar a
   ordem manualmente depois, e segue o fluxo normal. A lógica inversa
   (desfazer a aprovação por causa de uma falha num passo secundário)
   deixaria o pedido num estado pior do que só faltar a ordem de separação.

## 3. Lógica, em pseudocódigo (função pura, sem I/O)

```
PERFIL_TIPO_A = <id do perfil de separação "tipo A" no ERP>
PERFIL_TIPO_B = <id do perfil de separação "tipo B" no ERP>

CATEGORIAS_TIPO_A = [<lista fixa de categorias que sempre contam como tipo A>]
CODIGOS_SEMPRE_TIPO_A = [<lista fixa de códigos — exceção que força tipo A
                          mesmo fora das categorias acima>]

function itemEhTipoA(item):
  if item.codigo in CODIGOS_SEMPRE_TIPO_A:
    return true
  return item.categoria in CATEGORIAS_TIPO_A

function determinarPerfilDoPedido(itens):
  if any(itemEhTipoA(item) for item in itens):
    return PERFIL_TIPO_A
  return PERFIL_TIPO_B
```

No sistema de origem (`src/lib/ordem-separacao-calculo.ts`), isso é
implementado como função pura, sem acesso a banco/rede — testável
isoladamente, chamada só depois de já ter os itens do pedido em mãos. Os
nomes reais usados lá:

```ts
export const PICKING_PROFILE_ID = { EXPEDICAO: 1002, ALMOXARIFADO: 1008 } as const;
const CATEGORIAS_MAQUINA = ['Pequenas', 'Médias', 'Grandes', 'Máquinas manutenção'];

export function itemEhMaquina(item: { categoriaProduto: string | null; codigoProduto: string | null }): boolean {
  if (item.codigoProduto && CODIGOS_PRODUTO_SEMPRE_EXPEDICAO.includes(item.codigoProduto)) return true;
  return !!item.categoriaProduto && CATEGORIAS_MAQUINA.includes(item.categoriaProduto);
}

export function determinarPerfilSeparacao(itens: ItemParaSeparacao[]): number {
  return itens.some(itemEhMaquina) ? PICKING_PROFILE_ID.EXPEDICAO : PICKING_PROFILE_ID.ALMOXARIFADO;
}
```

## 4. A lista de exceções usada na origem (referência, não genérica)

Específica da Boxer Soldas (`src/lib/produtos-expedicao.ts`), 41 códigos de
produto — consumíveis de solda que sempre acompanham a expedição mesmo não
sendo "máquina" por categoria (anti-respingo, porta-eletrodo/garra negativa,
reguladores de gás, máscaras de solda automática, arames, esquadros
magnéticos). Decisão deliberada de manter essa lista **em código versionado
(commit revisável)**, não em tabela de banco — muda raramente e um sistema
que reaproveitar este mecanismo deve decidir essa mesma questão (lista em
código vs. configuração dinâmica) de acordo com a frequência de mudança
esperada no seu próprio domínio.

## 5. Integração com o ERP: onde isso se pluga

No sistema de origem, o ERP (Zen) expõe:
- Um endpoint de escrita que cria a ordem de separação a partir de um id de
  venda + perfil + lista de itens (`POST /sale/saleOpPickingOrderCreate/{saleId}`,
  corpo `{ pickingProfileId, items: [{ saleItemId, quantity }] }`).
- Um endpoint de desfazer (`POST /sale/saleOpPickingOrderCreateRevert/{id}`,
  onde `{id}` é o id do PickingOrder devolvido pela criação, não o id da
  venda).
- Um catálogo de perfis consultável (`GET /material/pickingProfile`) — foi
  assim que os ids `1002`/`1008` foram confirmados antes de qualquer escrita
  real, sem adivinhar.

**Ponto de atenção para reaproveitar em outro sistema**: a escrita real
(criar a ordem de verdade) ainda não foi validada contra um pedido real em
produção no sistema de origem no momento em que este documento foi escrito
— o schema foi confirmado contra a especificação da API e os perfis reais,
mas não a chamada de escrita em si. Ao portar este mecanismo, trate a
chamada de criação como **não confiável até o primeiro teste ao vivo**,
mesmo que o cálculo do perfil (a parte pura, sem I/O) já esteja coberto por
testes unitários.

## 6. Pontos de decisão que qualquer sistema que reaproveitar precisa confirmar de novo

Nenhum destes é uma verdade universal — foram decisões de negócio específicas
da Boxer Soldas, confirmadas em conversa, e precisam ser reconfirmadas no
contexto do novo sistema:
- Qual categoria (ou campo equivalente) do produto define "tipo A" por
  padrão.
- Se existe mesmo uma lista de exceções por código, e se ela deve viver em
  código (commit) ou em configuração/tabela.
- A regra de agregação do pedido inteiro (um item tipo A basta para o
  pedido inteiro virar tipo A) — poderia, em outro domínio, ser o oposto
  (um item tipo B já impede o pedido de ser 100% tipo A) ou exigir dividir
  o pedido em duas ordens de separação em vez de escolher uma só.
- O comportamento em caso de falha (melhor esforço vs. bloquear o fluxo) —
  aqui foi decidido que a aprovação do pedido nunca é desfeita por uma falha
  na criação da ordem de separação; outro sistema pode ter requisitos
  diferentes (ex.: se a ordem de separação for pré-requisito legal/fiscal
  para liberar o pedido, a decisão certa seria a oposta).
