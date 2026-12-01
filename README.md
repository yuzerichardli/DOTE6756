# DOTE6756 Course Datasets

Datasets for CUHK's Machine Learning for Business (I) labs.

## Load the data in Google Colab

Run this cell once per runtime to download the CSV files into the notebook's `data` folder.

```python
!git clone https://github.com/yuzerichardli/DOTE6756.git data
```

For example, the visualization lab can load the laptop sales data with `pd.read_csv("data/LaptopSalesJanuary2008.csv")`.

## Sources

- The original datasets come from Gerry Tsoukalas's [AnalyticsArmory data repository](https://github.com/AnalyticsArmory/data). The original copyright and license are included in [LICENSE](LICENSE).
- `BostonHousing.csv` is the file used in the Week 4 linear regression lab. The [Boston Housing dataset](https://search.r-project.org/CRAN/refmans/mlbench/html/BostonHousing.html) comes from the work of Harrison and Rubinfeld.
