# Chart Takeaways

## 1. Histogram: sepal length

![Histogram: sepal length](charts/histogram.png)

The histogram shows how sepal length is spread across all 150 flowers. 119 of them (79%) are between 4.75 and 6.75 cm. Very short or very long sepals are less common; the full range is 4.3 to 7.9 cm.

## 2. Box plot: petal length by species

![Box plot: petal length by species](charts/boxplot.png)

The box plot compares petal length across species. Median petal length is 1.50 cm for setosa, 4.35 cm for versicolor and 5.55 cm for virginica. The longest setosa petal (1.9 cm) is shorter than the shortest petal of the other species (3.0 cm). Setosa has four outlying flowers (two share the value 1.9 cm, so only three points are visible) and versicolor has one; virginica has none.

## 3. Scatter plot: sepal length vs petal length

![Scatter plot: sepal length vs petal length](charts/scatterplot.png)

Each point is one flower. Setosa forms its own cluster with petals under 2 cm. Versicolor and virginica overlap somewhat. In those two species, longer sepals clearly tend to go with longer petals (r = 0.75 and 0.86), but the link is weak in setosa (r = 0.27). Points at identical positions sit on top of each other.

## 4. Bar chart: average petal length

![Bar chart: average petal length](charts/bar_chart.png)

The bar chart compares average petal length. Virginica averages 5.55 cm, versicolor 4.26 cm and setosa 1.46 cm, so the virginica average is about 3.8 times the setosa average.

## 5. Correlation heatmap

![Correlation heatmap](charts/correlation_heatmap.png)

The heatmap shows the correlation between each pair of measurements. The strongest positive correlation is between **petal length and petal width (r = 0.96)**: flowers with longer petals also tend to have wider petals.

Part of this comes from differences *between* species (setosa petals are small in both directions). Inside each species the link is still positive but weaker (setosa 0.33, versicolor 0.79, virginica 0.32). Correlation does not show that one measurement causes the other.
