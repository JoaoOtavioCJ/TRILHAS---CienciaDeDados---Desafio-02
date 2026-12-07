# Análise exploratória — Pergunta 1: itens com maior contribuição para o faturamento

## Pergunta
Quais itens identificados por `StockCode` apresentam maior faturamento e qual é a participação de cada um no faturamento total observado?

## Critério e unidade de análise
A unidade de análise é o item/SKU (`StockCode`). O faturamento por item corresponde à soma de `Revenue = Quantity × UnitPrice` de todas as linhas do código na base. O denominador da participação é o faturamento total das mercadorias elegíveis, não o valor de todas as linhas operacionais da base.

## Tratamentos adicionais para esta pergunta
- Foram separados os códigos de serviços, frete e lançamentos administrativos: DOT, POST, M, m, C2, AMAZONFEE, BANK CHARGES, B, S. Eles representam postagem, frete, taxas, amostras e lançamentos manuais/contábeis, não mercadorias físicas.
- Foram separados os vales-presente identificados pela descrição “Gift Voucher”.
- Foi identificado um estorno integral: a fatura `581483` contém apenas o SKU `23843`, quantidade 80.995 e preço £2,08. A fatura de cancelamento `C581484`, do mesmo cliente e mesmo SKU, registra quantidade -80.995 ao mesmo preço apenas 12 minutos depois. Como o pedido original tinha uma única linha, ele foi excluído do ranking de vendas efetivas. Os registros originais permanecem preservados nos arquivos de origem.
- Itens com preço zero foram mantidos; contribuem para a contagem de unidades e pedidos, mas seu faturamento é zero.
- Não foi aplicada uma exclusão genérica por palavras como “Amazon” ou “adjustment”, pois algumas descrições são apenas observações anexadas a mercadorias reais.

## Conciliação do escopo

| Grupo | Linhas | Faturamento |
|---|---:|---:|
| Base tratada recebida | 526,052 | £10,642,110.80 |
| Venda integralmente estornada | 1 | £168,469.60 |
| Serviços e lançamentos administrativos | 2,321 | £394,205.67 |
| Vales-presente | 32 | £769.14 |
| Mercadorias no ranking | 523,698 | £10,078,666.39 |

## Dez itens com maior faturamento

| Posição | Código | Descrição representativa | Faturamento | Unidades | Pedidos distintos | Participação |
|---:|---|---|---:|---:|---:|---:|
| 1 | 22423 | REGENCY CAKESTAND 3 TIER | £174,156.54 | 13,862 | 1,989 | 1.73% |
| 2 | 85123A | WHITE HANGING HEART T-LIGHT HOLDER | £104,462.75 | 41,645 | 2,203 | 1.04% |
| 3 | 47566 | PARTY BUNTING | £99,445.23 | 18,287 | 1,686 | 0.99% |
| 4 | 85099B | JUMBO BAG RED RETROSPOT | £94,159.81 | 48,375 | 2,092 | 0.93% |
| 5 | 23166 | MEDIUM CERAMIC TOP STORAGE JAR | £81,700.92 | 78,033 | 247 | 0.81% |
| 6 | 23084 | RABBIT NIGHT LIGHT | £66,870.03 | 31,673 | 1,007 | 0.66% |
| 7 | 22086 | PAPER CHAIN KIT 50'S CHRISTMAS | £64,875.59 | 19,329 | 1,160 | 0.64% |
| 8 | 84879 | ASSORTED COLOUR BIRD ORNAMENT | £58,927.62 | 36,362 | 1,455 | 0.58% |
| 9 | 79321 | CHILLI LIGHTS | £54,096.36 | 10,419 | 667 | 0.54% |
| 10 | 22502 | PICNIC BASKET WICKER SMALL | £51,408.77 | 2,045 | 468 | 0.51% |

## Principais resultados
- Faturamento das mercadorias consideradas: **£10,078,666.39**.
- Item líder: **REGENCY CAKESTAND 3 TIER** (`22423`), com **£174,156.54** (**1.73%** do faturamento de mercadorias).
- Faturamento conjunto dos dez primeiros: **£850,103.62**, equivalente a **8.43%** do total de mercadorias.
- Códigos de mercadoria analisados: **3,928**.

## Interpretação e limitações
O ranking mostra quais SKUs mais contribuíram para o faturamento bruto observado no período. A participação conjunta de 8.43% dos dez primeiros indica que o faturamento não está concentrado apenas em dez itens. A análise é por código de produto porque a base não possui uma coluna de categoria comercial. Além disso, faturamento não equivale a lucro, pois não há dados de custos. Alguns códigos apresentam descrições inconsistentes; a descrição mais frequente foi utilizada apenas como rótulo representativo.

A base cobre 2010–2011, portanto os resultados são históricos e não representam necessariamente o comportamento atual da loja.

## Arquivos
- `online_retail_analise_pergunta1.ipynb`: notebook comentado e executado.
- `resultados/top10_itens_faturamento.csv`: ranking dos dez primeiros.
- `resultados/ranking_completo_itens.csv`: ranking completo por SKU.
- `resultados/conciliacao_escopo_analise.csv`: conciliação dos registros incluídos e separados.
- `resultados/top10_faturamento.png`: gráfico de barras dos dez primeiros.
