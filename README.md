# Desafio de Ciência de Dados — Online Retail

## Integrantes

- **[Nome completo do(a) integrante 1]**
- **[Nome completo do(a) integrante 2]**
- **[Adicionar os demais integrantes, se houver]**

> Antes da entrega, substitua os campos pelos nomes reais da equipe e registre a divisão efetiva das atividades em `CONCLUSOES_REFLEXAO.md`.

## Objetivo

Realizar uma análise exploratória da base Online Retail, desde o carregamento e a preparação dos dados até a estatística descritiva, as visualizações, um teste de hipótese e as conclusões.

## Base escolhida

Foi utilizada a base **Online Retail**, disponibilizada pelo UCI Machine Learning Repository. A planilha original está preservada, sem alterações, em `dados/Online Retail.xlsx`.

- Fonte: https://archive.ics.uci.edu/dataset/352/online+retail
- DOI: https://doi.org/10.24432/C5BW33

## Perguntas investigadas

1. Quais itens identificados por `StockCode` apresentam maior faturamento e qual é a participação de cada um no faturamento das mercadorias?
2. Como o faturamento, a quantidade de unidades comercializadas e o número de pedidos variam ao longo dos meses observados?
3. A distribuição do ticket médio de mercadorias por cliente difere entre clientes do Reino Unido e da Alemanha?

## Principais resultados

- A base original contém **541.909 linhas e 8 colunas**. Foram identificadas e removidas **5.268 duplicatas exatas**.
- Após separar **9.251 linhas de cancelamento** e **1.338 linhas de ajustes/devoluções**, a base de vendas preparada ficou com **526.052 linhas**. Itens com preço zero foram mantidos.
- Para as análises de mercadorias, foram considerados **523.698 registros**, com faturamento bruto observado de **£10.078.666,39** e **3.928 códigos de item**.
- O item com maior faturamento foi **REGENCY CAKESTAND 3 TIER** (`22423`), com **£174.156,54**. Os dez primeiros itens responderam por aproximadamente **8,43%** do faturamento das mercadorias.
- Novembro de 2011 apresentou o maior faturamento (**£1.452.115,98**), número de unidades (**763.090**) e pedidos (**2.864**) entre os meses observados. Dezembro de 2010 e dezembro de 2011 têm cobertura parcial.
- O teste U de Mann–Whitney bilateral comparou **3.917 clientes do Reino Unido** e **94 da Alemanha**. O resultado foi **U = 136.802** e **p = 0,000020185**; ao nível de significância de 5%, rejeitou-se H₀. A mediana do ticket médio por cliente foi **£279,13** no Reino Unido e **£368,19** na Alemanha.

**Interpretação:** os resultados descrevem a base histórica de uma única loja entre 2010 e 2011. Faturamento não equivale a lucro, e associação não demonstra causalidade.

## Estrutura do repositório

```text
online_retail_projeto/
├── dados/
│   ├── Online Retail.xlsx                  # base original, sem alterações
│   ├── online_retail_tratado.csv           # base preparada
│   ├── online_retail_cancelamentos.csv     # auditoria de cancelamentos
│   ├── online_retail_ajustes_devolucoes.csv
│   ├── duplicatas_removidas.csv
│   └── relatorio_preparacao.json
├── resultados/
│   ├── tabelas e indicadores CSV/JSON
│   └── gráficos PNG
├── apoio/
│   ├── online_retail_preparacao_dados.ipynb
│   └── versoes_por_etapa/                  # notebooks de trabalho intermediários
├── analise_exploratoria_completa.ipynb     # notebook principal para avaliação
├── PLANO_DE_ANALISE.md
├── ANALISE_PERGUNTA1.md
├── ANALISE_PERGUNTA2.md
├── ANALISE_TESTE_HIPOTESE.md
├── CONCLUSOES_REFLEXAO.md
├── README.md
└── requirements.txt
```

## Como reproduzir

Execute os notebooks a partir da pasta raiz do repositório.

1. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Para reproduzir a preparação da base original, abra `apoio/online_retail_preparacao_dados.ipynb` e use **Reiniciar e executar tudo**. Esse notebook lê o Excel em modo somente leitura, inspeciona a estrutura, remove duplicatas exatas, separa cancelamentos e ajustes/devoluções e grava os CSVs de auditoria e a base preparada em `dados/`. O notebook procura a pasta raiz automaticamente quando aberto a partir de `apoio/`.

3. Abra `analise_exploratoria_completa.ipynb` e use **Reiniciar e executar tudo**. Este é o **notebook principal consolidado para avaliação**: carrega a base preparada por caminho relativo, executa as três análises, aplica o teste de hipótese e recria as tabelas, indicadores e gráficos em `resultados/`.

A preparação e as análises foram executadas integralmente em notebooks separados, sem células com erro. A separação reduz o pico de memória provocado pela leitura do arquivo Excel e evita que as tabelas temporárias da preparação permaneçam abertas durante as análises.

## Decisões de preparação e escopo

- Duplicatas exatas foram removidas, mantendo a primeira ocorrência.
- Faturas com `InvoiceNo` iniciado por `C` foram separadas como cancelamentos.
- Quantidades não positivas e preços negativos/ausentes foram separados como possíveis ajustes/devoluções.
- Itens com preço unitário zero foram mantidos.
- `CustomerID` e `Description` ausentes não foram imputados.
- Para as análises de mercadorias, foram excluídos códigos identificados como serviços/fretes/lançamentos administrativos, vales-presente e uma fatura integralmente estornada (`581483`), cuja contraparte de cancelamento (`C581484`) foi identificada na base.
- O teste de hipótese tem como unidade de análise o cliente: calcula-se primeiro o valor de cada pedido e depois a média dos pedidos por cliente.

## Limitações

A base descreve uma única loja e um período histórico; não possui custos para calcular lucro; tem valores ausentes; contém dois dezembros parciais; e os grupos do teste têm tamanhos distintos. O teste U de Mann–Whitney compara distribuições/ordenação, não deve ser interpretado automaticamente como teste de igualdade de médias ou medianas.

## Reflexão e divisão do trabalho

A reflexão sobre o uso de Python, as limitações e as conclusões está em `CONCLUSOES_REFLEXAO.md`. **Preencha nesse documento e nesta seção a divisão real das atividades e os nomes dos integrantes.** Não atribua tarefas sem confirmação.

## Entrega no GitHub

Crie um único repositório para a equipe, envie a pasta do projeto mantendo a estrutura acima e confira a execução dos dois notebooks na ordem indicada. A base original deve permanecer na pasta `dados/` sem alterações. O notebook principal para apresentação das análises é `analise_exploratoria_completa.ipynb`; o notebook de preparação fica como apoio para reproduzir a etapa de limpeza.
