# Conclusões gerais, limitações e reflexão — Online Retail

## 1. Objetivo do trabalho

Este projeto realizou uma análise exploratória da base **Online Retail**, com o objetivo de investigar padrões de faturamento e comportamento de compra de uma loja virtual. Foram desenvolvidas duas análises descritivas e uma comparação inferencial entre clientes do Reino Unido e da Alemanha.

A unidade original da base é a linha de item associada a uma fatura. Para responder às perguntas, os dados foram agregados de acordo com a unidade de análise adequada: SKU, mês, pedido ou cliente.

## 2. Síntese do tratamento dos dados

A base original continha **541.909 linhas e 8 colunas**. Na preparação:

- **5.268 duplicatas exatas** foram removidas, mantendo-se a primeira ocorrência;
- **9.251 linhas de cancelamento** (faturas com identificador iniciado por `C`) foram separadas;
- **1.338 linhas** com quantidade não positiva e/ou preço negativo foram separadas como possíveis devoluções ou ajustes;
- **526.052 linhas** permaneceram na base principal de vendas;
- itens com preço unitário zero foram mantidos, pois podem representar brindes ou itens promocionais;
- valores ausentes de `CustomerID` e `Description` não foram preenchidos artificialmente: foram tratados conforme a necessidade de cada pergunta.

Para as análises de mercadorias, o escopo foi delimitado adicionalmente: foram separados códigos de serviços, fretes e lançamentos administrativos, vales-presente e uma fatura de venda integralmente estornada (`581483`, contraposta pela fatura `C581484`). Após esses filtros, o conjunto de análise continha **523.698 linhas**, com faturamento bruto observado de **£10.078.666,39**.

O valor de faturamento foi calculado como `Quantity × UnitPrice`. Como a base não contém custos, esse indicador não representa lucro. Além disso, como os cancelamentos foram mantidos separadamente, não deve ser interpretado como receita líquida contábil.

## 3. Conclusões da Pergunta 1 — Itens com maior contribuição para o faturamento

**Pergunta:** Quais itens identificados por `StockCode` apresentam maior faturamento e qual é a participação de cada um no faturamento total de mercadorias?

- Foram analisados **3.928 códigos de item**.
- O item com maior faturamento foi `REGENCY CAKESTAND 3 TIER` (`StockCode` 22423), com **£174.156,54**, equivalente a aproximadamente **1,73%** do faturamento de mercadorias.
- Os dez itens de maior faturamento somaram **£850.103,62**, ou **8,43%** do total.
- O ranking evidencia que a contribuição financeira está distribuída por um conjunto amplo de itens; os dez primeiros, em conjunto, não concentram a maior parte do faturamento.

**Interpretação para o negócio:** o ranking pode ajudar a loja a identificar itens relevantes para acompanhamento de estoque, exposição e planejamento comercial. Entretanto, faturamento elevado não significa necessariamente maior lucro, pois não há informações de custo, margem ou despesas por produto. A base também não possui uma coluna de categoria comercial; por isso, a análise foi feita por código de item e descrição, sem criar categorias artificiais.

## 4. Conclusões da Pergunta 2 — Evolução mensal das vendas

**Pergunta:** Como o faturamento, a quantidade de unidades comercializadas e o número de pedidos variam ao longo do período observado?

No escopo de mercadorias, foram contabilizados **20.540 pedidos**, **5.548.480 unidades** e **£10.078.666,39** de faturamento bruto observado. O ticket médio geral por pedido foi de aproximadamente **£490,68**.

- **Novembro de 2011** foi o mês de maior atividade: faturamento de **£1.452.115,98**, **763.090 unidades** e **2.864 pedidos**.
- De outubro para novembro de 2011, o faturamento cresceu **31,61%**.
- Entre os meses completos de janeiro a novembro de 2011, fevereiro apresentou o menor faturamento (**£507.799,87**) e o menor volume de unidades (**285.767**).
- Janeiro de 2011 registrou o maior ticket médio mensal (**£601,78**), mostrando que o mês de maior faturamento não é necessariamente o de maior valor médio por pedido.

**Interpretação para o negócio:** novembro foi o principal período comercial dentro do intervalo observado e pode merecer atenção no planejamento de estoque e campanhas. O crescimento próximo ao Natal é compatível com maior atividade de compras sazonais, mas a base contém apenas um ciclo anual; portanto, não permite comprovar que esse padrão se repita todos os anos ou atribuir a ele uma causa específica.

