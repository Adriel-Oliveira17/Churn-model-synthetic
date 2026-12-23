# Modelo de Churn em Plataforma de Assinatura Digital

Projeto de classificação binária para estimar a probabilidade de cancelamento (**churn**) de clientes de uma plataforma de assinatura digital e montar uma lista de clientes em risco para ações de retenção.

O projeto evoluiu em duas frentes que se complementam:

1. **Modelagem:** tratamento dos dados, engenharia de variáveis, treinamento de um Random Forest, escolha do limiar na validação e avaliação final no teste.
2. **Engenharia e visualização:** pipeline em camadas bronze, silver e gold com PySpark no Databricks, tabelas analíticas de indicadores e segmentos, lista de clientes ativos em risco e dashboard no Power BI.

## Base de dados

A base é **sintética** e representa clientes de uma plataforma de assinatura digital.

- Arquivo original: `dados_churn_sintetico.csv`
- Registros originais: **50.250**
- Clientes únicos: **50.000**
- Linhas duplicadas: **250**
- Colunas originais: **23**
- Data de corte: **2026-12-01**
- Taxa de churn: aproximadamente **17,1%**
- Variável alvo: `churn`
  - `1`: cliente cancelou
  - `0`: cliente permaneceu ativo

As variáveis incluem perfil do cliente, região, canal de aquisição, tipo de plano, ciclo de cobrança, valor mensal, método de pagamento, atrasos, desconto, minutos de uso, logins, funcionalidades utilizadas, armazenamento, chamados de suporte e tempo de resolução.

## Estrutura do repositório

```text
.
├── notebooks/
│   ├── 01_tratamento_bronze_silver.ipynb
│   ├── 02_modelo_churn.ipynb
│   ├── 03_camada_gold.ipynb
│   └── 04_lista_clientes_risco.ipynb
├── dados/
│   ├── dados_churn_sintetico.csv
│   └── silver_churn.csv
├── gold/
│   ├── kpis_gerais.csv
│   ├── churn_plano.csv
│   ├── churn_canal.csv
│   ├── churn_regiao.csv
│   ├── churn_tempo.csv
│   ├── churn_mes_cadastro.csv
│   └── lista_clientes_risco.csv
└── dashboard/
    ├── dashboard-01-visao-geral.png
    ├── dashboard-02-regiao-tempo.png
    └── dashboard-03-clientes-risco.png
```

- `notebooks/01_tratamento_bronze_silver.ipynb`: limpeza e padronização da base em PySpark (bronze para silver).
- `notebooks/02_modelo_churn.ipynb`: engenharia de variáveis, treinamento e avaliação do modelo.
- `notebooks/03_camada_gold.ipynb`: tabelas de indicadores da camada gold.
- `notebooks/04_lista_clientes_risco.ipynb`: inferência nos clientes ativos e lista de risco.
- `dados/dados_churn_sintetico.csv`: base original, antes do tratamento.
- `dados/silver_churn.csv`: base tratada gerada pelo notebook de tratamento.
- `gold/`: tabelas de indicadores e lista de clientes em risco consumidas pelo dashboard.
- `dashboard/`: capturas das três páginas do dashboard no Power BI.

## Tratamento dos dados

A base original foi construída com problemas comuns em dados reais: duplicatas, valores faltantes, categorias escritas de formas diferentes, valores monetários como texto, datas em formatos diferentes e valores impossíveis, como minutos de uso negativos.

Os principais tratamentos foram:

- comparação das linhas duplicadas para verificar se os registros do mesmo cliente tinham informações diferentes;
- remoção das duplicatas, mantendo o primeiro registro de cada cliente;
- preenchimento do tempo de resolução com zero quando o cliente não abriu chamado de suporte;
- criação de `idade_ausente` antes do preenchimento das idades faltantes, para distinguir idade real de idade imputada;
- preenchimento das idades nulas com a mediana;
- padronização dos nomes das regiões e dos planos;
- conversão de `valor_mensal` de texto com `R$` e vírgula decimal para número;
- preenchimento dos valores mensais nulos pela média do grupo formado por plano, ciclo de cobrança e desconto;
- estimativa dos minutos de uso faltantes a partir dos logins e da mediana de minutos por login;
- criação de `respondeu_pesquisa` a partir da presença ou ausência da nota NPS;
- padronização das datas de cadastro e último acesso;
- invalidação de idades abaixo de 18 ou acima de 100 anos, com atualização de `idade_ausente` e preenchimento pela mediana do grupo;
- invalidação de minutos de uso negativos e nova estimativa usando minutos por login.

Ao final, o notebook exporta a base tratada da camada silver.

## Engenharia de variáveis

