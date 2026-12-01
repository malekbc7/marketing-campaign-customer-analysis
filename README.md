# Marketing Campaign Customer Analysis

Exploratory analysis and hypothesis testing on two years of retail customer data.
Four hypotheses were tested, three were not supported, and one finding changes
how the company should target its offers.

## Business problem

The company sells wine, meat, gold, fish, sweets and fruit through stores, its
website and a catalogue. It has run five campaigns plus a final one.

Leadership does not know which customers buy, which channel they use, or who
accepts an offer. Before funding another campaign, they need to know which
customers drive revenue and which assumptions about them hold up.

## Data

2,240 customers, 28 variables, one row per customer. The fields cover the four Ps
of the marketing mix:

| Group | Variables |
|---|---|
| People | birth year, education, marital status, income, children at home |
| Product | spend on wine, fruit, meat, fish, sweets, gold over 2 years |
| Place | purchases via store, website, catalogue; web visits last month |
| Promotion | acceptance of five campaigns plus the final one; complaints |

The data is a snapshot. There is no transaction history and no event timestamps,
so every method works inside a one-row-per-customer grain.

## Data quality problems

Income arrived as text, in a money format like `$84,835.00`. Customer dates
arrived as text too, like `6/16/14`. Neither raised an error on import, which is
why they were easy to miss.

Other problems found:

- 24 missing incomes, the only missing values in the file
- `2n Cycle` in Education, a typo for 2nd Cycle, the old European Master level
- `Alone`, `YOLO` and `Absurd` in Marital_Status, 7 rows that are not real categories
- Birth years 1893, 1899 and 1900, which give customer ages over 110
- One income of 666,666, a repeated-digit placeholder rather than a salary

## Approach

1. Setup: libraries, display settings, chart defaults
2. Cleaning: type conversion, category repair, grouped median imputation
3. Feature engineering: children, age, spend, purchase counts, channel shares
4. Distributions and outliers: skew, IQR screening, selective treatment
5. Encoding: ordinal for Education, one-hot for Marital_Status and Country
6. Hypotheses and business questions: rank correlation and group comparison

## Two key decisions

**Categories were repaired before the incomes were filled.** The 24 missing
incomes use the median of each Education and Marital_Status group. If `2n Cycle`
were still a separate category at that point, it would get its own median and then
be merged into Master, so the filled values would change depending on the order.
Repairing first is the right order.

**Outliers were described, but only two things were actually changed.** The IQR
rule flags 8 incomes and 3 spending values:

| Value | Action | Reason |
|---|---|---|
| Birth years 1893, 1899, 1900 | Removed | They give impossible ages |
| Income of 666,666 | Kept and flagged | It is a complete customer record |
| 50 customers spending over 2,000 | Kept | Unusual spending is possible |

Deleting unusual customers removes the people who generate the revenue. That is
the most common mistake in this kind of analysis.

## Key findings

**Three of the four hypotheses were not supported, and each has a reason.**

| Hypothesis | Result | Evidence |
|---|---|---|
| Older customers prefer stores | Not supported | Age and store share: −0.11. Store share moves only 0.54 to 0.48 across five age bands. The age pattern is in the catalogue, +0.14 |
| Children drive online shopping | Partly supported | Children and web visits: +0.43, but children and web purchases: −0.19, and store purchases: −0.34 |
| Stores lose customers to other channels | Not supported | Every channel pair is positive: store to catalogue +0.71, store to web +0.67 |
| The US outperforms the rest of the world | Not supported | Mean spending is 3.0% higher on 109 customers |

**Wine and meat are most of the revenue.** Wine is 50.2% and meat 27.6%, together
77.8% of the total. The smaller categories are limited by customers who have never
tried them: 417 never bought sweets, 399 never bought fruit, 384 never bought
fish, against only 13 who never bought wine.

**Households with children behave differently from every other group.** Children
and total spending correlate at −0.483, the strongest relationship in the data.
Median spend falls from 1,189 with no children, to 305 with one, 93 with two and
88 with three. Those same households make the most web visits of any group, 6.05
a month against 3.49.

They browse the most and buy the least. A convenience offer does not fit. They
look short of money, and discounts correlate 0.44 with children.

**Few customers accepted campaigns.** Only 27.1% accepted any campaign. Campaign 2
converted at 1.34%, against 6% to 7.5% for the others.

## Recommendations

1. Offer fruit, sweets and fish to customers who already buy wine and meat. Nearly
   400 have never tried them, and these customers already buy from the company.
2. Stop treating the channels as competitors. Customers use all three. The aim is
   to make it easy to move between them.
3. Send price-led offers to households with children, not convenience messages.
   They generate the most web traffic and the least revenue.
4. Keep the high-spending customers without children. They carry the revenue and
   their profile is consistent.
5. Look at campaign 2. At 1.34% acceptance it is far below the others, and the
   reason is likely the offer or the timing rather than the audience.

## Repository contents

- `marketing_campaign_analysis.ipynb`: full analysis, 27 cells with findings
- `marketing_campaign_clean.csv`: cleaned dataset, 2,233 rows and 42 columns
- `marketing_data.csv`: original dataset, if redistribution is permitted

## Tools

Python, pandas, numpy, matplotlib, seaborn. Runs in Google Colab with no extra
installation. Spearman correlation is written directly on the ranks, so scipy is
not needed.

## Limitations

The dataset has no transaction dates. Retention, customer lifetime value and
cohort analysis cannot be calculated at this grain.

Income values repeat in round numbers and Recency is spread evenly across 100
days. Real purchase data does not look like that, so the extract may be synthetic
or heavily prepared. The results describe this dataset.

The analysis shows associations, not causes. It is not an A/B test.