Dezembro de 2010 (observações até 23/12) e dezembro de 2011 (observações até 09/12) são meses de fronteira com cobertura parcial e não devem ser comparados diretamente com meses completos sem ressalva.

## 5. Conclusões da Pergunta 3 — Teste de hipótese: Reino Unido × Alemanha

**Pergunta:** A distribuição do ticket médio de mercadorias por cliente difere entre clientes do Reino Unido e da Alemanha?

A unidade de análise foi o **cliente**. Primeiro, somou-se o valor das linhas de mercadorias de cada fatura; depois, calculou-se a média dos valores dos pedidos de cada cliente. Dessa forma, cada cliente contribuiu com uma observação para o teste.

A amostra final foi composta por **3.917 clientes do Reino Unido** e **94 clientes da Alemanha**. A média do ticket médio por cliente foi de **£369,90** no Reino Unido e **£555,58** na Alemanha. As medianas foram, respectivamente, **£279,13** e **£368,19**.

Foram formuladas as hipóteses:

- **H₀:** as distribuições dos tickets médios por cliente são iguais nos dois países (sob a formulação de postos, a probabilidade de superioridade entre os grupos, contando metade dos empates, é 0,5).
- **H₁:** as distribuições diferem entre os dois países.

Foi aplicado o teste **U de Mann–Whitney bilateral**, com nível de significância `α = 0,05`, aproximação assintótica e correção para empates. O resultado foi **U = 136.802** e **p = 0,000020185** (aproximadamente `2,02 × 10⁻⁵`). Como `p < 0,05`, rejeitou-se H₀.

O delta de Cliff (Reino Unido menos Alemanha) foi **−0,257**, apontando uma tendência de tickets médios por cliente maiores no grupo alemão. Em comparações aleatórias entre um cliente de cada grupo, a probabilidade de o valor alemão ser maior, contando metade dos empates, foi estimada em aproximadamente **62,8%**. A análise de sensibilidade que excluiu pedidos de valor zero manteve a decisão estatística (`p = 0,000020522`).

**Interpretação para o negócio:** os resultados sugerem que, nesta base e neste período, os clientes alemães apresentaram valores médios por pedido superiores aos clientes britânicos. A diferença pode orientar investigações comerciais adicionais, mas o teste não demonstra que o país cause essa diferença.

**Cuidado de interpretação:** o Mann–Whitney compara distribuições/postos. Ele não deve ser descrito automaticamente como um teste de igualdade de médias ou medianas, especialmente quando as distribuições podem ter formatos e dispersões diferentes.

## 6. Conclusão geral

A análise mostrou que o faturamento da loja estava distribuído entre milhares de itens, embora alguns SKUs se destacassem individualmente. O `REGENCY CAKESTAND 3 TIER` liderou o ranking, mas os dez itens mais faturados representaram apenas 8,43% do faturamento total de mercadorias.

Na dimensão temporal, novembro de 2011 foi o mês de maior atividade comercial em faturamento, unidades e pedidos. Janeiro apresentou o maior ticket médio mensal, o que reforça a importância de observar diferentes indicadores em conjunto, em vez de usar apenas o faturamento total como medida de desempenho.

Na comparação entre países, encontramos evidência estatística de diferença na distribuição do ticket médio por cliente entre Reino Unido e Alemanha. A mediana e o tamanho de efeito apontaram valores geralmente maiores na amostra alemã, mas essa conclusão deve ser entendida dentro dos limites da base observada.

Em conjunto, as três investigações demonstram como a análise exploratória pode transformar registros transacionais em informações úteis para decisões sobre produtos, períodos de maior demanda e diferenças entre mercados. Os resultados são descritivos e associativos; não permitem concluir causalidade.

## 7. Limitações da análise

