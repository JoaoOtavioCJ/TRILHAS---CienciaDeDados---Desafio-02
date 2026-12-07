# Análise exploratória — Pergunta 2: evolução mensal das vendas
## Pergunta de pesquisa
Como o faturamento, a quantidade de unidades comercializadas e o número de pedidos variam ao longo do período analisado?
## Objetivo de negócio
Identificar períodos de maior e menor atividade comercial e observar a evolução do faturamento, do volume comercializado e da quantidade de pedidos.
## Escopo e regras de preparação
- A unidade temporal é o mês, derivado de `InvoiceDate` (`YYYY-MM`).
- Mantivemos o mesmo escopo de mercadorias utilizado na Pergunta 1.
- Excluímos a fatura `581483`, identificada como integralmente estornada pela fatura `C581484`.
- Separamos códigos de serviços, fretes e lançamentos administrativos (`DOT`, `POST`, `M`, `m`, `C2`, `AMAZONFEE`, `BANK CHARGES`, `B`, `S`).
- Separamos vales-presente identificados pela descrição contendo `gift voucher`.
- Mantivemos itens com preço unitário zero; eles contam como unidades e pedidos, mas não aumentam o faturamento.
**Limitação da métrica:** o faturamento é a soma de `Quantity × UnitPrice` nas linhas de mercadorias elegíveis. Como as linhas de cancelamento foram separadas na preparação, os valores apresentados são faturamento bruto observado nas linhas mantidas, não faturamento líquido contábil.
## Métricas
| Métrica | Definição |
|---|---|
| Faturamento mensal | Soma de `Revenue` no mês |
| Unidades | Soma de `Quantity` no mês |
| Pedidos | Número de `InvoiceNo` distintos no mês |
| Ticket médio | Faturamento mensal ÷ pedidos distintos do mês |
## Resultados mensais
| Mês | Faturamento | Unidades | Pedidos | Ticket médio | Cobertura | Variação do faturamento |
|---|---:|---:|---:|---:|---|---:|
| 2010-12 | £775,638.36 | 360.604 | 1.622 | £478.20 | Parcial (01 a 23/dez/2010) | — |
| 2011-01 | £670,380.24 | 395.669 | 1.114 | £601.78 | Mês interno ao período da base | — |
| 2011-02 | £507,799.87 | 285.767 | 1.121 | £452.99 | Mês interno ao período da base | -24.25% |
| 2011-03 | £689,833.51 | 382.606 | 1.517 | £454.74 | Mês interno ao período da base | 35.85% |
| 2011-04 | £515,377.99 | 311.012 | 1.307 | £394.32 | Mês interno ao período da base | -25.29% |
| 2011-05 | £739,953.00 | 397.537 | 1.719 | £430.46 | Mês interno ao período da base | 43.57% |
| 2011-06 | £737,558.98 | 393.246 | 1.569 | £470.08 | Mês interno ao período da base | -0.32% |
| 2011-07 | £688,219.34 | 405.071 | 1.517 | £453.67 | Mês interno ao período da base | -6.69% |
| 2011-08 | £724,133.17 | 423.937 | 1.386 | £522.46 | Mês interno ao período da base | 5.22% |
| 2011-09 | £1,028,320.38 | 572.546 | 1.875 | £548.44 | Mês interno ao período da base | 42.01% |
| 2011-10 | £1,103,314.25 | 624.940 | 2.094 | £526.89 | Mês interno ao período da base | 7.29% |
| 2011-11 | £1,452,115.98 | 763.090 | 2.864 | £507.02 | Mês interno ao período da base | 31.61% |
| 2011-12 | £446,021.32 | 232.455 | 835 | £534.16 | Parcial (01 a 09/dez/2011) | — |

## Principais resultados
- Faturamento total das mercadorias elegíveis: **£10,078,666.39**.
- Unidades comercializadas: **5.548.480**.
- Pedidos distintos: **20.540**.
- Ticket médio geral do período: **£490.68**.
- Maior faturamento: **2011-11**, com £1,452,115.98.
- Maior volume de unidades: **2011-11**, com 763.090 unidades.
- Maior quantidade de pedidos: **2011-11**, com 2.864 pedidos.
- Maior ticket médio mensal: **2011-01**, com £601.78.
- Menor faturamento entre os meses completos (jan–nov/2011): **2011-02**, com £507,799.87.
- Menor volume entre os meses completos (jan–nov/2011): **2011-02**, com 285.767 unidades.
- De outubro para novembro de 2011, o faturamento aumentou **31.61%**.

## Estatística descritiva dos meses internos ao período (jan–nov/2011)
Dezembro de 2010 e dezembro de 2011 foram excluídos desta tabela de comparação porque são os meses de fronteira do arquivo: o primeiro termina em 23/12/2010 e o último termina em 09/12/2011. Os demais meses ficam no interior do intervalo temporal da base.
| Métrica | Média | Mediana | Desvio-padrão amostral | Mínimo | Máximo |
|---|---:|---:|---:|---:|---:|
| Faturamento | £805,182.43 | £724,133.17 | £281,100.21 | £507,799.87 | £1,452,115.98 |
| Unidades | 450.493 | 397.537 | 143.562 | 285.767 | 763.090 |
| Pedidos | 1.644 | 1.517 | 502 | 1.114 | 2.864 |
| Ticket médio | £487.53 | £470.08 | £59.65 | £394.32 | £601.78 |

## Interpretação
Novembro de 2011 foi o destaque da série: registrou o maior faturamento, o maior número de unidades e a maior quantidade de pedidos. O aumento de faturamento entre outubro e novembro foi de 31.61%. Esse pico ocorre no período que antecede o Natal, o que pode ser compatível com maior atividade de compras sazonais; contudo, a base cobre apenas um ciclo anual e não permite afirmar que o padrão se repete todos os anos nem atribuir causalidade.
Entre os meses completos, o maior ticket médio ocorreu em 2011-01 (£601.78), e o menor em 2011-04 (£394.32). Portanto, o mês com maior faturamento não é necessariamente o mês com maior valor médio por pedido: novembro liderou em faturamento e pedidos, mas janeiro teve o maior ticket médio.
Os meses de dezembro não devem ser comparados diretamente com meses completos, pois a cobertura do conjunto termina em 23/12/2010 e 09/12/2011, respectivamente. Além disso, o número de unidades é influenciado por pedidos com quantidades elevadas; ele deve ser interpretado em conjunto com faturamento e pedidos.

## Limitações
- O conjunto de dados cobre somente dezembro de 2010 a dezembro de 2011; trata-se de evidência histórica.
- O faturamento não é lucro: não há custos, despesas nem margens na base.
- Cancelamentos foram mantidos em arquivo separado, portanto a métrica não equivale a faturamento líquido de devoluções/cancelamentos.
- A comparação mensal é descritiva; ela não demonstra as causas das variações.
- Os meses de dezembro têm cobertura parcial.

## Visualizações
![Faturamento mensal](resultados/faturamento_mensal.png)
![Unidades mensais](resultados/unidades_mensais.png)
![Pedidos mensais](resultados/pedidos_mensais.png)
![Ticket médio mensal](resultados/ticket_medio_mensal.png)

## Arquivos de resultados
- `resultados/resumo_mensal_vendas.csv`
- `resultados/estatisticas_mensais_jan_nov_2011.csv`
- Gráficos PNG listados acima.
