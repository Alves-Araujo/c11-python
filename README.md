<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <img src="./assets/banner-light.svg" width="100%" alt="C11 · Python">
  </picture>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=E6EDF3"><img src="https://img.shields.io/badge/Python-EFF2F5?style=flat-square&logo=python&logoColor=1F2328" height="22" alt="Python"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/NumPy-161B22?style=flat-square&logo=numpy&logoColor=E6EDF3"><img src="https://img.shields.io/badge/NumPy-EFF2F5?style=flat-square&logo=numpy&logoColor=1F2328" height="22" alt="NumPy"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Pandas-161B22?style=flat-square&logo=pandas&logoColor=E6EDF3"><img src="https://img.shields.io/badge/Pandas-EFF2F5?style=flat-square&logo=pandas&logoColor=1F2328" height="22" alt="Pandas"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Jupyter-161B22?style=flat-square&logo=jupyter&logoColor=E6EDF3"><img src="https://img.shields.io/badge/Jupyter-EFF2F5?style=flat-square&logo=jupyter&logoColor=1F2328" height="22" alt="Jupyter"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Colab-161B22?style=flat-square&logo=googlecolab&logoColor=E6EDF3"><img src="https://img.shields.io/badge/Colab-EFF2F5?style=flat-square&logo=googlecolab&logoColor=1F2328" height="22" alt="Google Colab"></picture>
</p>

Repositório dedicado aos meus estudos, exercícios e anotações em Python, organizado por atividades práticas.

> 📖 **Repositório de consulta.** Os notebooks estão com as saídas salvas, então dá para ler tudo direto pelo GitHub, sem executar nada. Os datasets usados nos exercícios acompanham as respectivas pastas, exceto os da Atividade 07.

---

### Projetos

*   **[Previsão de casos de dengue em Taiwan](./Projetos/Previsao_Dengue/)** — projeto em grupo
    *   Série temporal de 1998 a 2024 (107 mil registros) agregada por mês, decomposta em tendência e sazonalidade e prevista com Holt-Winters e SARIMA, comparados por MAE e RMSE.
    *   Bibliotecas: `pandas`, `statsmodels`, `pmdarima`, `scikit-learn` e `matplotlib`.

*   **[Análise de sets de LEGO (1970–2022)](./Projetos/LEGO_Sets/)** — projeto em grupo
    *   Análise exploratória de 18 mil sets em 10 perguntas, da complexidade dos kits ao longo das décadas ao preço por peça e ao crescimento do público adulto.
    *   Bibliotecas: `pandas`, `numpy`, `matplotlib` e `seaborn`.

---

### Estrutura do Repositório

*   **[Atividade 01](./Atividades/Atividade_01/)**
    *   Exercícios práticos focados em fundamentos e lógica básica de programação.

*   **[Atividade 02](./Atividades/Atividade_02/)**
    *   Introdução e manipulação avançada de arrays e matrizes utilizando a biblioteca NumPy.
    *   Criação, concatenação e ordenação de vetores pares utilizando funções matemáticas.
    *   Geração de matrizes aleatórias bidimensionais, análise de dimensões (`shape`) e verificação de paridade sobre o total de elementos.
    *   Desenvolvimento de um mini-jogo "Campo Minado" utilizando matrizes 2x2, posicionamento aleatório de itens e laços de repetição com interrupção condicional.
    *   Cálculos estatísticos aplicados a matrizes (como médias de linhas/colunas e identificação de valores máximos) e contagem de frequência de elementos específicos utilizando `np.unique`.
    *   Operações matemáticas unificadas entre arrays, cálculo de soma total e remodelagem condicional da estrutura dimensional (`reshape`) baseada em restrições de valores.

*   **[Atividade 03](./Atividades/Atividade_03/)**
    *   Exercícios práticos manipulando diferentes estruturas de dados em Python, como listas (incluindo ordenação e fatiamento), conjuntos (operações de união, intersecção e diferença) e dicionários.
    *   Inclui lógicas condicionais e laços de repetição aplicados a cenários práticos como tabelas de campeonatos de futebol, comparação de estoque entre lojas e cálculo de média escolar de alunos.

*   **[Atividade 04](./Atividades/Atividade_04/)**
    *   Introdução à análise de dados em Python utilizando a biblioteca `pandas`.
    *   Exercícios resolvidos analisando um dataset de missões espaciais (`space.csv`), abordando a leitura de arquivos separados por ponto e vírgula, filtragem de dados específicos e cálculos de porcentagem de sucesso.
    *   Aplicações de funções estatísticas e de agrupamento do Pandas, como o cálculo de média de gastos (`mean()`), obtenção de valores máximos (`max()`) e contagem da quantidade de missões por empresa com `value_counts()`.

*   **[Atividade 05](./Atividades/Atividade_05/)** — Pandas
    *   Criação e operações com `Series`, seleção de linhas e colunas com `loc` e `iloc` e fatiamento de `DataFrames`.
    *   Análise do dataset de países (`paises.csv`): filtros por região, agrupamentos com `groupby` (média de alfabetização e estatísticas de população por região), funções aplicadas com `apply()` e exportação de novos arquivos CSV.

*   **[Atividade 06](./Atividades/Atividade_06/)** — Visualização de dados
    *   Gráficos com `matplotlib` a partir dos datasets de países (`paises.csv`) e de missões espaciais (`space.csv`): linhas com estilos customizados, barras, pizza, dispersão e `subplots` lado a lado.
    *   Gráficos com `seaborn`: correlações em heatmap, distribuições com histograma e curva de densidade, boxplots e regplots, usando também os datasets `iris`, `titanic` e `mpg` do próprio Seaborn.

*   **[Atividade 07](./Atividades/Atividade_07/)** — Séries temporais
    *   Leitura de datas como índice, plotagem das séries e decomposição em tendência, sazonalidade e resíduo com `seasonal_decompose` (`statsmodels`).
    *   Escolha entre decomposição aditiva e multiplicativa de acordo com o comportamento de cada série, com a interpretação escrita dos resultados (tráfego aéreo de passageiros e emissões de CO₂).
    *   Os datasets `airtravel.csv` e `co2_emissions.csv` fazem parte do material da disciplina e não estão incluídos; os gráficos e as respostas ficam visíveis pelas saídas salvas.

*   **[Simulados](./Simulados/)**
    *   Resolução do Simulado P1 estruturado no Google Colab.
    *   Importação de datasets externos (`paises.csv`) utilizando NumPy, fatiamento de matrizes (slicing) para extrair informações específicas como País, Região, População e Área, e manipulação de arrays bidimensionais.

---
