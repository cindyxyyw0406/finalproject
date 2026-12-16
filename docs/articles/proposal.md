# BST260 Final Project Proposal

Dear BST260 Teaching Team, Fall 2026,

I plan to write two vignettes using CDC datasets introduced in BST260
and distributed with my `finalproject` package. The first compares
typical outbreak size with the burden of the largest outbreaks. The
second examines whether the jurisdictions with the highest current
homicide death rates also experienced the largest recent increases.

## Vignette 1 — Outbreak size in drinking water and treated recreational water

**Research question.** Among reported waterborne outbreaks, which
exposure group has larger typical outbreaks, and in which group do the
largest outbreaks account for a greater share of reported illnesses?

In CDC surveillance for 2015–2020, one drinking-water outbreak accounted
for about one-third of reported illnesses in that category ([Kunz et al.
2024](#ref-Kunz2024)). CDC also documented thousands of illnesses from
outbreaks associated with treated recreational water during 2015–2019
([Hlavsa et al. 2021](#ref-Hlavsa2021)). These reports motivate
comparing both the typical outbreak size and the share of illnesses
concentrated in the largest outbreaks in each exposure group.

I will use `waterborne`, the package snapshot of records from the [CDC
National Outbreak Reporting
System](https://data.cdc.gov/api/v3/views/5xkq-dg7x/query.json). I will
convert the list to an outbreak-level table, keep records with water as
the primary transmission mode, and compare outbreaks labeled exclusively
as drinking water or treated recreational water. I will convert reported
illness counts to numbers and document exclusions for mixed exposure
categories and missing or invalid counts.

For each exposure group, I will report the number of outbreaks, the
median and interquartile range of illnesses per outbreak, and the 90th
percentile. I will also rank outbreaks by illness count and divide the
combined illnesses in the largest 10% of outbreaks, rounded up to a
whole outbreak, by the total reported illnesses in that group. A boxplot
with a log scale for positive counts will show how the distributions
differ, and I will report any zeros separately. These summaries capture
different features of the data. A group can have a smaller median
outbreak and still have more of its reported illnesses concentrated in a
few large outbreaks.

Differences in detection and reporting may affect which outbreaks appear
in the data. The comparison describes reported outbreaks, and the
dataset lacks the exposed population counts needed to estimate
individual illness risk.

## Vignette 2 — High homicide death rates and large increases across jurisdictions

**Research question.** How much do the ten jurisdictions with the
highest age-adjusted homicide death rates in 2024 overlap with the ten
that experienced the largest increases from 2019 to 2024?

National age-adjusted homicide death rates rose from 2019 to 2021 and
then fell through 2023 ([Curtin 2025](#ref-Curtin2025)). This rise and
subsequent decline motivate examining annual trajectories in selected
jurisdictions alongside the comparison of current rates and changes
between 2019 and 2024.

I will use `cdcmurd`, the package snapshot of the [CDC/NCHS homicide
mortality
tables](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html),
which includes the 50 states and Washington, D.C. I will check for
duplicate jurisdiction-year records and missing rates, pair each
jurisdiction’s 2019 and 2024 observations, and calculate the change in
deaths per 100,000 as the 2024 rate minus the 2019 rate.

I will summarize the distributions of the 2024 rates and the paired
changes with medians and interquartile ranges. I will compare the two
top-ten lists, include ties at either cutoff, and report the overlap. A
labeled scatterplot of 2024 rate against change since 2019 will show
jurisdictions that stand out on one or both measures. For selected
jurisdictions that appear in only one group, I will plot annual rates
from 2019 through 2024 to show whether the endpoint comparison reflects
a sustained rise, a temporary spike, or a high rate that was already
present in 2019.

I will report death counts alongside rates for highlighted jurisdictions
because rates based on few deaths can fluctuate substantially. The
analysis will describe changes over time without attributing them to a
particular policy or event.

Both vignettes will document the data sources and cleaning decisions and
present their findings and limitations on my pkgdown site.

## References

Curtin, Sally C. 2025. “Trends in Death Rates for Leading Methods of
Injury: United States, 2003–2023.” NCHS Data Brief 526. National Center
for Health Statistics. <https://doi.org/10.15620/cdc/174582>.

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

## AI use

I used ChatGPT to assess whether my proposed analyses were feasible.

**Vignette 1 — Waterborne outbreaks**

- What would it mean if one exposure group had a lower median number of
  illnesses per reported outbreak but a higher share of illnesses
  attributable to its largest 10% of outbreaks?
- If one exposure group has far fewer reported outbreaks, how sensitive
  is the top-10% illness share to rounding up and to a single unusually
  large outbreak? What simple sensitivity check could I report?
- How should I summarize the records excluded for mixed exposure
  categories or for missing or invalid illness counts? What can the
  pattern of exclusions tell me about how to interpret the comparison?

**Vignette 2 — Homicide death rates across jurisdictions**

- If I include all ties at the cutoff for either top-ten list, how
  should I report the size of each group and the number of jurisdictions
  in both?
- Could comparing only 2019 and 2024 make a temporary spike look like a
  sustained increase? How could I use annual rates to show the
  difference for selected jurisdictions?
- How should I present death counts alongside age-adjusted rates when a
  jurisdiction ranks high but has few deaths? What caveat should I give
  when interpreting its rank or rate change?

### Final project

1.  In my CDC outbreak data, the median was 14 illnesses for drinking
    water and 8 for treated recreational water. The largest 10% of
    outbreaks accounted for 94.4% and 76.7% of illnesses, respectively.
    What question does each measure answer, and what would I miss if I
    reported only the median?

2.  The largest drinking-water outbreak had an estimated 403,000
    illnesses. After removing the largest outbreak from each group, the
    top-10% shares fell to 82.2% for drinking water and 73.7% for
    treated recreational water. Which conclusion still holds, and which
    part is sensitive to a single event?

3.  Over the full study period, the median outbreak was larger for
    drinking water. During 2015–2019, the medians were 3 illnesses for
    drinking water and 5 for treated recreational water. What table or
    plot by year could help me investigate this reversal? What can I
    conclude from the existing results alone?

4.  I ranked jurisdictions by their 2024 homicide rate and by their rate
    increase since 2019. With ties included, the lists contain 10 and 15
    jurisdictions, and five appear on both. If I report the overlap as a
    percentage, how does the interpretation change depending on which
    list I use as the denominator?

5.  Louisiana’s age-adjusted homicide rate was 14.7 per 100,000 in 2019,
    21.3 in 2021, and 15.2 in 2024. How would I explain to a reader what
    the net change of +0.5 captures and what the annual trajectory adds?

6.  Vermont has a 2024 homicide rate but no 2019 rate in my dataset.
    Should it appear in the 2024 ranking, the change ranking, and the
    scatterplot of 2024 rate against change? Could you walk me through
    each decision?

7.  If I run `analysis$illnesses` in a fresh R session and get
    `Error: object 'analysis' not found`, I expect a numeric vector with
    one count per eligible outbreak. How can I check whether the
    cleaning chunk ran successfully and created `analysis`?

8.  If `top_share(counts)` works in my RStudio Console but rendering
    `waterborne-outbreaks.qmd` stops with
    `could not find function "top_share"`, how can I check whether the
    function is defined before its first use in the document?

9.  If `data("waterborne", package = "finalproject")` says the dataset
    cannot be found, how can I check where R installed `finalproject`
    and list the datasets that the installed package actually contains?

10. If I edit `vignettes/homicide-rates.qmd` but
    `docs/articles/homicide-rates.html` still shows the old Methods
    paragraph, how can I check my working directory and confirm that
    pkgdown rebuilt the correct article?

11. If the homicide-rate vignette stops with
    `could not find function "ggplot"`, how can I check whether
    `ggplot2` is installed and whether the vignette loads it before the
    first plot?

12. If the ranking table created by
    [`knitr::kable()`](https://rdrr.io/pkg/knitr/man/kable.html) shows
    an extra first column of row numbers, how can I hide those row
    numbers while keeping the jurisdiction names in the `Location`
    column?

13. If `subset(water, exposure == "Treated recreational water")` gives
    me zero rows, how can I inspect the original exposure labels? Where
    in my code does the source label `Recreational water -- treated`
    become the display label `Treated recreational water`?

14. The `waterborne` dataset is a list, and some records do not contain
    a `water_exposure` field. How can I extract one value per record and
    keep a missing value in the correct position when that field is
    absent?

15. If converting the `illnesses` field with
    [`as.numeric()`](https://rdrr.io/r/base/numeric.html) produces
    `NAs introduced by coercion`, how can I display the original values
    and outbreak IDs responsible for the warning before excluding any
    rows?

16. One source label is `Drinking water;Recreational water -- treated`.
    If I use separate [`grepl()`](https://rdrr.io/r/base/grep.html)
    searches for drinking water and treated recreational water, could
    that outbreak enter both groups? How can I check that each outbreak
    ID appears at most once in my final comparison?

17. There are 1,256 drinking-water outbreaks in my analysis. Why does my
    code use `ceiling(1256 / 10)` to select 126 outbreaks? Could you
    illustrate the same rounding rule with 11 outbreaks so I can check
    it by hand?

18. My `top_share()` function returns approximately `0.9439` for
    drinking water. How can I display `94.4%` in the results table while
    keeping the original numeric value available for later calculations?

19. Every outbreak has a whole-number illness count, but
    [`quantile()`](https://rdrr.io/r/stats/quantile.html) gives me a
    90th percentile of 52.6 for treated recreational water. Could you
    use a small set of integer counts to show how R can return a
    decimal?

20. When I remove the largest outbreak from each exposure group, should
    I recalculate both the number of outbreaks in the top 10% and the
    total illnesses in the denominator? Could you walk through the
    calculation using the counts
    `c(2, 2, 3, 3, 4, 4, 5, 6, 8, 10, 100)`?

21. My boxplot uses
    [`scale_x_log10()`](https://ggplot2.tidyverse.org/reference/scale_continuous.html)
    for illnesses per outbreak. What do the axis labels 10, 100, and
    1,000 represent? How should I explain equal distances on that axis
    to someone who has never read a log-scale plot?

22. Before I merge the 2019 and 2024 homicide tables, how can I check
    whether the combination of `Location` and `YEAR` is unique? If a
    jurisdiction-year appears twice, how could that affect the number of
    rows after [`merge()`](https://rdrr.io/r/base/merge.html)?

23. My source data call Washington, D.C. `District of Columbia`, while
    my plot labels use `DC`. At what point should I standardize that
    name so that joining the endpoint data and adding plot labels both
    work?

24. I have 51 jurisdictions with a 2024 homicide rate but only 50 with
    both endpoint rates. If I apply
    [`na.omit()`](https://rdrr.io/r/stats/na.fail.html) to the entire
    merged table before making either ranking, which valid 2024
    observation would I lose? How can I filter separately for each
    question?

25. Louisiana’s age-adjusted rate rose from 14.7 to 15.2 deaths per
    100,000. How should I label the difference of 0.5 in my table? What
    calculation would I need if I wanted to report a percentage change
    instead?

26. If two homicide-rate changes both print as `0.8` but receive
    different ranks in R, how can I inspect their stored values? Why
    does it make sense here to round the difference to one decimal place
    before ranking?

27. My top-ten increase table contains 15 jurisdictions. How can I use
    [`table()`](https://rdrr.io/r/base/table.html) and
    `rank(-change, ties.method = "min")` to verify that nine
    jurisdictions are above the cutoff and six tie at +0.8? How would I
    distinguish that result from accidentally duplicated records?

28. I want to confirm that D.C., Georgia, Mississippi, New Mexico, and
    Tennessee appear in both rankings. Since `high` and `rise` in my
    code are row indices, how can I use `paired$Location`,
    [`intersect()`](https://rdrr.io/r/base/sets.html), and
    [`setdiff()`](https://rdrr.io/r/base/sets.html) to return the actual
    jurisdiction names?

29. If the R code in `homicide-rates.qmd` folds correctly but the
    scatterplot is missing from the rendered page, how can I check
    `code-fold`, `echo`, `include`, and `fig-show`? Which settings let
    readers see the figure immediately and expand its code if they want?

30. If the rendered homicide article shows the literal text
    `@Curtin2025`, how can I check that `bibliography: refs.bib` points
    to the right file, that `Curtin2025` matches the BibTeX key, and
    that the citation is written correctly in the paragraph?
