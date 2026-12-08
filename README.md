# Tutorial: atualizar a cesta de consumo de um IPC com a POF 2017-2018

Tutorial simplificado sobre como usar os microdados da Pesquisa de Orçamentos
Familiares (POF 2017-2018) do IBGE para atualizar a cesta de bens e serviços e
os pesos de um Índice de Preços ao Consumidor (IPC), com código em `R`.

**Ver o tutorial:** <https://lincolntsilva.github.io/atualizar-cesta-ipc/>

> **Aviso:** material didático. O objetivo não é replicar o cálculo do IBGE,
> mas mostrar, de maneira simples, os principais pontos da construção de uma
> cesta de consumo: população-objetivo, tradutor POF–SNIPC, estimação com o
> desenho amostral, seleção dos subitens e cálculo dos pesos. Algumas etapas
> foram simplificadas: por exemplo, o tutorial exclui as despesas do grupo de
> agregados e as redistribuições pelo tradutor, usa as despesas pelo valor
> bruto (sem a despesa líquida de automóveis usados, seguros e outros) e usa
> o rendimento total da POF como aproximação do rendimento familiar monetário
> disponível, tanto na faixa de 1 a 40 salários mínimos quanto na ponderação
> das áreas.
> Os resultados ilustram o método e não substituem os pesos oficiais do IPCA e
> do INPC. A metodologia oficial está na publicação do IBGE citada nas
> Referências.

## Conteúdo

| Arquivo | O que é |
|---|---|
| `atualizar_cesta_ipc.qmd` | Tutorial em Quarto: leitura dos microdados, tradutor POF–SNIPC, despesas anuais, desenho amostral, estimativas com `survey`/`srvyr` e com `dplyr`, redistribuição dos pesos, peso das áreas, gráficos e comparação com a cesta oficial do IPCA |
| `index.html` | O tutorial renderizado, num arquivo só (imagens, tabelas e gráficos interativos incluídos) |
| `imagens/` | Figuras usadas no tutorial |

## Como ver o tutorial

O tutorial está publicado em
<https://lincolntsilva.github.io/atualizar-cesta-ipc/>. Também dá para baixar
o `index.html` e abrir no navegador: ele não precisa de `R` nem de internet.

## Como rodar

1. Instale o [R](https://cran.r-project.org/) e o [Quarto](https://quarto.org/).
   O RStudio é opcional.
2. Renderize o tutorial, no RStudio (botão **Render**) ou no terminal:

   ```bash
   quarto render atualizar_cesta_ipc.qmd
   ```

   Na primeira vez, o tutorial baixa do site do IBGE, para a pasta `dados/`,
   os arquivos da POF que ainda não estiverem lá: os microdados, a
   documentação e o tradutor POF–SNIPC (cerca de 150 MB no total). Os pacotes
   que faltarem são instalados automaticamente. Para isso, é preciso internet.

### Pacotes usados

`pacman`, `zip`, `readr`, `rio`, `dplyr`, `tidyr`, `stringr`, `survey`,
`srvyr`, `knitr`, `ggplot2` e `plotly`.

Sem internet no local, instale os pacotes antes:

```r
install.packages(c(
  'pacman', 'zip', 'readr', 'rio', 'dplyr', 'tidyr', 'stringr', 'survey',
  'srvyr', 'knitr', 'ggplot2', 'plotly'
))
```

## Dados

Os microdados e a documentação da POF não estão neste repositório: são
grandes e estão disponíveis no
[site do IBGE](https://www.ibge.gov.br/estatisticas/sociais/rendimento-despesa-e-consumo/9050-pesquisa-de-orcamentos-familiares.html?=&t=microdados).
O tutorial baixa os arquivos automaticamente.

## Referências

- FMI; OIT; EUROSTAT; UNECE; OCDE; BANCO MUNDIAL. [Consumer Price Index Manual: Concepts and Methods](https://www.imf.org/-/media/files/data/cpi/cpi-manual-concepts-and-methods.pdf). Washington, DC: Fundo Monetário Internacional, 2020.
- IBGE. [Sistema Nacional de Índices de Preços ao Consumidor: estruturas de ponderação a partir da Pesquisa de Orçamentos Familiares 2017-2018](https://www.ibge.gov.br/biblioteca/visualizacao/livros/liv101711.pdf). Rio de Janeiro: IBGE, 2020. (Relatórios metodológicos, v. 46). Metodologia oficial de atualização das cestas do IPCA, do IPCA-15 e do INPC.
- IBGE. [Pesquisa de Orçamentos Familiares 2017-2018: primeiros resultados](https://biblioteca.ibge.gov.br/visualizacao/livros/liv101670.pdf). Rio de Janeiro: IBGE, 2019.
- IBGE. [Pesquisa de Orçamentos Familiares](https://www.ibge.gov.br/estatisticas/sociais/rendimento-despesa-e-consumo/9050-pesquisa-de-orcamentos-familiares.html): página da pesquisa, com publicações, microdados, documentação e programas de leitura.
