# finalproject

**BST260 Final Project: Waterborne Outbreaks and Homicide Mortality**

This project uses two CDC datasets distributed with the `finalproject` R
package. The analyses ask how much a summary changes when the focus
shifts from a typical outcome to extreme events or to change over time.

## Waterborne outbreak size

Across 1,256 drinking-water outbreaks and 1,085 treated
recreational-water outbreaks, the median outbreak involved **14 versus 8
illnesses**. The largest 10% accounted for **94.4% versus 76.7%** of
illnesses. Removing the largest outbreak in each group narrowed the gap.
The median was higher for treated recreational water when both groups
were restricted to 2015–2019.

![Illnesses per reported outbreak on a log scale. Drinking-water
outbreaks had a higher median and a wider middle range than treated
recreational-water
outbreaks.](reference/figures/waterborne-outbreak-size.png)

Illnesses per reported outbreak on a log scale. Drinking-water outbreaks
had a higher median and a wider middle range than treated
recreational-water outbreaks.

[Read the waterborne outbreak
analysis](https://cindyxyyw0406.github.io/finalproject/articles/waterborne-outbreaks.html)
· [CDC National Outbreak Reporting System
data](https://data.cdc.gov/d/5xkq-dg7x)

## Homicide mortality across jurisdictions

The project compares age-adjusted homicide death rates in 2024 with
changes from 2019. **Five jurisdictions** appeared in both rankings:
D.C., Georgia, Mississippi, New Mexico, and Tennessee. The high-rate
list contained 10 jurisdictions and the increase list contained 15 after
ties were included. Annual trajectories show how a small net change can
conceal a substantial rise and subsequent decline.

![Age-adjusted homicide rates in 2024 versus changes since 2019. D.C.
had the highest rate and Mississippi had the largest
increase.](reference/figures/homicide-rates-and-change.png)

Age-adjusted homicide rates in 2024 versus changes since 2019. D.C. had
the highest rate and Mississippi had the largest increase.

The dashed lines mark the cutoff for each ranking. Jurisdictions at or
above both cutoffs appear in both lists.

[Read the homicide mortality
analysis](https://cindyxyyw0406.github.io/finalproject/articles/homicide-rates.html)
· [CDC/NCHS homicide mortality
data](https://www.cdc.gov/nchs/state-stats/deaths/homicide.html)

On the pkgdown site, the **Articles** menu includes the original
proposal and both analyses, with expandable R code, figures, data
sources, and interpretation. The analyses are descriptive and use the
packaged snapshots.

## AI use

The [AI use section of the
proposal](https://cindyxyyw0406.github.io/finalproject/articles/proposal.html#ai-use)
includes the proposal-stage disclosure and review questions for both
analyses.
