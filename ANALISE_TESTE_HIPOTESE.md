# Teste de hipótese — Reino Unido × Alemanha

## Pergunta de pesquisa

**Existe diferença estatisticamente significativa na distribuição do ticket médio de mercadorias por cliente entre o Reino Unido e a Alemanha?**

## Objetivo e unidade de análise

A análise compara clientes dos dois países. Cada cliente contribui com uma única observação: a média do valor das suas faturas de mercadorias elegíveis no período. Primeiro, somamos o valor (`Revenue`) das linhas de mercadorias de cada fatura (`InvoiceNo`); depois, calculamos a média desses valores por `CustomerID`. Assim, vários pedidos do mesmo cliente não são tratados como várias observações independentes.

O ticket considera apenas mercadorias: fatura `581483` (integralmente estornada por `C581484`), serviços/fretes/lançamentos administrativos e vales-presente foram excluídos, em consistência com as Perguntas 1 e 2. Itens gratuitos foram mantidos; dois pedidos britânicos tinham valor de mercadorias igual a zero.

## Preparação da amostra

- Linhas elegíveis: **523.698**.
- Faturas elegíveis: **20.540**.
- Faturas sem `CustomerID`: **2.136**; não podem ser atribuídas a um cliente e foram excluídas apenas desta pergunta.
- Faturas com mais de um cliente ou mais de um país: **nenhuma**.
- Clientes com registros em mais de um país (outros mercados): **8**; foram excluídos para garantir um único país por cliente. Nenhum desses oito pertence aos grupos Reino Unido ou Alemanha.
- Amostra final: **3.917 clientes no Reino Unido** e **94 na Alemanha**.

A amostra britânica é maior que a alemã. A diferença entre os tamanhos deve ser considerada na interpretação, embora o teste de Mann–Whitney aceite grupos de tamanhos diferentes.

## Estatística descritiva

| Indicador | Reino Unido | Alemanha |
|---|---:|---:|
| Clientes | 3.917 | 94 |
| Média do ticket médio por cliente | £369,90 | £555,58 |
| Mediana | £279,13 | £368,19 |
| Desvio-padrão | £1.305,12 | £981,52 |
| Primeiro quartil (Q1) | £173,50 | £240,18 |
| Terceiro quartil (Q3) | £407,58 | £630,71 |
| Intervalo interquartil (IQR) | £234,08 | £390,54 |

A mediana alemã é **£89,06** maior que a britânica (aproximadamente **31,9%** acima). As médias são sensíveis a valores extremos; por isso, a mediana e o intervalo interquartil ajudam a descrever melhor o centro e a dispersão.

## Hipóteses e teste

- **H₀:** as distribuições do ticket médio por cliente são iguais nos dois países (probabilidade de superioridade de um grupo sobre o outro, contando metade dos empates, igual a 0,5).
- **H₁:** as distribuições são diferentes.
- **Teste:** U de Mann–Whitney, bilateral, com aproximação assintótica e correção para empates.
- **Nível de significância:** α = 0,05.

**Resultado:** U = **136.802,0**; valor-p = **0,0000201850** (aproximadamente 2,02 × 10⁻⁵).

Como o valor-p é inferior a 0,05, **rejeitamos H₀**. Há evidência estatística de que as distribuições do ticket médio por cliente diferem entre Reino Unido e Alemanha nesta base e neste período.

## Tamanho do efeito e direção

O delta de Cliff, calculado como Reino Unido menos Alemanha, é **-0,257**. O sinal negativo indica que os tickets médios por cliente tendem a ser maiores na amostra alemã. Em comparações aleatórias entre um cliente de cada país, a probabilidade de o valor alemão ser maior (contando metade dos empates) é aproximadamente **62,8%**. O efeito é pequeno a moderado, não uma diferença absoluta entre todos os clientes.

## Análise de sensibilidade: pedidos de valor zero

Ao excluir os pedidos de mercadorias com valor zero antes de calcular a média por cliente, os tamanhos passaram a **3.916** clientes no Reino Unido e **94** na Alemanha. O valor-p foi **0,0000205222**, mantendo a mesma decisão ao nível de 5%. Portanto, a conclusão não depende dos pedidos britânicos de valor zero identificados.

## Interpretação para o negócio

Na amostra histórica analisada, o cliente alemão típico apresenta ticket médio de mercadorias maior que o cliente britânico típico, e o teste aponta diferença entre as distribuições. Isso pode orientar investigações comerciais posteriores, mas não demonstra que o país cause o comportamento observado. A base não contém variáveis suficientes para controlar fatores como perfil do cliente, mix de produtos, frequência de compra ou campanhas.

## Limitações

1. Os dados representam uma única loja e o período histórico de dezembro de 2010 a dezembro de 2011; não descrevem necessariamente o mercado atual.
2. O grupo alemão (94 clientes) é muito menor que o britânico (3.917 clientes).
3. O teste de Mann–Whitney avalia diferenças nas distribuições/ordenação dos valores; não é automaticamente um teste de igualdade de médias ou medianas.
4. A média por cliente agrega pedidos diferentes e pode continuar influenciada por compras excepcionais.
5. O valor-p não é a probabilidade de H₀ ser verdadeira nem prova causalidade.

## Conclusão

Ao nível de significância de 5%, encontramos evidência estatística de diferença na distribuição do ticket médio de mercadorias por cliente entre Reino Unido e Alemanha (Mann–Whitney U = 136.802,0; p = 2,02 × 10⁻⁵). A mediana alemã é maior, e o tamanho de efeito aponta uma tendência de tickets médios por cliente superiores no grupo alemão. A conclusão deve ser restrita à base e ao período estudados.
