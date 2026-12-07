# Análise de sets de LEGO (1970–2022)

Projeto em grupo da disciplina **C11 — Ciência de Dados com Python** (Inatel).

**Integrantes:** André Alves Araújo, Beatriz Fornereto Lacerda e Paulo Henrique Martins.

📓 **[Abrir o notebook](./analise_lego_sets.ipynb)**

## O projeto

Análise exploratória de **18.457 sets de LEGO** lançados entre 1970 e 2022, com dados do
Brickset: tema, grupo de tema, quantidade de peças, minifiguras, idade mínima recomendada e
preço de lançamento nos EUA.

**Limpeza:**

- Só entram os sets de montar (`category == 'Normal'`), que são **12.757**. Ficam de fora
  chaveiros, mochilas, livros, coleções que juntam vários sets (e contariam peças em dobro)
  e packs de peças avulsas.
- Em vez de apagar linhas com dados faltando, cada pergunta usa só os sets que têm o dado de
  que ela precisa. O preço, por exemplo, só existe a partir de 1991 e para cerca de 40% dos
  sets de montar.

## As 10 perguntas

1. A LEGO está fabricando sets cada vez mais complexos?
2. Como os lançamentos se comportaram durante a crise da empresa (1998–2004)?
3. Quais são os 10 temas com mais sets na história?
4. Linhas licenciadas e técnicas entregam kits maiores que as infantis?
5. Qual é a nota de corte para um set entrar no top 1% dos maiores?
6. Quais linhas de produto duraram mais tempo no mercado?
7. Quanto custa cada peça, e os temas licenciados cobram mais caro?
8. O que mais define o preço de um set?
9. Como mudam peças e preço conforme a faixa etária, e quanto cresceu o público adulto?
10. Quantos sets vêm com minifiguras, e quais temas entregam mais?

## Destaques

- A média de peças por set foi de **~126 nos anos 70 para ~472 nos anos 2020**, com
  correlação de **0,80** entre o ano e a média de peças.
- Durante a crise, a LEGO **não** lançou menos: a média de lançamentos subiu de **~159** para
  **~336 sets por ano**.
- A quantidade de peças é o que mais explica o preço (correlação de **0,87**).
- Uma peça custa cerca de **US$ 0,12**, e pela mediana licenciados (US$ 0,110) e temas
  próprios (US$ 0,120) cobram praticamente o mesmo.
- Um set entra no top 1% a partir de **2.195 peças**, e **9 dos 10 maiores** foram lançados
  de 2017 em diante.
- Os sets para adultos (16+) passaram de **3 em 2018 para 55 em 2022**.

## Como rodar

1. Baixe o `lego_sets.csv` do dataset
   [LEGO Dataset](https://www.kaggle.com/datasets/maggieakarn/lego-dataset) (Kaggle) e
   coloque na mesma pasta do notebook. No Colab, basta fazer upload na aba de arquivos.
2. Instale as dependências:

   ```sh
   pip install pandas numpy matplotlib seaborn
   ```

3. Execute o notebook do início ao fim.

O dataset não está no repositório; ele é baixado direto do Kaggle.
