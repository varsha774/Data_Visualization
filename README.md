# Data Visualization with Matplotlib & Seaborn

## Project overview
A beginner-level analysis of the Iris flower dataset (150 flowers, 3 species, 4 measurements in cm). The notebook inspects and checks the data, then visualises it with five charts.

- [Notebook with code and outputs](Data_Visualization.ipynb)
- [Saved chart images](charts/)
- [Written takeaways](chart_takeaways.md)

## Objectives
- Inspect and verify a dataset with Pandas.
- Build clear, labelled charts with Matplotlib and Seaborn.
- Compare the three species and look at how measurements are related.
- Write short conclusions supported by the data.

## Dataset source
https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv (from the seaborn-data repository). A copy is saved as `iris.csv`.

Data preparation: there are no missing values. One row is an exact duplicate of another; it was kept, because two flowers can share measurements recorded to 0.1 cm and nothing shows it is an error.

## Technologies used
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook (all free).

## Charts created
| Chart | File |
|---|---|
| Histogram of sepal length | `charts/histogram.png` |
| Box plot of petal length by species | `charts/boxplot.png` |
| Scatter plot of sepal vs petal length | `charts/scatterplot.png` |
| Bar chart of average petal length | `charts/bar_chart.png` |
| Correlation heatmap | `charts/correlation_heatmap.png` |

## Main observations
- 119 of 150 flowers (79%) have sepal lengths between 4.75 and 6.75 cm.
- Setosa petals (1.0 to 1.9 cm) do not overlap with those of the other two species.
- Average petal length: setosa 1.46 cm, versicolor 4.26 cm, virginica 5.55 cm.
- Petal length and petal width have the strongest positive correlation (r = 0.96), partly because of differences between species.

## How to run
Requires Python 3.10 or newer.

```bash
pip install -r requirements.txt
jupyter notebook Data_Visualization.ipynb
```

Then choose **Kernel > Restart Kernel and Run All Cells**. The charts are saved again in `charts/`.
