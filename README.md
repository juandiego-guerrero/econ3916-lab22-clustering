# econ3916-lab22-clustering
Lab 22 Submission

# Clustering Economies with K-Means

## Objective
I grouped countries by ten development indicators with K-Means, then compared those groups with the World Bank's income groups.

## Methodology
- Loaded a saved copy of 10 World Bank development indicators (income, health, education, inequality, environment, connectivity, trade, labor markets and urbanization), downloaded on 4 October 2026.
- Dropped the 47 World Bank aggregates and the economies missing more than four of the ten indicators, leaving 209 countries.
- Filled each remaining blank with its column's median, and kept a record of every filled value. 18.2% of the Gini values were filled this way.
- Standardized the indicators with `StandardScaler` so that GDP per capita, which has by far the largest scale, would not decide the distances on its own.
- Fitted K-Means with K=4 (k-means++, one start, seed 42) and described each cluster by its averages.
- Compared K from 2 to 10 using the elbow method (WCSS) and the silhouette score.
- Projected the clusters onto two principal components to plot them.
- Cross-tabulated the clusters against the World Bank's four income groups.
- Wrote my own prompt asking an AI for a function that chooses K by silhouette, and checked its output against my own numbers.

## Key Findings
- **Clusters:** K=4 gave clusters of 53, 11, 51 and 94 countries. The 11-country cluster stands out for high unemployment and inequality, but with so few members, one or two extreme countries could be driving that profile.
- **Choosing K:** The silhouette was highest at K=2 (0.2729), against 0.2065 at K=4. K=2 holds up across starting points. K=4's lead over K=3 came from this one seed: with `n_init=10`, the best K became 5. Even the best score is far below 1, so the groups are only weakly separated, and development looks more like a continuum than a set of distinct groups.
- **PCA:** The two principal components keep 54.8% of the variance, so countries that look close on the plot can be far apart in ten dimensions.
- **Income groups:** The clusters partly match the World Bank groups. 50 of the 51 countries in one cluster are High income, and the poorest cluster is mostly Low and Lower-Middle income (24 and 23 of 53). The 94-country cluster mixes 50 Upper-Middle and 27 High-income economies. Several of those High-income economies are small territories whose missing values, including GDP per capita, were filled with the median, which pulls them toward the middle cluster.
- **AI-assisted function:** I went 2 rounds. In round 1, my prompt asked for `n_init=10`: K=2 matched, but every silhouette from K=3 on differed, and the function chose 5 instead of 4. In round 2, I asked for `n_init='auto'` (one start, as in my own K-Means), and every number matched my results exactly.
