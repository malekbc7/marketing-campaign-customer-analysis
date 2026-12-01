
Exploratory analysis and hypothesis testing on two years of retail customer data.
Four hypotheses tested, three rejected, and one finding that changes how the
company should target its offers.

## The business problem

The company sells six product categories — wine, meat, gold, fish, sweets and
fruit — through three channels: physical stores, its website and a catalogue. It
has run five campaigns plus a final one.

Leadership does not know who buys, which channel they use, or who accepts an
offer. Before spending another budget on campaigns, they need to know which
customers actually drive revenue and which assumptions about them are wrong.

## The data

2,240 customers, 28 variables, one row per customer, covering the four Ps of the
marketing mix:

| Group | Variables |
|---|---|
| People | birth year, education, marital status, income, children at home |
| Product | spend on wine, fruit, meat, fish, sweets, gold over 2 years |
| Place | purchases via store, website, catalogue; web visits last month |
| Promotion | acceptance of five campaigns plus the final one; complaints |

The data is a snapshot. There is no transaction history and no event timestamps,
so every method works inside a one-row-per-customer grain.

## Data quality problems found

This is where most of the work was.

- **Income imported as text** in a money format (`$84,835.00`) and
  **Dt_Customer as text** (`6/16/14`). Neither raised an error on import.
- **24 missing incomes** — the only missing values in the file.
- **`2n Cycle`** in Education, a typo for 2nd Cycle, the old European Master level.
- **`Alone`, `YOLO`, `Absurd`** in Marital_Status — 7 rows that are not real
  categories.
- **Birth years 1893, 1899, 1900** — customers over 110 years old.
- **Income of 666,666** — a repeated-digit placeholder, not a salary.

## Approach

Six blocks, in the order the data forces:

1. **Setup** — libraries, display settings, chart defaults
2. **Cleaning** — type conversion, category repair, grouped median imputation
3. **Feature engineering** — children, age, spend, purchase counts, channel shares
4. **Distributions and outliers** — skew, IQR screening, selective treatment
5. **Encoding** — ordinal for Education, one-hot for Marital_Status and Country
6. **Hypotheses and business questions** — rank correlation and group comparison

## The two decisions that matter

**Category repair runs before imputation, not after.** The 24 missing incomes are
filled with the median of each Education × Marital_Status group. If `2n Cycle`
still existed as its own category at that point, it would get its own median and
then be merged into Master — so the filled values would depend on the order of
operations. Repairing first is the correct sequence.

**Outliers are described, not deleted.** The IQR rule flags 8 incomes and 3
spending values, but only two things are actually treated:

| Value | Action | Why |
|---|---|---|
| Birth years 1893, 1899, 1900 | Dropped | Cannot belong to a living customer |
| Income of 666,666 | Kept, flagged | Removing it deletes the highest-income customer |
| 50 customers spending over 2,000 | Kept | Real customers — the best ones |

Removing statistically unusual customers would delete the highest-value segment
from a spending analysis. That is the most common mistake in this kind of project.

## Key findings

**Three of four hypotheses were rejected, and each rejection carries evidence.**

| Hypothesis | Result | Evidence |
|---|---|---|
| Older customers prefer stores | Not supported | Age vs store share −0.11; store share moves only 0.54 → 0.48 across five age bands. The real age pattern is the catalogue, +0.14 |
| Children drive online shopping | Partly supported | Children vs web visits +0.43, but vs web purchases −0.19 and store purchases −0.34 |
| Stores cannibalised by other channels | Not supported | All channel pairs positive: store–catalogue +0.71, store–web +0.67 |
| US outperforms the rest of the world | Not supported | 3.0% mean gap on 109 customers |

**Revenue is concentrated.** Wine (50.2%) and meat (27.6%) are 77.8% of all
revenue. The four smaller categories are held back by customers who have never
tried them — 417 never bought sweets, 399 never bought fruit, 384 never bought
fish — against only 13 who never bought wine. Untried, not unwanted.

**Families are the most interesting segment.** Children and spending correlate at
**−0.483**, the strongest relationship in the data. Median spend falls from 1,189
with no children to 305, 93 and 88. Those same households make the most web
visits of any group, 6.05 a month against 3.49.

They research the most and buy the least. A convenience message would miss the
point — they look budget-constrained, with discounts correlating 0.44 with
children.

**Campaign engagement is thin.** Only 27.1% of customers accepted any campaign.
Campaign 2 converted at 1.34% against 6–7.5% for the others.

## Recommendations

1. **Target the untried categories at existing wine and meat buyers.** Nearly 400
   customers have never bought fruit, sweets or fish. They already trust the
   company, so a trial or bundle offer is the cheapest revenue available.
2. **Stop treating channels as competing.** Customers use all three. The lever is
   making it easy to move between them, not defending stores.
3. **Segment families by conversion, not convenience.** They generate the most
   web traffic and the least revenue. A price-led offer fits better.
4. **Protect the childless high spenders.** They carry the revenue, and their
   profile is consistent enough to identify.
5. **Investigate campaign 2.** At 1.34% acceptance it is an outlier, and the
   answer lies in the offer or the timing, not the audience.

## Repository contents

- `marketing_campaign_analysis.ipynb` — full analysis, 27 cells with findings
- `marketing_campaign_clean.csv` — cleaned dataset, 2,233 × 42
- `marketing_data.csv` — original raw extract

## Tools

Python — pandas, numpy, matplotlib, seaborn. Runs in Google Colab with no additional installation. Spearman correlation is implemented directly on ranks, so scipy is not required.

## Limitations

The extract has no transaction history or event timestamps, so retention curves and cohort analysis are not possible at this grain.

Incomes repeat in round values and Recency is spread evenly across all 100 days, which real purchase data does not do. The patterns here describe this dataset. Before acting on them, the source of the extract should be confirmed.
