---
title: "Hullmarq: Weekly Bulk Carrier Values from Broker Reports"
date: 2026-12-07
description: "Estimates what a bulk carrier, from Handysize to Newcastlemax, is worth in any week since 2017, from sales, charter rates and newbuilding prices in public broker reports. Median error of 5.9% on 3,229 sales the model had not seen."
group: "Quantitative finance"
featured: 3
image: /assets/images/hullmarq/web-page.png
image_alt: "The Hullmarq web page: a form describing a 58,000 dwt bulk carrier built by Oshima in Japan in 2012 with its special survey due in June 2028, its estimated value with a range, and a chart of its value by week since 2017."
image_caption: "The web page: a ship's details, its estimated value and range, and its value by week."
image_position: "100% 0%"
toc: true
math: true
tags: [data-engineering, regression, backtesting, python, shipping]
---

## Overview

Hullmarq estimates the market value of bulk carriers, from Handysizes of 28,000 deadweight tonnes to Newcastlemaxes of over 200,000. It reads weekly PDF reports from two shipbrokers, builds a history of sales and market prices, and fits regression models on it. A web page and an API give a value for a ship in any week since 2017, with a range.

My [Probabilistic Vessel Valuation Engine](/projects/vessel-valuation-engine/) values a ship from the income it might earn in future. Hullmarq values it from what similar ships have sold for.

