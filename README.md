# House Prices - Advanced Regression Techniques

Trabalho da disciplina de Machine Learning: solução completa para o desafio do Kaggle
[House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques).

## Conteúdo

- [`house_prices_notebook.ipynb`](./house_prices_notebook.ipynb) — notebook completo, com todas as etapas
  do projeto: introdução, exploração, preparação dos dados, modelagem, validação cruzada, avaliação e
  conclusão.
- `submission.csv` — previsões finais geradas pelo modelo, no formato exigido pela competição.
- `requirements.txt` — dependências necessárias para reproduzir o notebook.
- `data/` — deve conter `train.csv` e `test.csv`, baixados da [página de dados da competição](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data).

## Resumo

O objetivo é prever o preço de venda de imóveis residenciais (`SalePrice`) a partir de 79 variáveis
explicativas. O notebook cobre todo o pipeline: tratamento de dados faltantes, engenharia de features,
codificação de variáveis categóricas, normalização, comparação de 5 modelos de regressão com validação
cruzada de 5 folds, ajuste de hiperparâmetros e avaliação detalhada dos resultados.

**Modelo final:** Lasso Regression (com seleção automática de features), alcançando RMSE ≈ 0.116 em
log(SalePrice) e R² ≈ 0.90 em previsões fora da amostra.

## Como reproduzir

Veja a seção "9. Documentação e Reprodutibilidade" no próprio notebook para o passo a passo completo.