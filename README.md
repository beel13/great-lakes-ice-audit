# Which ice chart did the Great Lakes archive use?

**Technical report · 13 December 2026 · Preliminary, AI-generated analysis**  
Project initiator and publisher: [beel13](https://github.com/beel13). No human peer review or agency endorsement.

On March 28, 2008, the daily Great Lakes ice grid matches a calculation that starts the clock on March 27 but uses ice concentrations from March 25. The same pattern appears on **39 interpolated days across 13 gaps** in winters 2008–2010. The distinction matters for daily estimates. The regional winter maxima tested in the audit stayed the same.

[Affected dates and chart pairs](affected-days.csv) · [Source file fingerprints](sources.csv) · [Question filed with NOAA-GLERL](https://github.com/NOAA-GLERL/icegridresampling/issues/1)

## Read the illustrated report

**[Start with the illustrated guide (PDF)](reports/discovery_explained.pdf)** for a six-page explanation of how a Lake Superior cell could read 70% between two charts showing 5%.

| Document | Contents |
|---|---|
| [Research draft](reports/manuscript.pdf) | Full analysis, mathematical assumptions and references |
| [Supporting information](reports/supplementary_information.pdf) | Additional methods, tables and sensitivity checks |
| [Responses to automated reviews](reports/response_to_reviewers.pdf) | Objections raised by AI agents and the original responses |

Each PDF has a new cover followed by the original working pages. Journal headings and authorship placeholders reflect a proposed submission format. No journal submission or human peer review has taken place. The later Claude Code counterexamples are summarized below.

## One day you can check

The [Great Lakes Ice Cover Database](https://www.glerl.noaa.gov/data/ice/) includes daily estimates between charts. The [published method](https://doi.org/10.1038/s41597-020-00603-1) interpolates concentrations and assigns the result to an ice class. March 28 is one fifth of the way from March 27 to April 1. Keep that fraction fixed and change just the starting grid.

| Calculation before assigning ice classes | Area-weighted mean after classification |
|---|---:|
| 0.8 × March 25 + 0.2 × April 1, matching the archive | 25.38% |
| 0.8 × March 27 + 0.2 × April 1 | 20.01% |

The comparison covers 148,448 grid locations in the five Great Lakes and Lake St. Clair. On this day 45,557 locations change class. The net difference of 5.37 percentage points corresponds to about 12,825 km² of concentration-weighted ice area. Neither calculation tells us how much ice was actually present that day.

For a single Lake Superior cell, the March 25 value was 80%, while March 27 and April 1 both gave 5%. Using the earlier value gives 65% before classification. The upper class wins the tie, yielding 70%. Using the immediate chart gives 5%.

![March 28 archive and alternative ice maps, a difference map, and the Lake Superior example](figures/Figure_2.png)

*Figure 2. Blue in the difference map marks lower concentrations when using the March 27 chart. Orange marks higher concentrations.* [Open vector PDF](figures/Figure_2.pdf)

## A possible mechanism and a counterexample

In [Time_Interp.R, lines 62–87](https://github.com/NOAA-GLERL/icegridresampling/blob/af0d4b992570296fc6715171d4d1e41036f30e79/Time_Interp.R#L62-L87), the date advances before a one-day interval triggers `next`. That skips the assignment to `temp_data`. After consecutive charts, the next gap can therefore start with an older grid on a newer date.

To test the control flow, provide distinct charts on days 1, 2 and 5. Inspect the first grid in the stack for the day 2–5 gap. Does it contain day 1 or day 2? Repeat with three consecutive chart days before a gap.

**The public script does not explain the entire archive.** A separate automated review identified four gaps, one in winter 1990 and three in 1992, where the same logic applied to the current chart inventory predicts an older starting grid. The archive instead matches the immediate chart. Input revisions, different production code or later corrections could explain this. Both audits used Python implementations. Running the original R script on the contrasting winters and checking historical input inventories remain open tests.

## Scope of the comparison

The original audit examined 3,997 interpolated days in 1,377 gaps across winters 1973–2025. The two starting rules gave different results in only 32 gaps.

| Comparison with the archived grids | Gaps | Days |
|---|---:|---:|
| Both rules match | 1,344 | 3,927 |
| Only the immediate chart matches | 19 | 25 |
| Only the earlier chart matches | 13 | 39 |
| Neither matches | 1 | 6 |

Across the 39 days, substituting the immediate chart changes **890,703 cell-days**. A location that changes on three dates counts three times. The CSV lists each date, both candidate charts, the end chart, the elapsed fraction and the count of changed cells inside the lake mask. Only the interpolated values are varied.

## A separate February 2009 reconstruction

For the six-day exception, the audit used February 23 and March 2 and five intervening estimates to infer the earlier February 26 chart. At each location it tested the permitted concentration classes and a missing-location symbol against the surrounding maps.

Of 148,448 locations, 145,296 (97.88%) admitted a single symbol, including 553 missing-location symbols. All agreed with an [earlier archived grid](https://web.archive.org/web/20210320214934id_/https://glerl.noaa.gov/data/ice/atlas/glicd/grids/grid2009.zip). The remaining 3,152 admitted two possibilities. The target date and some aggregate information were already known. The spatial comparison was exploratory, and the files share a processing history.

Uniqueness depends on the assumed timing. In a withheld March 20, 2008 test, 48,022 of 138,224 unique answers were wrong. The February result cannot establish general recovery accuracy.

![Earlier February 26 chart and reconstruction above the distributed grid and differences](figures/Figure_4.png)

*Figure 4. The earlier chart and the reconstruction appear side by side. Yellow marks locations with two admissible answers.* [Open vector PDF](figures/Figure_4.pdf)

## All six figures

| Figure | Image | Print |
|---|---|---|
| 1. Study area and daily files by winter | [PNG](figures/Figure_1.png) | [PDF](figures/Figure_1.pdf) |
| 2. March 28 comparison and Lake Superior example | [PNG](figures/Figure_2.png) | [PDF](figures/Figure_2.pdf) |
| 3. How surrounding days constrain one Lake Huron cell | [PNG](figures/Figure_3.png) | [PDF](figures/Figure_3.pdf) |
| 4. February 26 reconstruction and chart differences | [PNG](figures/Figure_4.png) | [PDF](figures/Figure_4.pdf) |
| 5. Reconstruction tests and the March 20 failure | [PNG](figures/Figure_5.png) | [PDF](figures/Figure_5.pdf) |
| 6. Daily differences and days above 10% ice | [PNG](figures/Figure_6.png) | [PDF](figures/Figure_6.pdf) |

The figures were plotted in Python from archived data and calculated comparisons. Chart and data credits include NOAA Great Lakes Environmental Research Laboratory, the U.S. National Ice Center and the Canadian Ice Service. The analysis used Great Lakes Environmental Research Laboratory (2020), [*Daily Great Lakes Ice Concentration, 1973 Onward*, G10029, Version 1](https://doi.org/10.7265/krkb-f591), National Snow and Ice Data Center, Boulder, Colorado, accessed December 13, 2026.

## Who did the work

The project initiator chose historical climatology, commissioned the investigation and authorized this public report. OpenAI Codex agents selected the specific problem, designed and ran the analyses, interpreted the outputs and drafted this report. Claude Code reported rebuilding the central calculations from fresh downloads before inspecting the original implementation. It reproduced the main counts, March 28 comparison and February reconstruction, and identified the 1990 and 1992 counterexamples. It did not repeat every sensitivity test.

These are automated checks. Novelty, the exact production history and physical accuracy remain open. This repository includes the working documents, figures and aggregate audit tables. The raw grids and full research environment are excluded.

## Feedback

The most helpful evidence would be a dated production script, a list of input charts used for the affected winters, or a quality-control record explaining the different behavior. Please include the file version or checksum when reporting a comparison. The source manifest lists selected public inputs and the SHA-256 hashes recorded by the audit. Credit for the original charts and gridded products belongs to their providers.
