<p align="center"><img src="assets/cover.png" alt="Wildfire forecasting in Rondônia" width="100%"/></p>

<h1 align="center">🔥 Previsão de Queimadas em Rondônia com Machine Learning</h1>

<p align="center">Análise dos focos de queimadas de Rondônia (INPE, 2015–2025) e modelo de Random Forest para prever a quantidade diária de focos em Porto Velho.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/TCC%20%C2%B7%20UNIR-2e8b57?style=flat-square" alt="TCC · UNIR"/>
</p>

<p align="center">
  🌐 <a href="https://gabcrrstt.github.io/queimadas/">Demonstração online</a> ·
  🚨 <a href="https://github.com/gabcrrstt/alerta-queimadas">Projeto de continuação: alerta-queimadas</a>
</p>

<details>
<summary>🇺🇸 English summary</summary>

Undergraduate thesis (TCC) in Computer Science on wildfire forecasting in Rondônia, Brazil. It uses INPE BDQueimadas hotspot data from 2015 to 2025, with exploratory analysis, feature engineering (lag variables and a dry-season flag) and four regression models. The final Random Forest predicts the daily number of fire hotspots in Porto Velho, reaching R² = 0.788 and MAE = 112.89 (cross-validated R² = 0.672). A live demo and a follow-up alert project are linked above.

</details>

## 📌 Sobre

As queimadas na Amazônia são um problema ambiental crítico, influenciado por fatores climáticos e antrópicos. Rondônia fica no chamado *arco do desmatamento* e tem muitos focos de calor, principalmente na estiagem.

Este trabalho de conclusão de curso em Ciência da Computação usa dados históricos e aprendizado de máquina para **estimar a quantidade diária de focos de queimadas em Porto Velho**, a partir de variáveis climáticas e temporais, como apoio ao monitoramento ambiental e à tomada de decisão.

## ✨ O que tem aqui

| Pasta / arquivo | O que faz |
|---|---|
| `tcc/analise/consolidacao/` | Junta os CSVs anuais em um único dataframe e faz a limpeza |
| `tcc/analise/features/` | Engenharia de variáveis (`eng_features.py`) |
| `tcc/analise/graficos/` | Gráficos: análise geral, sazonalidade, mapa de calor, intensidade (FRP), série temporal de Porto Velho, erro do modelo |
| `tcc/analise/modelos/` | Modelagem, competição entre modelos, treinamento e modelo final |
| `tcc/analise/main.py` | Pipeline completo em um arquivo |
| `tcc/data/` | CSVs anuais do INPE (2015–2025) e dados de modelagem de Porto Velho |
| `tcc/imagens/` | Gráficos gerados |

### Base de dados

- **Fonte:** INPE – BDQueimadas, período de 2015 a 2025, em CSV.
- **Variáveis principais:** precipitação, dias sem chuva, risco de fogo, FRP (*Fire Radiative Power*), localização (município e estado), data e hora.

### Metodologia

1. **Pré-processamento:** limpeza e padronização, conversão de datas, variáveis temporais, tratamento de valores ausentes.
2. **Análise exploratória:** tendência temporal, sazonalidade mensal, distribuição espacial dos focos, intensidade (FRP).
3. **Feature engineering:** variáveis climáticas agregadas, defasagens `lag_1` e `lag_2`, variável binária de estação seca.
4. **Modelagem:** Regressão Linear, SVR, Random Forest e Gradient Boosting.

### 🤖 Modelo final

- **Algoritmo:** Random Forest (regressão)
- **Local:** Porto Velho (RO)

| Métrica | Valor |
|---|---|
| R² | **0,788** |
| MAE | **112,89** |
| R² (validação cruzada) | **0,672** |

### Principais insights

- Forte **sazonalidade** (agosto a outubro).
- Alta **dependência temporal** (`lag_1`).
- Influência significativa das variáveis climáticas.

### Limitações

- Não inclui variáveis antrópicas diretamente.
- Dificuldade em prever eventos extremos.
- Usa dados históricos, sem tempo real.

### Trabalhos futuros

- Incluir NDVI (vegetação), umidade do solo e vento.
- Usar dados em tempo real.
- Testar redes neurais (LSTM).
- Expandir para outros municípios.

## 🖼 Telas

<p align="center">
  <img src="tcc/imagens/grafico_2_sazonalidade_mensal.png" alt="Sazonalidade mensal dos focos" width="48%"/>
  <img src="tcc/imagens/grafico_final_competicao_modelos.png" alt="Competição entre modelos" width="48%"/>
</p>
<p align="center">
  <img src="tcc/imagens/grafico_6_importancia_features.png" alt="Importância das variáveis" width="48%"/>
  <img src="tcc/imagens/grafico_final_serie_temporal.png" alt="Série temporal de Porto Velho" width="48%"/>
</p>

## 🛠 Tecnologias

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn e Folium (mapa de calor).

## ▶ Como rodar

O repositório não tem `requirements.txt`. Instale as bibliotecas usadas nos scripts:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn folium
```

Os scripts estão em `tcc/analise/` e leem os dados por caminhos relativos (por exemplo `dados_consolidados_2015_2025.csv`, gerado por `consolidacao/unico_dataframe.py` a partir dos CSVs de `tcc/data/`). Ajuste os caminhos ao seu diretório de trabalho antes de executar, por exemplo:

```bash
python tcc/analise/consolidacao/unico_dataframe.py
python tcc/analise/modelos/modelo_final.py
```

## 📂 Estrutura

```text
TCC-QUEIMADAS/
├── assets/cover.png
└── tcc/
    ├── analise/
    │   ├── consolidacao/
    │   ├── features/
    │   ├── graficos/
    │   ├── modelos/
    │   └── main.py
    ├── data/
    └── imagens/
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