1. **Período histórico e curto:** os registros cobrem dezembro de 2010 a dezembro de 2011. Os resultados não representam necessariamente o comportamento atual da loja nem permitem afirmar padrões sazonais recorrentes com apenas um ciclo anual.
2. **Uma única empresa:** a base representa uma loja virtual específica. As conclusões não devem ser generalizadas para todo o comércio eletrônico ou para outros negócios sem novas evidências.
3. **Ausência de dados de custos:** o faturamento calculado não permite estimar lucro, margem ou rentabilidade.
4. **Ausência de categorias comerciais:** a base não contém uma variável de categoria de produto; por isso, o ranking foi feito por `StockCode` e descrição.
5. **Valores ausentes:** parte dos registros não possui `CustomerID` ou `Description`. Registros sem cliente não puderam participar da comparação por cliente, embora fossem mantidos nas análises em que os campos disponíveis eram suficientes.
6. **Decisões de escopo:** a separação de serviços, taxas, vales-presente, ajustes e da fatura integralmente estornada foi necessária para focar em mercadorias. Essas regras foram documentadas, mas influenciam os totais e devem ser consideradas na interpretação.
7. **Valores extremos:** transações com quantidades muito elevadas podem influenciar somas, médias e rankings. Foi investigado um caso de estorno integral, mas a análise não equivale a uma auditoria contábil de todas as transações extremas.
8. **Cobertura temporal parcial nas bordas:** dezembro de 2010 e dezembro de 2011 não representam meses completos.
9. **Teste entre grupos desiguais:** a comparação inclui 3.917 clientes britânicos e 94 alemães. O desequilíbrio e o tamanho menor do grupo alemão limitam a precisão e a generalização.
10. **Fatores não controlados:** a base não permite controlar perfil dos consumidores, mix de produtos, campanhas, frequência de compra, sazonalidade individual ou outros fatores que podem influenciar os tickets.
11. **Natureza observacional:** a associação encontrada não demonstra causalidade. O valor-p tampouco representa a probabilidade de H₀ ser verdadeira nem mede, sozinho, a importância prática da diferença.
12. **Métrica por cliente:** o ticket médio por cliente é a média dos valores de suas faturas no período. Ele pode ocultar diferenças na quantidade de pedidos e na variação de comportamento dentro de cada cliente.

## 8. Reflexão — uso de Python em comparação com planilhas

O uso de Python tornou o processo mais reproduzível e adequado ao volume e às operações desta base. Com Pandas, foi possível aplicar regras de limpeza de forma consistente, identificar duplicatas exatas, separar cancelamentos e ajustes, agrupar mais de meio milhão de linhas por produto e mês, contar faturas distintas e construir uma observação por cliente para o teste estatístico.

Outra vantagem foi reunir em um fluxo documentado a preparação, os cálculos, as visualizações e o teste de hipótese. Ao alterar uma regra ou atualizar os dados, o código pode ser executado novamente, reduzindo a dependência de operações manuais e facilitando a conferência dos resultados. Bibliotecas como Matplotlib e SciPy também permitiram produzir gráficos e executar o teste de Mann–Whitney no mesmo ambiente.

Planilhas continuam sendo úteis para inspeções rápidas e conferências pontuais, mas, neste desafio, o Python facilitou a repetição das etapas, a aplicação de filtros complexos, o agrupamento por diferentes unidades de análise e a rastreabilidade das decisões.

## 9. Reflexão — divisão do trabalho da equipe

**Atenção: completar este trecho com a divisão que realmente ocorreu. Não registrar uma distribuição hipotética como se tivesse sido executada.**

Modelo para adaptar:

> A equipe dividiu o trabalho de acordo com as etapas do desafio. **[Nome(s)]** ficou(ram) responsável(is) pela obtenção, inspeção e preparação dos dados; **[nome(s)]** conduziu(ziram) as análises exploratórias e as visualizações; **[nome(s)]** trabalhou(aram) na formulação das hipóteses, execução e interpretação do teste estatístico; e **[nome(s)]** organizou(aram) as conclusões, a documentação e o repositório GitHub. As decisões metodológicas e os resultados foram revisados em conjunto.

Se a equipe teve outra forma de organização, substitua o modelo pela descrição fiel do que cada integrante realmente realizou. Inclua os nomes dos integrantes na versão final do README.

## 10. Itens a conferir antes da entrega

- [ ] Inserir os nomes de todos os integrantes no README.
- [ ] Ajustar a descrição da divisão de trabalho para refletir a participação real de cada pessoa.
- [ ] Manter a base original sem alterações na pasta `dados/`.
- [ ] Garantir que os notebooks usem caminhos relativos.
- [ ] Executar o notebook final do início ao fim, sem erros, usando “Reiniciar e executar tudo”.
- [ ] Confirmar que gráficos e tabelas referenciados existem no repositório.
- [ ] Revisar se o README apresenta as três perguntas e as principais conclusões.
- [ ] Conferir o acesso ao repositório GitHub e os arquivos finais antes da submissão.
