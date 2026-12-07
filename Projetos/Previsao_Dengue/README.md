# Previsão de casos de dengue em Taiwan

Projeto em grupo da disciplina **C11 — Ciência de Dados com Python** (Inatel).

**Integrantes:** André Alves Araújo, Beatriz Fornereto Lacerda e Paulo Henrique Martins.

📓 **[Abrir o notebook](./previsao_dengue_taiwan.ipynb)**

## O projeto

Análise e previsão da série histórica de casos confirmados de dengue em Taiwan, a partir de
**107.117 registros diários** entre janeiro de 1998 e setembro de 2024.

1. **Preparação:** os registros foram agrupados por mês pela data de início dos sintomas,
   formando uma série de **320 meses** (jan/1998 a ago/2024). Setembro de 2024 foi descartado
   por estar incompleto, com dados só até o dia 10.
2. **Decomposição:** separação da série em tendência, sazonalidade e resíduo
   (`seasonal_decompose`, modelo aditivo, período de 12 meses).
3. **Modelagem:** os últimos 24 meses ficaram de fora como teste, e dois modelos foram
   treinados e comparados:
   - **Holt-Winters**, com tendência e sazonalidade aditivas;
   - **SARIMA**, com os parâmetros escolhidos automaticamente pelo `auto_arima`.
4. **Previsão:** o SARIMA foi treinado de novo com a série inteira e projetou os 24 meses
   seguintes (set/2024 a ago/2026).

## Resultados

Erro dos modelos no período de teste (24 meses):

| Modelo | MAE | RMSE |
| --- | ---: | ---: |
| Holt-Winters | 1.279,68 | 2.580,50 |
| SARIMA | 1.128,86 | 2.738,56 |

O que a série mostra:

- **87%** dos casos se concentram entre agosto e novembro.
- Dois anos, **2015** (43.784 casos) e **2023** (26.706), somam **65,8%** de todos os casos
  da série (1998–2024).
- **95,4%** dos casos são de transmissão local e **4,6%** importados.

## Como rodar

1. Baixe o arquivo `Dengue_Daily_EN.csv` do dataset
   [Taiwan Dengue Daily Confirmed Cases 1998–2024](https://www.kaggle.com/datasets/taweilo/taiwan-dengue-daily-confirmed-cases-1998-2024)
   (Kaggle) e coloque na mesma pasta do notebook. No Colab, basta fazer upload na aba de
   arquivos.
2. Instale as dependências:

   ```sh
   pip install pandas numpy matplotlib statsmodels pmdarima scikit-learn
   ```

   O `root_mean_squared_error` exige o scikit-learn 1.4 ou mais recente.

3. Execute o notebook do início ao fim.

O dataset não está no repositório por causa do tamanho.
