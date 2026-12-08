# Análise Exploratória — Student Performance (Língua Portuguesa)

Trabalho prático da disciplina de **Análise Exploratória de Dados** (Bacharelado em Estatística — UFAM).

Análise descritiva e exploratória do arquivo `student-por.csv` (desempenho em Língua Portuguesa de estudantes de duas escolas secundárias portuguesas), disponível no [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/320/student%2Bperformance).

## Relatório publicado

https://isaacdepaula-boop.github.io/analise-exploratoria-student-performance/

## Conteúdo do repositório

- `index.qmd`: arquivo-fonte do relatório (Quarto + R)
- `student-por.csv`: banco de dados utilizado
- `_quarto.yml`: configuração do projeto (a saída HTML vai para `docs/`)
- `docs/`: relatório renderizado (publicado via GitHub Pages)

## Como reproduzir

1.  Instale o [R](https://cran.r-project.org/) e o [Quarto](https://quarto.org/).
2.  No R, instale o pacote necessário: `install.packages("tidyverse")` (o `knitr` é instalado junto com o Quarto/RStudio; se não, `install.packages("knitr")`).
3.  Mantenha `index.qmd` e `student-por.csv` na mesma pasta e execute no terminal: `quarto render`

## Integrantes

- Isaac Santos de Paula
