# How large are reported waterborne outbreaks?

## Abstract

A typical outbreak and the outbreaks responsible for most illnesses can
tell different stories. I compared 1,256 drinking-water outbreaks with
1,085 treated recreational-water outbreaks in a packaged snapshot of CDC
surveillance records. The median was 14 illnesses for drinking water and
8 for treated recreational water. The largest 10% accounted for 94.4%
and 76.7% of illnesses, respectively. After excluding each group’s
largest outbreak, the shares were 82.2% and 73.7%. In a common 2015–2019
window, the median comparison reversed, suggesting that the full-period
comparison depends on which years are included.

## Data and methods

I used `waterborne` from the `finalproject` R package, a snapshot of the
[CDC National Outbreak Reporting
System](https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json).
Published CDC reports describe drinking-water and treated
recreational-water outbreaks in separate surveillance summaries ([Kunz
et al. 2024](#ref-Kunz2024); [Hlavsa et al. 2021](#ref-Hlavsa2021)). I
compare both exposure groups using the same definitions of outbreak size
and illness concentration.

The full-period comparison uses unadjusted outbreak counts within each
exposure group. Restricting both groups to 2015–2019 checks how
sensitive the comparison is to the choice of years. Differences in
reporting practices across settings may still affect the comparison.

Each row is one outbreak record. I kept rows with water as the primary
transmission mode and required an exact match to one of the two exposure
labels. I treated semicolon-separated labels as mixed exposures and
excluded them. I converted illness counts to numbers and required a
finite, nonnegative integer. I checked source IDs for duplicates. I
retained any valid zero for the numerical summaries and used only
positive counts in the log-scale plot.

Show R code

``` r
data("waterborne", package = "finalproject")
library(ggplot2)

outbreak_field <- function(name) {
  vapply(waterborne, function(record) {
    value <- record[[name]]
    if (length(value) == 0L) NA_character_ else as.character(value)
  }, character(1))
}

outbreaks <- data.frame(
  id = outbreak_field(":id"),
  mode = trimws(outbreak_field("primary_mode")),
  exposure = trimws(outbreak_field("water_exposure")),
  year = as.integer(outbreak_field("year")),
  illnesses = suppressWarnings(as.numeric(outbreak_field("illnesses")))
)
stopifnot(!anyNA(outbreaks$id), !anyDuplicated(outbreaks$id))

water <- outbreaks[outbreaks$mode %in% "Water", ]
mixed <- grepl(";", water$exposure, fixed = TRUE)
exposure_labels <- c(
  "Drinking water" = "Drinking water",
  "Recreational water -- treated" = "Treated recreational water"
)
eligible <- water$exposure %in% names(exposure_labels)
valid_count <- with(water, is.finite(illnesses) & illnesses >= 0 &
                      illnesses == floor(illnesses))
analysis <- water[eligible & valid_count, ]
analysis$group <- factor(
  unname(exposure_labels[analysis$exposure]),
  levels = unname(exposure_labels)
)
```

Of 66,713 source records, 3,106 listed water as the primary mode. I
excluded 32 mixed-exposure entries and 733 entries with other exposure
labels or no qualifying label. Among the two eligible exposure groups, 0
counts were missing or invalid and 0 were zero. Included records span
1971–2023 for drinking water and 1978–2023 for treated recreational
water.

I sorted the counts in each group and added the illnesses in the largest
10% of outbreaks, rounding the number of outbreaks up. I divided that
sum by all illnesses in the group. I then repeated the calculation after
removing the single largest record in each group and checked both groups
in a shared 2015–2019 period.

## Results

Show R code

``` r
top_share <- function(counts) {
  top_n <- ceiling(length(counts) / 10)
  sum(head(sort(counts, decreasing = TRUE), top_n)) / sum(counts)
}

outbreak_summary <- function(records) {
  counts_by_group <- split(records$illnesses, records$group)
  rows <- lapply(names(counts_by_group), function(group) {
    counts <- counts_by_group[[group]]
    quartiles <- quantile(counts, c(0.25, 0.75))
    data.frame(
      Exposure = group,
      Outbreaks = length(counts),
      Illnesses = sum(counts),
      Median = median(counts),
      Q1 = unname(quartiles[1]),
      Q3 = unname(quartiles[2]),
      P90 = unname(quantile(counts, 0.9)),
      Top_n = ceiling(length(counts) / 10),
      Top_share = top_share(counts),
      Without_largest = top_share(counts[-which.max(counts)])
    )
  })
  do.call(rbind, rows)
}

percent <- function(value) sprintf("%.1f%%", 100 * value)
full <- outbreak_summary(analysis)

knitr::kable(
  transform(
    full[c("Exposure", "Outbreaks", "Illnesses", "Median", "Q1", "Q3",
           "P90", "Top_n", "Top_share")],
    Outbreaks = format(Outbreaks, big.mark = ","),
    Illnesses = format(Illnesses, big.mark = ","),
    Top_share = percent(Top_share)
  ),
  col.names = c("Exposure", "Outbreaks", "Illnesses", "Median", "Q1", "Q3",
                "90th percentile", "Top outbreaks", "Illness share")
)
```

| Exposure | Outbreaks | Illnesses | Median | Q1 | Q3 | 90th percentile | Top outbreaks | Illness share |
|:---|:---|:---|---:|---:|---:|---:|---:|:---|
| Drinking water | 1,256 | 586,820 | 14 | 3 | 60 | 200.0 | 126 | 94.4% |
| Treated recreational water | 1,085 | 48,286 | 8 | 3 | 22 | 52.6 | 109 | 76.7% |

Table 1: Outbreak size and concentration of reported illnesses in the
full snapshot.

The middle half of drinking-water outbreaks ranged from 3 to 60
illnesses, compared with 3 to 22 for treated recreational water. The
right tails differed more sharply. The 90th percentile was 200 illnesses
for drinking water and 52.6 for treated recreational water.

Show R code

``` r
ggplot(subset(analysis, illnesses > 0), aes(x = illnesses, y = group)) +
  geom_boxplot(fill = "#B9DCD9", color = "#174C50", outlier.alpha = 0.55,
               width = 0.48) +
  scale_x_log10(
    breaks = 10^(0:6),
    labels = function(x) format(x, big.mark = ",", scientific = FALSE)
  ) +
  labs(x = "Illnesses per outbreak (log scale)", y = NULL) +
  theme_minimal(base_size = 12) +
  theme(panel.grid.major.y = element_blank(), panel.grid.minor = element_blank())
```

![The drinking-water boxplot has a higher median and a wider middle
range. One drinking-water record lies above 100,000
illnesses.](waterborne-outbreaks_files/figure-html/fig-outbreak-size-1.png)

Figure 1: Illness counts for positive-count outbreaks. Boxes show the
middle half on a logarithmic scale, and dots beyond the whiskers show
large outbreaks.

### How sensitive is the concentration result?

The largest drinking-water record had an estimated 403,000 illnesses,
about 69% of all illnesses in that group. This matches the count in
[CDC’s report of the 1993 Milwaukee
outbreak](https://www.cdc.gov/MMWr/preview/mmwrhtml/00040818.htm).
Removing the single largest outbreak from each group and recomputing the
top 10% narrowed the difference from 17.7 to 8.5 percentage points. The
drinking-water share remained higher.

Show R code

``` r
recent <- outbreak_summary(subset(analysis, year %in% 2015:2019))
knitr::kable(
  data.frame(
    Exposure = full$Exposure,
    Full_period = percent(full$Top_share),
    Without_largest = percent(full$Without_largest),
    Overlap_period_n = recent$Outbreaks,
    Overlap_period_median = recent$Median,
    Overlap_period_share = percent(recent$Top_share)
  ),
  col.names = c("Exposure", "Full period", "Without largest", "2015–19 outbreaks",
                "2015–19 median", "2015–19 share")
)
```

| Exposure | Full period | Without largest | 2015–19 outbreaks | 2015–19 median | 2015–19 share |
|:---|:---|:---|---:|---:|:---|
| Drinking water | 94.4% | 82.2% | 214 | 3 | 71.6% |
| Treated recreational water | 76.7% | 73.7% | 233 | 5 | 63.9% |

Table 2: Sensitivity of the top-10% share to large outbreaks and the
time window.

Within 2015–2019, treated recreational water had the larger median (5
versus 3). Drinking water still had the higher top-10% illness share
(71.6% versus 63.9%). Which group had the larger typical outbreak
depended on the years included, while the largest outbreaks accounted
for a greater share of drinking-water illnesses in both time windows.

The results describe outcomes among reported outbreaks. Surveillance and
reporting practices can differ over time and across settings, and the
snapshot does not give the number of people exposed. The comparison
therefore cannot estimate an individual’s risk from either exposure.

## References

Hlavsa, Michele C., Samaria K. Aluko, Allison D. Miller, John Person,
Megan E. Gerdes, Sooji Lee, Joseph P. Laco, Elizabeth J. Hannapel, and
Vincent R. Hill. 2021. “Outbreaks Associated with Treated Recreational
Water—United States, 2015–2019.” *MMWR Morbidity and Mortality Weekly
Report* 70 (20): 733–38. <https://doi.org/10.15585/mmwr.mm7020a1>.

Kunz, Jasen M., Hannah Lawinger, Shanna Miko, Megan Gerdes, Muhammad
Thuneibat, Elizabeth Hannapel, and Virginia A. Roberts. 2024.
“Surveillance of Waterborne Disease Outbreaks Associated with Drinking
Water—United States, 2015–2020.” *MMWR Surveillance Summaries* 73
(SS-1): 1–23. <https://doi.org/10.15585/mmwr.ss7301a1>.
