# State of Data Brazil: salary range calculator

The machine learning app behind my **1st place** entry in the 2022 *Challenge State of Data Brazil*, a Kaggle data analysis competition run by [Data Hackers](https://www.datahackers.news/), a Brazilian data community.

The app estimates the monthly salary range of a data professional in Brazil from their profile: demographics, role, experience and technical skills. The interface is in Portuguese.

## Results in the challenge

| Edition | Result | Notebook (in Portuguese) |
| --- | --- | --- |
| 2022 | 🥇 1st place | [Um caminho para os melhores salários - versão com ML](https://www.kaggle.com/code/luizweb/um-caminho-para-os-melhores-sal-rios-vers-o-com-ml) |
| 2023 | 🥉 3rd place | [Área de Dados: Oportunidades além das Exatas - GPT](https://www.kaggle.com/code/luizweb/rea-de-dados-oportunidades-al-m-das-exatas-gpt) |

- **2022, "A path to the best salaries":** what the best-paid data professionals in Brazil have in common, with this calculator as the closing piece.
- **2023, "Data careers: opportunities beyond the exact sciences":** how people from the humanities and biological sciences are entering the field, with a GPT-based chat to ask questions about the survey. That chat is not part of this repository.

## In the news

All in Portuguese, by Data Hackers:

- [The 10 finalists of the 2022 challenge](https://www.datahackers.news/p/melhor-analise-mercado) (August 2022)
- [Live with Luiz Simões, winner of the 2022 edition](https://www.youtube.com/watch?v=xATvgXKNbGs) (video, July 2023)
- [The winners of the 2023 challenge](https://www.datahackers.news/p/ganhadores-challenge) (August 2023)

## How it works

- **Data:** `dados_modelo_stateofdata.csv`, 2,357 survey responses prepared from the [State of Data Brazil 2021 dataset](https://www.kaggle.com/datasets/datahackers/state-of-data-2021), with 35 features.
- **Model:** a scikit-learn logistic regression that predicts one of 13 salary ranges, trained when you ask for an estimate.
- **Interface:** a Streamlit form, all in `app.py`.

This is a 2022 study project. The estimates reflect the 2021 survey, not today's market.

## Run locally

The dependencies are pinned to 2022 versions, so it needs Python 3.10. With [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/luizsimoesai/stateofdata_kaggle.git
cd stateofdata_kaggle
uv run --no-project --python 3.10 --with-requirements requirements.txt streamlit run app.py
```

## About the survey

State of Data Brazil is an annual survey of the Brazilian data job market by Data Hackers and Bain & Company. The datasets are on Kaggle: [2021](https://www.kaggle.com/datasets/datahackers/state-of-data-2021), [2022](https://www.kaggle.com/datasets/datahackers/state-of-data-2022) and [2023](https://www.kaggle.com/datasets/datahackers/state-of-data-brazil-2023).