**[→ Live app](https://hullmarq-o6cgpexniq-ew.a.run.app)** &nbsp;·&nbsp; **[→ API documentation](https://hullmarq-o6cgpexniq-ew.a.run.app/docs)**

---

## Data

The sales come from the weekly reports of two brokers from 2017 to 2026: 474 from one and 336 from the other. The second broker's reports also give the charter rates and newbuilding prices.

- **Reading the tables.** A rule-based parser rebuilds each table from the position of the words on the page. It then checks its own result, for example by comparing the rows it found with the build years printed. Pages that fail go to a language model, which returns the same fields.
- **Matching ships.** The reports do not print IMO numbers, so ships are matched on name, build year, size and shipyard. Sister ships make this difficult, because they can differ by one digit in the name. The two brokers' 16,777 rows of sales resolve to 11,947 sales of 10,851 ships, as many sales are reported more than once.
- **Keeping two dates.** Every figure is stored with the week it describes and the time it was published. This makes it possible to ask what was known on any past date.

6,324 of the sales are of bulk carriers of the sizes covered. The models are fitted on the 5,061 that were [ordinary sales](#sales-left-out) with a price for the ship itself.

**Two brokers.** 2,519 sales were reported by both. Where both give an exact price, the two are within 5% of each other for 97% of sales, and the model takes their average. Neither broker was closer to the model where they differed. Where they are more than 10% apart, one of them must be wrong, and the sale is left out. The second broker added about 370 sales and fills weeks the first one misses. It did not make the values more accurate, but it shows up misprints.

**Graded prices.** About a fifth of the sales the models are fitted on have a price such as "high $39m" rather than an exact one. Each is read as one figure: "low" adds $0.2m to the number, "mid" $0.5m, "high" $0.8m and "excess" $0.1m. Where the same sale was also reported at an exact price, the difference was typically within $0.1m of these. Graded prices help fit the models, but only exact prices are used to test them. Prices such as "low $20's" are too vague and are left out.

---

## Model

There are five models, one for each group of sizes that trade alike: Handysize, Supramax/Ultramax, Panamax/Kamsarmax, Post-Panamax and Capesize/Newcastlemax. Each uses the charter rate and newbuilding price for its size. A market value and its range are calculated in three steps.

**1. Regression.** A hedonic regression, which prices a ship from its characteristics, is fitted by least squares to the log of the sale price:

\\[\ln P = f(a) + g(x) + \alpha \ln N + (\beta {+} \gamma a) \ln R\\]

where \\(P\\) is the price, \\(a\\) the ship's age, \\(N\\) the price of a new ship and \\(R\\) the one-year charter rate. The quadratic \\(f(a)\\) describes how ships lose value with age, and \\(\gamma\\) lets the effect of charter rates change with it. \\(g(x)\\) covers size, shipyard, scrubber and time to the next special survey, which has a steeper slope in its last year. Shipyard effects are shrunk towards the average for their country with a ridge penalty, so a few sales cannot give a yard a large premium.

**2. Recent sales.** Prices can stay above or below the regression for months. The result is scaled by the average gap between price and regression in the previous eight weeks. Newer sales count for more: a sale's weight halves every four weeks, so the values follow a turn in the market sooner. Each sale is weighted by how close the ship is in age: one five years older or younger counts for 61% of one the same age, and one ten years apart for 14%. Sales of other sizes count for a tenth, or a twentieth for Capesizes and Newcastlemaxes. This helps the largest ships most, as they are sold less often. A price far from the model is not counted: the few there are were misprints.

Post-Panamaxes, Capesizes and Newcastlemaxes are also brought to the average gap between their own sales and the model, over the previous two years for Post-Panamaxes and half a year for the other two. Their prices can stray for years from those of the sizes beside them, and Capesizes rose faster than smaller ships in 2025 and 2026.

**3. Range.** The range comes from the model's own errors on ships within three years of the same age, each measured as if that sale had been left out of the fit. It is set to contain about 80% of sale prices.

A regression was chosen because each effect can be checked against how the market works. A gradient-boosted tree was also trained on its errors, with 39 features, and did not improve the accuracy.

---

## Market reasoning

These are the main rules in the model and the reasons for them.

**Charter rates count for more on older ships.** An old ship has only a few years left to trade, so a good one-year charter can cover a large part of its price. A young ship has 20 years of earnings ahead and one good year changes little. Its price depends more on what it would cost to order a new one. For Supramaxes and Ultramaxes, with newbuilding prices unchanged, a 10% rise in charter rates adds about 0.1% to the value of a 5-year-old ship, 3% at 15 years and 5.5% at 22. These figures are approximate, for the reason given under [Limits](#limits).

**Recent sales of similar age set the level.** Brokers start from the last comparable sales, and the model does the same. Sales of ships close in age count the most, because young and old ships do not always move together. An early version treated all recent sales alike. When prices of younger ships rose, it raised old ships too, and valued those aged 20 to 24 about 5.6% too high. That is now about 2%.

**An upcoming special survey lowers the price.** A buyer who takes a ship with its survey due soon also takes on the cost of the drydocking and the time off hire. Most of the effect comes in the survey's last year, when prices fall by 3% to 6%, against 1% to 2% a year before that. A ship that has just passed its survey is worth 9% to 10% more than the same ship with the survey due now.

**A dry dock due soon lowers the price of an older ship.** From 15 years, the intermediate survey halfway between special surveys also needs a dry dock. When a report prints one as due within six months, and the special survey is over a year away, the model takes 4% off. Few reports give the date, and they write it in different ways, so this figure was measured on the sales that do rather than fitted. Where the date is missing, nothing is taken off.

**Nearly new ships follow the price of a new one.** A buyer can order a new ship instead, so nearly new ones rarely sell for much more. Those under two years old sold for 1.03 times the newbuilding price at the median, but in strong markets the model valued some at up to 1.45 times. Only 40% of any value above the price of a new ship is now counted.

**Larger is not always dearer.** Post-Panamaxes of 87,000 to 100,000 tonnes sell for less than smaller Kamsarmaxes of the same age. In 2025 and 2026, those built in China from 2010 to 2012 sold for about 14% less.

**Scrap value is the minimum.** An owner would not normally sell a ship for less than the breakers would pay. Scrap value is calculated separately, and the final value is the higher of the two.

---

## Sales left out

Some reported prices do not show what a ship would fetch in an ordinary sale. They are identified mainly from the comments in the reports and kept out of the model.

| Type of deal (sales) | Why it is left out |
|---|---|
| Auction or court sale (136) | The seller may have no choice over timing or price |
| Financing (104) | In a hire purchase or a sale and leaseback, the price is part of a loan |
| Special design (93) | Self-discharging ships, for example, have their own market |
| Newbuilding resale (70) | The ship has not been delivered yet |
| Poor condition (19) | The ship was damaged, laid up or out of class |
| Related companies (16) | The price was not agreed between independent parties |
| Purchase option (7) | The price was agreed years earlier, in a different market |
| Brokers disagree (6) | Their prices are over 10% apart, or their build years over a year |

Prices for several ships sold together are left out too, along with a few likely misprints.

Even a few such sales can matter. In an earlier version, two of the purchase options were about 35% below the model's value. One was the only young ship sold in its eight weeks, so it lowered the values of ships near its age. In one week of 2024, a ship built in 2022 came out worth more than the same ship built in 2023. That error led to the purchase options being found and removed. The model now also limits how far any single sale can move the others.

---

## Testing

The model was tested as it would have been used. At the end of each month from December 2018, it was refitted using only what had been published by then, and used to value the sales reported in the following month. That gives 3,229 test sales, all with an exact price. The table shows the regression alone, and the same values with the adjustments above.

| | Regression alone | Final value |
|---|---|---|
| Median error | 7.6% | 5.9% |
| Within 10% of the price | 63% | 75% |
| Within 20% of the price | 91% | 96% |
| Price inside the 80% range | 70% | 81% |
{: .table-results}

<figure class="figure-wide">
  <div class="figure-wide__scroll">
    <img src="/assets/images/hullmarq/error-by-quarter.png" alt="Two charts with a shared time axis, 2019 to 2026. Above, the one-year Supramax charter rate as a bold line, and in faint grey the prices of six example ships, all as 100 for 2019, with the troughs of the charter market marked in 2020, 2023 and 2025 and peaks in 2021 and 2024. Rates rise and fall further than prices; in late 2022 they fell much faster, and since 2025 prices have risen faster. Below, the median error by quarter, with and without the adjustment for recent sales. Without it the error reaches 17% in late 2022 and 11% in late 2026. With it the error stays between 4% and 9%, highest in late 2022." loading="lazy">
  </div>
  <figcaption>The regression alone misses most when ship prices and charter rates part: in late 2022 rates fell much faster than prices, and in 2026 prices rose faster than rates. Recent sales correct most of this. What remains rises when the market moves fast, as at the 2020 trough. The charter rate is the one-year rate for a Supramax. The grey lines are Hullmarq's own values of six ships built in Japan: a Handysize, Supramax, Kamsarmax and Capesize of 10 years, and Supramaxes of 5 and 15 years.</figcaption>
</figure>

By size, the median error ranges from about 5% to 7%:

| Size (test sales) | Median error | Within 10% of the price |
|---|---|---|
| Handysize (827) | 6.3% | 71% |
| Supramax (875) | 5.7% | 78% |
| Ultramax (288) | 5.2% | 83% |
| Panamax (348) | 6.7% | 70% |
| Kamsarmax (355) | 5.6% | 80% |
| Post-Panamax (129) | 6.2% | 71% |
| Capesize (339) | 6.0% | 75% |
| Newcastlemax (68) | 6.0% | 69% |
{: .table-results}

Some of this cannot be avoided. When two near-identical ships are sold within six weeks of each other, their own prices differ by 6% to 7% at the median, and by 9% for ships over 20 years old. Much of that comes down to condition, which the reports do not describe.

---

## Web page and API

The web page needs a bulk carrier's size and build year, and gives a value for the latest week or any week since 2017. The size decides which model is used. The country of build, yard, scrubber, month of the next special survey and, for older ships, month of the next dry dock can be added if they are known. Without a survey date, the ship is taken to be halfway between surveys.

When something makes a value less certain, the page says what the effect is. The country of build matters most. Without it, the value is an average across countries and the range is wider. For Supramaxes and Ultramaxes, the median error was 8.9% without the country and 5.5% with it. The page also warns when few similar ships have been sold, or when a size has recently sold for more or less than its values.

The page also answers three further questions:

- **How has the value changed?** A chart shows the ship's value each week since 2017. It can use all the data to date, or only what had been published at the time, which shows what the estimate would have been then.
- **What is a difference worth?** The ship can be compared with the same ship with some details changed, such as a scrubber, a different yard, a survey just passed or a dry dock due.
- **How does it lose value with age?** A second chart shows what the same ship would be worth in the same week if it were newer or older.

The API gives the same results to other programs, for example to value a list of ships. Neither shows ship names or individual sales.

---

## Limits

- The model does not see a ship's condition, fuel consumption or any charter attached to it.
- Values can lag a sharp market move by a few weeks, until new sales are reported.
- Ships over 20 years old are valued less accurately.
- Since July 2025, Capesizes and Newcastlemaxes have sold for about 4% more than their values. The model follows their rise, but late.
- A sale neither broker reported is missing, and a misprint only one of them made can pass into the model.
- Some sizes are not covered because too few are sold, such as 41,000 to 46,000 and 100,000 to 165,000 dwt.
- Charter rates and newbuilding prices have mostly moved together since 2017, so the model cannot reliably separate their effects. Questions such as "what if charter rates double?" are left out for this reason.
- These are estimates for demonstration, not certified valuations.

---

## Stack

- **Data:** Python, pdfplumber, PostgreSQL, SQLAlchemy, S3-compatible storage
- **Model:** NumPy
- **Serving:** FastAPI, Pydantic, plain HTML, CSS and JavaScript
- **Delivery:** Docker, GitHub Actions, Terraform, pytest, Playwright
