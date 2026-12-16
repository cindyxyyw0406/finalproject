# Which jurisdictions had high homicide rates or large increases?

## Abstract

A high homicide death rate in 2024 can reflect a high starting rate, a
recent rise, or both. I compared the ten U.S. jurisdictions with the
highest age-adjusted rates in 2024 with the ten largest increases from
2019 to 2024, including everyone tied at either cutoff. The 2024 list
contained 10 jurisdictions and the increase list contained 15. Five were
in both lists: the District of Columbia, Georgia, Mississippi, New
Mexico, and Tennessee. Annual rates reveal patterns missed by the
endpoint comparison. Louisiana remained high despite a modest net
increase, while Delaware rose through 2021 and then fell close to its
2019 rate.

## Data and methods

I used `cdcmurd` from the `finalproject` R package, a snapshot of
[CDC/NCHS homicide mortality
tables](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html). Each
observation is a jurisdiction-year for the 50 states or the District of
Columbia. The outcome is the age-adjusted homicide death rate per
100,000. Death counts describe the underlying number of deaths. The
national rate rose from 2019 to 2021 and fell through 2023, making
annual rates helpful for interpreting the endpoint comparison ([Curtin
2025](#ref-Curtin2025)).

I used the age adjustment already applied by CDC to compare
jurisdictions with different age distributions. The rankings use those
published rates directly, with no additional adjustment for jurisdiction
characteristics.

I checked for duplicate jurisdiction-years and missing rates over
2019–2024. The rate list uses all jurisdictions with a 2024 rate. The
change list uses complete 2019–2024 pairs. I subtracted the 2019 rate
from the 2024 rate and rounded the difference to one decimal place to
match the precision of the source rates. Both rankings include ties at
rank ten.

Show R code

``` r
data("cdcmurd", package = "finalproject")
library(ggplot2)

annual <- subset(cdcmurd, YEAR %in% 2019:2024)
annual$Location[annual$Location == "District of Columbia"] <- "DC"
stopifnot(!anyDuplicated(annual[c("Location", "YEAR")]))

rate_columns <- c("Location", "Death.Rate", "Deaths")
start <- annual[annual$YEAR == 2019, rate_columns]
end <- annual[annual$YEAR == 2024, rate_columns]
paired <- merge(end, start, by = "Location", all.x = TRUE,
                suffixes = c("_2024", "_2019"))
paired$change <- round(paired$Death.Rate_2024 - paired$Death.Rate_2019, 1)
paired$rate_rank <- rank(-paired$Death.Rate_2024, na.last = "keep",
                         ties.method = "min")
paired$change_rank <- rank(-paired$change, na.last = "keep",
                           ties.method = "min")

high <- which(paired$rate_rank <= 10)
rise <- which(paired$change_rank <= 10)
both <- intersect(high, rise)
ranked <- sort(union(high, rise))
paired$group <- "Neither list"
paired$group[high] <- "High 2024 rate only"
paired$group[rise] <- "Large increase only"
paired$group[both] <- "Both lists"
paired$group <- factor(
  paired$group,
  levels = c("Neither list", "High 2024 rate only", "Large increase only", "Both lists")
)

colors <- c(
  "Neither list" = "#A1AAB3",
  "High 2024 rate only" = "#005F73",
  "Large increase only" = "#A34E00",
  "Both lists" = "#722D64"
)
```

There were 0 duplicate jurisdiction-years and 7 missing annual rates.
All 51 jurisdictions had a 2024 rate. Vermont was missing a 2019 rate,
so the change analysis uses 50 jurisdictions. Missing rates were left as
missing, with no imputation.

## Results

Show R code

``` r
describe <- function(values) {
  values <- values[is.finite(values)]
  bounds <- quantile(values, c(0.25, 0.75))
  c(Jurisdictions = length(values), Median = median(values),
    Q1 = unname(bounds[1]), Q3 = unname(bounds[2]))
}

knitr::kable(
  rbind(
    "2024 rate" = describe(paired$Death.Rate_2024),
    "2019–2024 change" = describe(paired$change)
  ),
  digits = 2
)
```

|                  | Jurisdictions | Median |    Q1 |   Q3 |
|:-----------------|--------------:|-------:|------:|-----:|
| 2024 rate        |            51 |    5.6 |  3.40 | 7.75 |
| 2019–2024 change |            50 |    0.3 | -0.45 | 0.80 |

Table 1: Distribution of 2024 rates and 2019–2024 rate changes across
jurisdictions.

The median 2024 rate was 5.6 per 100,000, and the median change was +0.3
per 100,000. The cutoff was 9.0 for 2024 rates and +0.8 for changes. Six
jurisdictions tied at the change cutoff, expanding the increase list to
15. Five jurisdictions appeared in both lists: half of the 10 with the
highest 2024 rates also ranked among the largest increases, and
one-third of the 15 with the largest increases also ranked among the
highest 2024 rates. Mississippi had the largest increase (+4.3), and
D.C. had the highest 2024 rate (23.3). South Dakota had the
second-largest increase (+3.0) and a 2024 rate of 6.6, below the
high-rate cutoff.

Show R code

``` r
points <- subset(paired, is.finite(change) & is.finite(Death.Rate_2024))
labels <- merge(
  points,
  data.frame(
    Location = c("DC", "MS", "SD", "LA", "DE", "OR", "NM"),
    x_offset = c(-0.9, 0.7, 0.7, 0.75, 0.7, -0.6, 0.7),
    y_offset = c(0.2, 0.05, 0.12, -0.15, -0.36, 0.25, 0.16)
  ),
  by = "Location"
)

ggplot(points, aes(Death.Rate_2024, change, color = group)) +
  geom_hline(yintercept = 0, color = "#CDD3D8") +
  geom_hline(yintercept = min(paired$change[rise]), linetype = "dashed",
             color = "#777F86") +
  geom_vline(xintercept = min(paired$Death.Rate_2024[high]), linetype = "dashed",
             color = "#777F86") +
  geom_point(size = 2.7) +
  geom_segment(
    data = labels,
    aes(xend = Death.Rate_2024 + x_offset, yend = change + y_offset),
    color = "#838A92", linewidth = 0.25
  ) +
  geom_text(
    data = labels,
    aes(x = Death.Rate_2024 + x_offset, y = change + y_offset, label = Location),
    fontface = "bold", size = 3.4, show.legend = FALSE
  ) +
  scale_color_manual(values = colors) +
  labs(x = "2024 rate (deaths per 100,000)",
       y = "2019–2024 change (deaths per 100,000)", color = NULL) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "bottom", panel.grid.minor = element_blank()) +
  guides(color = guide_legend(nrow = 2))
```

![D.C. has the highest 2024 rate, Mississippi has the largest increase,
and South Dakota has a large increase despite a 2024 rate below the
high-rate
cutoff.](homicide-rates_files/figure-html/fig-rates-and-change-1.png)

Figure 1: 2024 rate versus net change from 2019, with top-list cutoffs
and selected labels. Vermont has no 2019 rate and is omitted from the
scatterplot.

Show R code

``` r
highlighted <- paired[ranked, ]
highlighted <- highlighted[order(highlighted$group, -highlighted$Death.Rate_2024), ]
knitr::kable(
  highlighted[c("Location", "group", "Deaths_2019", "Death.Rate_2019",
                "Deaths_2024", "Death.Rate_2024", "change")],
  digits = 1,
  col.names = c("Jurisdiction", "List", "2019 deaths", "2019 rate",
                "2024 deaths", "2024 rate", "Change")
)
```

|  | Jurisdiction | List | 2019 deaths | 2019 rate | 2024 deaths | 2024 rate | Change |
|:---|:---|:---|---:|---:|---:|---:|---:|
| 19 | LA | High 2024 rate only | 650 | 14.7 | 659 | 15.2 | 0.5 |
| 2 | AL | High 2024 rate only | 587 | 12.8 | 645 | 13.3 | 0.5 |
| 41 | SC | High 2024 rate only | 527 | 11.0 | 505 | 9.9 | -1.1 |
| 25 | MO | High 2024 rate only | 628 | 10.8 | 555 | 9.4 | -1.4 |
| 21 | MD | High 2024 rate only | 578 | 10.0 | 529 | 9.0 | -1.0 |
| 28 | NC | Large increase only | 707 | 7.0 | 834 | 7.8 | 0.8 |
| 18 | KY | Large increase only | 250 | 5.9 | 314 | 7.0 | 1.1 |
| 34 | NV | Large increase only | 166 | 5.5 | 221 | 7.0 | 1.5 |
| 9 | DE | Large increase only | 53 | 6.1 | 67 | 6.9 | 0.8 |
| 42 | SD | Large increase only | 29 | 3.6 | 55 | 6.6 | 3.0 |
| 6 | CO | Large increase only | 250 | 4.3 | 305 | 5.1 | 0.8 |
| 27 | MT | Large increase only | 39 | 3.7 | 48 | 4.5 | 0.8 |
| 48 | WA | Large increase only | 241 | 3.2 | 344 | 4.4 | 1.2 |
| 38 | OR | Large increase only | 126 | 3.0 | 171 | 4.0 | 1.0 |
| 22 | ME | Large increase only | 23 | 1.8 | 34 | 2.6 | 0.8 |
| 8 | DC | Both lists | 162 | 21.3 | 172 | 23.3 | 2.0 |
| 26 | MS | Both lists | 434 | 15.4 | 548 | 19.7 | 4.3 |
| 33 | NM | Both lists | 230 | 11.8 | 268 | 13.2 | 1.4 |
| 43 | TN | Both lists | 596 | 9.2 | 697 | 10.0 | 0.8 |
| 11 | GA | Both lists | 849 | 8.1 | 1001 | 9.2 | 1.1 |

Table 2: Jurisdictions in either list, with endpoint death counts and
age-adjusted rates.

### What happened between the endpoints?

I chose Louisiana from the high-rate list and Delaware, Oregon, and
South Dakota from the increase list to illustrate different
trajectories. Louisiana started at 14.7 in 2019, reached 21.3 in 2021,
and ended at 15.2. Delaware went from 6.1 to 11.3 and then fell to 6.9,
so its net change of +0.8 hides a larger temporary rise. Oregon rose
from 3.0 in 2019 to 5.1 in 2022 and finished at 4.0. South Dakota ended
well above its starting rate, with several reversals along the way.

Show R code

``` r
selected <- subset(annual, Location %in% c("LA", "DE", "OR", "SD"))
trajectory_names <- c(
  LA = "Louisiana · high 2024 rate",
  DE = "Delaware · large increase",
  OR = "Oregon · large increase",
  SD = "South Dakota · large increase"
)
selected$panel <- factor(
  unname(trajectory_names[selected$Location]),
  levels = unname(trajectory_names)
)

ggplot(selected, aes(YEAR, Death.Rate)) +
  geom_line(color = "#005F73", linewidth = 0.75) +
  geom_point(color = "#005F73", size = 2) +
  facet_wrap(vars(panel), ncol = 2) +
  scale_x_continuous(breaks = c(2019, 2021, 2024)) +
  scale_y_continuous(breaks = seq(0, 20, 5), limits = c(0, 22)) +
  labs(x = NULL, y = "Deaths per 100,000") +
  theme_minimal(base_size = 12) +
  theme(panel.grid.minor = element_blank())
```

![Louisiana stays above the other three jurisdictions throughout.
Delaware and Oregon peak before 2024. South Dakota fluctuates and ends
above its 2019
rate.](homicide-rates_files/figure-html/fig-annual-trajectories-1.png)

Figure 2: Annual trajectories for selected jurisdictions appearing on
just one list. Panels share a vertical scale.

The lists are descriptive rankings at the precision of the published
rates. South Dakota recorded 29 deaths in 2019 and 55 in 2024, and Maine
recorded 23 and 34. In jurisdictions with small counts, ranks and
differences can be unstable. The two endpoint years also cannot show
whether a change continued throughout the period. These analyses do not
establish why any jurisdiction’s rate changed.

## References

Curtin, Sally C. 2025. “Trends in Death Rates for Leading Methods of
Injury: United States, 2003–2023.” NCHS Data Brief 526. National Center
for Health Statistics. <https://doi.org/10.15620/cdc/174582>.