No notebook do modelo, foram criadas variáveis comportamentais a partir da data de corte de **2026-12-01**:

- `tempo_contrato_dias`: dias entre o cadastro e a data de corte;
- `recencia_ultimo_acesso_dias`: dias desde o último acesso;
- `armazenamento_usado_pct`: fração do limite de armazenamento utilizada;
- `adocao_funcionalidades`: funcionalidades usadas em relação ao limite do plano;
- `diferenca_minutos`: diferença entre os minutos de uso do mês atual e do mês anterior;
- `variacao_uso_pct`: variação percentual do uso, protegida contra divisão por zero e limitada ao intervalo de -1 a 5;
- `queda_brusca`: indicador de queda de uso superior a 50%.

As variáveis categóricas `regiao`, `canal_aquisicao`, `tipo_plano`, `metodo_pagamento` e `ciclo_cobranca` foram transformadas com one-hot encoding.

## Prevenção de vazamento

As colunas abaixo ficaram fora do modelo por representarem informações posteriores ao cancelamento:

- `nota_nps`
- `pesquisa_motivo_saida`
- `respondeu_pesquisa`

Também ficaram fora `cliente_id`, `data_cadastro` e `data_ultimo_acesso`. As datas foram usadas apenas para construir tempo de contrato e recência.

## Modelagem e validação

A base tratada foi dividida de forma estratificada em:

- **treino:** 60%;
- **validação:** 20%;
- **teste:** 20%.

O modelo utilizado foi um **Random Forest** com:

- `n_estimators = 300`;
- `min_samples_leaf = 9`;
- `random_state = 42`.

Foram comparadas duas configurações de peso de classe:

- `class_weight = None`;
- `class_weight = 'balanced'`.

Para cada configuração, foram testados limiares de **0,25 a 0,70**, em passos de **0,05**. A combinação vencedora foi escolhida pelo maior F1 na validação. O conjunto de teste foi reservado para a avaliação final.

## Resultados

### Validação

A melhor combinação foi `class_weight = None` com limiar **0,30**.

| Métrica | Resultado |
|---|---:|
| Precisão | 0,5257 |
| Recall | 0,5921 |
| F1 | 0,5569 |
| Clientes na lista de risco | 19,27% |

### Teste

| Métrica | Resultado |
|---|---:|
| ROC-AUC | 0,8387 |
| PR-AUC | 0,5829 |
| Precisão da classe churn | 0,53 |
| Recall da classe churn | 0,59 |
| F1 da classe churn | 0,56 |
| Acurácia | 0,84 |
| Clientes na lista de risco | 19,14% |

Matriz de confusão no teste:

```text
[[7381  908]
 [ 705 1006]]
```

Leitura da matriz:

- **1.914 clientes** entraram na lista de risco;
- **1.006** deles realmente cancelaram;
- **908** foram falsos alarmes;
- **705** cancelamentos não foram capturados pela lista.

Como a taxa de churn no teste foi de aproximadamente **17,11%**, a precisão de cerca de **52,6%** mostra que a lista concentra clientes com risco bem maior que o da base geral. A PR-AUC de **0,5829** também deve ser comparada a essa prevalência de 0,1711, e não apenas ao valor máximo de 1.

## Como interpretar o limiar

O limiar de **0,30** foi escolhido por maximizar o F1 na validação, mas maior F1 nem sempre significa melhor decisão para o negócio.

- Um limiar menor coloca mais clientes na lista, tende a aumentar o recall e pode ser melhor quando perder um cliente custa muito mais que fazer uma abordagem de retenção.
- Um limiar maior reduz a lista, tende a aumentar a precisão e pode ser melhor quando a ação de retenção é cara ou a equipe tem pouca capacidade de atendimento.

Na validação, por exemplo, usar `class_weight = 'balanced'` com limiar 0,45 elevou o recall para **0,7049**, mas colocou **26,40%** dos clientes na lista de risco e reduziu a precisão para **0,4568**.

## Como executar

Instale as bibliotecas utilizadas:

```bash
pip install pandas numpy scikit-learn jupyter
```

Depois, execute os notebooks nesta ordem:

1. `notebooks/01_tratamento_bronze_silver.ipynb`, para gerar a base tratada da silver;
2. `notebooks/02_modelo_churn.ipynb`, para treinar o modelo e reproduzir a avaliação; depois `03_camada_gold.ipynb` e `04_lista_clientes_risco.ipynb`.

Os arquivos CSV devem estar na mesma pasta dos notebooks.

## Pipeline bronze, silver e gold

A mesma base foi reorganizada no Databricks em camadas, para reproduzir em escala pequena o fluxo usado por times de dados:

