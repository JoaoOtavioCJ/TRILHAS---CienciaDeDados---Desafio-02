# Plano técnico de análise — Online Retail

## Objetivo geral
Investigar padrões de faturamento e comportamento de compra na base Online Retail, utilizando a base de vendas tratada e preservando a base original e os arquivos de auditoria.

## Escopo e regras comuns
- Unidade da base tratada: uma linha corresponde a um item de uma fatura.
- Valor da linha: `Revenue = Quantity * UnitPrice`.
- Faturas cujo `InvoiceNo` começa com `C` foram separadas como cancelamentos.
- Linhas com quantidade não positiva ou preço negativo foram separadas como ajustes/devoluções.
- Linhas com `UnitPrice == 0` foram mantidas. Elas devem ser identificadas e consideradas ao interpretar pedidos de valor zero.
- Não imputar `CustomerID` ou `Description`.
- Usar `InvoiceNo` como identificador do pedido. Uma fatura aparece em várias linhas, então o valor do pedido deve ser agregado antes de calcular métricas por pedido.
- A base não possui uma coluna de categoria de produto. Não serão inventadas categorias a partir das descrições.

## Pergunta 1 — Itens que mais contribuem para o faturamento

**Pergunta:** Quais itens identificados por `StockCode` apresentam maior faturamento e qual é a participação de cada um no faturamento total observado?

**Objetivo de negócio:** identificar os itens com maior contribuição financeira e distinguir mercadorias de cobranças/serviços que também aparecem nas transações.

**Variáveis:** `StockCode`, `Description`, `Quantity`, `UnitPrice`, `Revenue`, `InvoiceNo`.

**Métricas:**
1. Faturamento por item: soma de `Revenue` por `StockCode`.
2. Unidades por item: soma de `Quantity` por `StockCode`.
3. Pedidos por item: contagem de `InvoiceNo` distintos por `StockCode`.
4. Participação no faturamento: faturamento do item dividido pelo faturamento total da base, multiplicado por 100.

**Procedimento:** ordenar os itens por faturamento e apresentar os dez primeiros. Conferir as descrições associadas aos códigos. Identificar separadamente cobranças/serviços como postagem ou lançamentos manuais, para não os apresentar como mercadorias. A regra de classificação de serviços será documentada antes de produzir o ranking final.

**Visualizações previstas:** gráfico de barras dos dez itens com maior faturamento; opcionalmente, gráfico separado de participação percentual.

**Limitação:** não há variável de categoria. A análise será por código de item e descrição, não por categoria comercial.

## Pergunta 2 — Evolução mensal das vendas

**Pergunta:** Como o faturamento, a quantidade de unidades comercializadas e o número de pedidos variam ao longo dos meses observados?

**Objetivo de negócio:** localizar períodos de maior e menor atividade comercial.

**Variáveis:** `InvoiceMonth`, `InvoiceDate`, `InvoiceNo`, `Quantity`, `Revenue`.

**Métricas:**
1. Faturamento mensal: soma de `Revenue` por mês.
2. Unidades comercializadas: soma de `Quantity` por mês.
3. Pedidos por mês: contagem de `InvoiceNo` distintos por mês.
4. Ticket médio mensal: faturamento mensal dividido pelo número de pedidos do mês.

**Procedimento:** agrupar por `InvoiceMonth`, ordenar cronologicamente e comparar as quatro métricas. O ticket médio mensal será calculado a partir dos totais mensais, e não pela média simples das linhas de produtos.

**Visualizações previstas:** linha ou barras para faturamento mensal; gráfico separado para unidades e quantidade de pedidos.

**Cuidado temporal:** a base vai de 01/12/2010 a 09/12/2011. Os dados observados em dezembro de 2010 chegam até 23/12 e os de dezembro de 2011 até 09/12. Esses meses de borda serão sinalizados e não serão comparados diretamente com meses completos sem ressalva. Há apenas pouco mais de um ano de observações; portanto, a análise descreve o período e não comprova um padrão sazonal recorrente.

## Pergunta 3 — Comparação de comportamento entre Reino Unido e Alemanha

**Pergunta:** A distribuição do ticket médio de mercadorias por cliente difere entre clientes do Reino Unido e da Alemanha?

**Objetivo de negócio:** comparar o padrão de valor médio dos pedidos por cliente nos dois mercados.

**Variáveis:** `CustomerID`, `Country`, `InvoiceNo`, `Revenue`.

**Unidade de análise:** cliente, e não linha de produto nem pedido isolado. Isso evita tratar vários pedidos do mesmo cliente como observações independentes.

**Construção da métrica:**
1. Somar `Revenue` de todas as linhas de cada `InvoiceNo`, obtendo o valor total de cada pedido.
2. Associar cada pedido ao `CustomerID` e ao país.
3. Para cada cliente, calcular a média dos valores totais de seus pedidos no período. Essa será a variável `ticket_medio_cliente`.
4. Comparar os valores de `ticket_medio_cliente` entre Reino Unido e Alemanha.

**Métrica principal:** ticket médio de mercadorias por cliente, em libras esterlinas (£). Serão apresentados também mediana, primeiro e terceiro quartis e tamanho de cada grupo.

**Elegibilidade:** somente pedidos associados a um `CustomerID` conhecido podem compor a métrica por cliente. Os pedidos sem `CustomerID` permanecem disponíveis para as perguntas 1 e 2, mas não podem ser atribuídos a um cliente nesta comparação.

**Tamanhos observados após aplicar o mesmo escopo de mercadorias das Perguntas 1 e 2:** 3.917 clientes no Reino Unido e 94 na Alemanha. Na base tratada completa, antes dos filtros de mercadorias, eram 3.921 clientes britânicos; alguns clientes deixam de aparecer ao retirar serviços, vales-presente e a fatura integralmente estornada. As faturas sem `CustomerID` são excluídas somente desta pergunta. Os dois grupos não compartilham clientes e nenhum cliente dos países-alvo aparece associado a mais de um país nesta amostra.

**Teste de hipótese proposto:** Mann–Whitney U bilateral, com nível de significância `alpha = 0.05`, após inspeção gráfica das distribuições. A escolha é motivada pela assimetria e pelos valores extremos observados nos valores de pedido, além da diferença entre tamanhos dos grupos.

- H0: os valores de `ticket_medio_cliente` dos dois grupos não apresentam diferença de ordenação/distribuição; a probabilidade de um cliente sorteado aleatoriamente de um grupo apresentar ticket médio maior que um cliente do outro grupo é 0,5 (considerando os empates).
- H1: essa probabilidade difere de 0,5.

**Interpretação:** o teste de Mann–Whitney não deve ser descrito automaticamente como um teste de igualdade de medianas. O resultado será interpretado como evidência de diferença na distribuição/ordenação dos valores entre os grupos. Serão reportados U, valor-p, nível de significância e tamanho de efeito (correlação bisserial por postos ou delta de Cliff), além das estatísticas descritivas.

**Limitação:** o grupo da Alemanha é menor (94 clientes). O resultado deve ser interpretado considerando essa diferença de tamanho e o contexto específico desta amostra histórica.

## Convenções para a análise
- Moeda: libra esterlina (£), conforme a base.
- Não chamar faturamento de lucro: a base não informa custos.
- Não afirmar causalidade; os resultados são descritivos/associativos.
- Distinguir número de linhas, número de pedidos (`InvoiceNo`) e número de clientes (`CustomerID`).
- Registrar filtros, quantidade de observações antes/depois e justificativa de cada exclusão.
- Executar o notebook integralmente com caminhos relativos antes da entrega.
