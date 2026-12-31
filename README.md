# Breaking Through and Lasting

**What lifts a song into the US Top 10, and which artists do it again?**

A data science project on 20,405 songs from the Billboard Hot 100, made for IJC437 Introduction to Data Science at the University of Sheffield.

[Project page](https://zbayramova1-ijc437student.github.io/Breaking-Through-and-Lasting/) · [Notebook](Introduction_to_Data_Science_Report.ipynb)

## Research questions

1. What best predicts whether a chart song reaches the Top 10: its sound, its lyrics, its genre or its artist's record?
2. How often do artists return to the Top 10 within five years of their first hit, and what best predicts a return?
3. Do the same kinds of information matter for breaking through and for lasting?

## Key findings

- **Genre is the best single clue for a hit.** It scored 0.71, where 0.5 is guessing and 1 is perfect. All the information together scored 0.76.
- **Sound alone says little.** Top 10 songs are only slightly more danceable than other chart songs.
- **Most artists do not return.** About 37% had another Top 10 hit within five years, usually quickly.
- **A return is hard to predict.** The artist model scored 0.56. Part of the gap comes from having fewer artists than songs.

![ROC-AUC for each type of information](docs/figures/blocks_compared.png)

## How it works

![The five steps of the project](docs/figures/methodology.png)

## Run the code

**In Google Colab (nothing to install)**

1. [Open the notebook in Colab](https://colab.research.google.com/github/zbayramova1-ijc437student/Breaking-Through-and-Lasting/blob/main/Introduction_to_Data_Science_Report.ipynb).
2. Choose **Runtime > Run all**.

**On your own computer (Python 3.10 or later)**

```
git clone https://github.com/zbayramova1-ijc437student/Breaking-Through-and-Lasting.git
cd Breaking-Through-and-Lasting
pip install -r requirements.txt
jupyter notebook Introduction_to_Data_Science_Report.ipynb
```

The notebook downloads the data (about 73 MB) the first time it runs. A full run takes about 10 minutes. The random seed is 42, so the results should be the same each time. Small differences are possible with other versions of the packages.

## What is in this repository

| Path | Content |
| --- | --- |
| `Introduction_to_Data_Science_Report.ipynb` | The full analysis, with explanations and results |
| `requirements.txt` | The Python packages needed |
| `docs/` | The project page and its charts |

When you run the notebook, it also creates `figures/` with the charts and `outputs/` with the result tables.

## Limitations

- About a third of the chart is missing from 2011.
- All songs had already entered the Hot 100, so the results do not apply to songs that never charted.
- The results show links between the information and success, not causes.

## Data

Silva, M. O., Mota, L., & Moro, M. M. (2019). *MusicOSet: An enhanced open dataset for music data mining* (Version 2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.4904639

The data is not stored here. The notebook downloads it from its authors.

## Author

Zeinab Bayramova, MSc Data Science, University of Sheffield
