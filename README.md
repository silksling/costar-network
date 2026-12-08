# Who Holds the Movie World Together?

An actor co-star network built from 45,000 films, for the DSLA26 individual
project (network analysis, chapters 18–20).

- `costar_network.qmd` is the report, and `costar_network.html` is the rendered version
- `costar_slides.qmd` is the class presentation, and `costar_slides.html` is the rendered version
- `data/` has the two data files, compressed

## Data

*The Movies Dataset* by Rounak Banik on
[Kaggle](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset)
(`movies_metadata.csv` and `credits.csv`). `credits.csv` is over GitHub's
100 MB limit, so both files are stored here as `.csv.gz`.

## How to render

1. Install the packages:
   `install.packages(c("tidyverse", "igraph", "ggraph", "ggforce", "knitr"))`
2. Open `costar_network.qmd` in RStudio and click **Render**.

The report reads the data straight from this repository, so you don't need
to download anything by hand. A full render takes about 4 minutes.