- **Bronze:** leitura do CSV original, sem alteração, como fonte bruta.
- **Silver:** tratamento com PySpark, espelhando as regras do notebook de limpeza: duplicatas conferidas como cópias exatas do mesmo cliente, datas em formatos mistos tratadas, nulos e valores impossíveis corrigidos. Os minutos de uso faltantes foram estimados pela mediana de minutos por login, considerando apenas clientes com login maior que zero.
- **Gold:** tabelas prontas para consumo, geradas a partir da silver e do modelo:
  - KPIs gerais da base;
  - resumos de churn por tipo de plano, canal de aquisição, região, tempo de contrato e mês de cadastro, com clientes, cancelamentos, taxa de churn e receita mensal dos ativos em cada segmento;
  - lista de clientes ativos em risco, com a probabilidade estimada pelo modelo.

Os resumos por segmento são gerados por uma única função reutilizável, que recebe o nome da coluna de agrupamento e devolve as mesmas métricas para qualquer recorte. A receita mensal de cada segmento soma apenas clientes ativos (`churn = 0`), de forma consistente com a receita dos KPIs gerais. As conferências fecham em **50.000 clientes** e **8.554 cancelamentos** em cada recorte.

Para leitura no Power BI em português, os CSVs da gold são exportados com separador `;`, vírgula decimal e o segmento como coluna, via `reset_index()` antes de salvar.

## Indicadores e leituras de negócio

| Indicador | Valor |
|---|---:|
| Clientes | 50.000 |
| Clientes ativos | 41.446 |
| Cancelamentos | 8.554 |
| Taxa de churn | 17,11% |
| Receita mensal dos ativos | R$ 4.872.101,58 |
| Receita mensal perdida com cancelamentos | cerca de R$ 892 mil |

Leituras que os recortes da gold sustentam:

- O plano **Básico** concentra o maior churn, cerca de **19,8%**, contra cerca de **12,1%** do **Enterprise**. O plano de entrada retém pior, mesmo respondendo pela menor receita mensal dos ativos entre os três planos.
- **Ads Pago** é o canal com maior taxa de churn, cerca de **19%**, enquanto **Indicação** tem a menor, cerca de **13,7%**. O canal pago traz cliente que cancela mais, o que pesa duas vezes: custo de aquisição e vida útil menor.
- Receita e churn contam histórias diferentes por segmento, por isso o dashboard mostra os dois lado a lado: onde a taxa é alta nem sempre é onde a receita concentrada está.

## Lista de clientes em risco

Com o limiar de **0,30** escolhido na validação, o modelo foi retreinado na base completa e aplicado aos clientes ainda ativos. Esse segundo passo é inferência, não novo treinamento: o modelo já treinado estima a probabilidade de cancelamento de quem ainda não cancelou.

- **2.933 clientes ativos** ficaram acima do limiar, **7,08%** dos ativos.
- A receita mensal associada a essa lista é de cerca de **R$ 286 mil**.
- A lista é uma priorização para ação de retenção, não uma certeza de cancelamento: na avaliação em teste, cerca de metade dos alertas correspondia a cancelamentos reais, com concentração de risco muito acima da taxa geral de 17,11%.

## Dashboard no Power BI

O dashboard consome as tabelas gold e resume o projeto para leitura gerencial:

- cartões de KPI no topo: clientes, ativos, cancelamentos, receita mensal perdida, receita mensal dos ativos e taxa de churn;
- taxa de churn e receita mensal dos ativos por tipo de plano;
- receita mensal dos ativos por canal de aquisição, com a taxa de churn por canal ao lado para completar a leitura;
- tema visual próprio em violeta escuro, com a pior barra de cada gráfico destacada em magenta.

<!-- Inserir aqui a captura final do dashboard, por exemplo: ![Dashboard de churn](dashboard-churn.png) -->

## Limitações e próximos passos

- A base é sintética, então os resultados não devem ser interpretados como desempenho esperado em uma operação real.
- A interpretação temporal depende de as variáveis de uso terem sido medidas antes do cancelamento e de o churn representar um evento posterior à data de corte.
- Algumas imputações do notebook de tratamento foram calculadas na base completa antes da divisão em treino, validação e teste. Uma evolução metodológica seria ajustar essas imputações somente no treino e aplicar os valores aprendidos à validação e ao teste.
- O limiar foi escolhido pelo F1. Em uma aplicação real, ele também deveria considerar custo da retenção, valor do cliente, capacidade da equipe e retorno esperado da ação.
- Próximas comparações possíveis incluem regressão logística como baseline interpretável, Gradient Boosting ou LightGBM, calibração das probabilidades e análise das variáveis mais importantes.
