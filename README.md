# Mudanças Climáticas e Temperatura

Projeto final da disciplina SI204.

**Integrantes:**
- Bruno Ferreira de Oliveira (RA 257198)
- Henriquy Dias Terto Alves (RA 312894)

**Site do projeto:** https://bruno-ferreira-de-oliveira.github.io/MudancasClimaticas/

## O que o projeto faz

Analisa os dados horários das estações meteorológicas automáticas do INMET, de janeiro de 2020 a outubro de 2026, e gera quatro gráficos:

1. Evolução da temperatura média diária;
2. Média de chuva acumulada por mês;
3. Distribuição de frequência das temperaturas (histograma);
4. Relação entre temperatura e umidade do ar (dispersão).

O site mostra esses gráficos para cada estado do Brasil (média de todas as estações do estado) e para a capital de cada estado, além de um gráfico que compara a temperatura média de cada mês ano a ano.

## Arquivos

| Arquivo | O que é |
|---|---|
| `main.py` | Gera os 4 gráficos para a estação A701 (São Paulo - Mirante) |
| `gerar_dados_site.py` | Faz as mesmas contas para todos os estados e capitais e gera o `dados.js` |
| `index.html` | Página do site (abre direto no navegador) |
| `dados.js` | Dados usados pelo site, gerados pelo `gerar_dados_site.py` |

## Como executar

### 1. Instalar as bibliotecas

É preciso ter o Python 3 instalado. Depois, no terminal:

```
pip install pandas numpy matplotlib seaborn
```

### 2. Baixar os dados do INMET

1. Acesse https://portal.inmet.gov.br/dadoshistoricos
2. Baixe os arquivos anuais de 2020 a 2026 (`2020.zip`, `2021.zip`, ...).
3. Crie uma pasta chamada `csv` ao lado dos arquivos `.py`.

### 3. Rodar o `main.py` (gráficos de São Paulo)

Coloque dentro de `csv/` só os arquivos da estação A701, que têm `A701_SAO PAULO - MIRANTE` no nome (um por ano). Depois:

```
python main.py
```

Os 4 gráficos abrem um de cada vez. Feche a janela de um para ver o próximo.

### 4. Gerar os dados do site (todos os estados)

Extraia os zips inteiros dentro de `csv/` (pode deixar as subpastas, como a `2025/`). Crie também uma pasta `site/`. Depois:

```
python gerar_dados_site.py
```

São cerca de 4.100 arquivos, e leva uns 2 minutos. O resultado é o arquivo `site/dados.js`. Para usar no site, copie esse arquivo para o lado do `index.html`.

### 5. Abrir o site

Abra o `index.html` no navegador (duplo clique) ou acesse o link do GitHub Pages acima.

## Fonte dos dados

INMET - Instituto Nacional de Meteorologia, Dados Históricos: https://portal.inmet.gov.br/dadoshistoricos
