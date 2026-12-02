# Casos confirmados e mortes por COVID-19

Análise em R dos primeiros meses da pandemia de COVID-19 na Itália, no Brasil e em Portugal. Para cada país, o script traça um gráfico de linha com os casos confirmados acumulados no eixo horizontal e as mortes acumuladas no eixo vertical. Cada ponto reúne as duas contagens de uma mesma data, e a linha segue a ordem cronológica.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [`2020-03-21-COVID-19.R`](2020-03-21-COVID-19.R) | Lê os CSVs, seleciona os três países e gera os gráficos. |
| [`time_series_2019-ncov-Confirmed.csv`](time_series_2019-ncov-Confirmed.csv) | Série histórica de casos confirmados acumulados. |
| [`time_series_2019-ncov-Deaths.csv`](time_series_2019-ncov-Deaths.csv) | Série histórica de mortes acumuladas. |

## Fonte e período dos dados

Os CSVs foram obtidos no Humanitarian Data Exchange às 8h47 de 21 de março de 2020, no horário de Lisboa. [Novel Coronavirus (COVID-19) Cases Data](https://data.humdata.org/dataset/novel-coronavirus-2019-ncov-cases)

Os arquivos são uma cópia histórica com colunas diárias de 22 de janeiro a 20 de março de 2020. Os títulos dos gráficos indicam 23 de janeiro como data inicial, embora o script também inclua a coluna de 22 de janeiro.

## Como executar

1. Com o R instalado, instale o pacote `data.table` no console do R.

   ```r
   install.packages("data.table", repos = "https://cloud.r-project.org")
   ```

2. Clone o repositório e entre na pasta do projeto.

   ```sh
   git clone https://github.com/profmatheuspassos/01-COVID-19.git
   cd 01-COVID-19
   ```

3. Abra `2020-03-21-COVID-19.R` e remova a chamada inicial a `setwd(...)`, que aponta para um diretório local do autor. Salve o arquivo e, no terminal, execute o comando abaixo na pasta que contém o script e os dois CSVs.

   ```sh
   Rscript 2020-03-21-COVID-19.R
   ```

O script grava `italia.png`, `brasil.png` e `portugal.png` na pasta do projeto. Cada imagem tem 1920 × 1080 pixels.

## Licença

O código está sob a [licença MIT](LICENSE).
