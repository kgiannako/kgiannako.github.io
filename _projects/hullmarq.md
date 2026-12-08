---
title: "Hullmarq: Weekly Bulk Carrier Values from Broker Reports"
date: 2026-12-07
description: "Estimates what a bulk carrier, from Handysize to Newcastlemax, is worth in any week since 2017, from sales, charter rates and newbuilding prices in public broker reports. Median error of 6.0% on 2,957 sales the model had not seen."
group: "Quantitative finance"
featured: 3
image: /assets/images/hullmarq/web-page.png
image_alt: "The Hullmarq web page: a form describing a 58,000 dwt bulk carrier built by Oshima in Japan in 2012, its estimated value with a range, and a chart of its value by week since 2017."
image_caption: "The web page: a ship's details, its estimated value and range, and its value by week."
image_position: "100% 0%"
toc: true
math: true
tags: [data-engineering, regression, backtesting, python, shipping]
---

## Overview

Hullmarq estimates the market value of bulk carriers, from Handysizes of 28,000 deadweight tonnes to Newcastlemaxes of over 200,000. It reads weekly PDF reports from shipbrokers, builds a history of sales and market prices, and fits regression models on it. A web page and an API give a value for a ship in any week since 2017, with a range.

My [Probabilistic Vessel Valuation Engine](/projects/vessel-valuation-engine/) values a ship from the income it might earn in future. Hullmarq values it from what similar ships have sold for.

**[→ Live app](https://hullmarq-o6cgpexniq-ew.a.run.app)** &nbsp;·&nbsp; **[→ API documentation](https://hullmarq-o6cgpexniq-ew.a.run.app/docs)**

---

## Data

The sales come from 480 weekly reports from 2017 to 2026, and the charter rates and newbuilding prices from another 298.

- **Reading the tables.** A rule-based parser rebuilds each table from the position of the words on the page. It then checks its own result, for example by comparing the rows it found with the build years printed. Pages that fail go to a language model, which returns the same fields.
- **Matching ships.** The reports do not print IMO numbers, so ships are matched on name, build year, size and shipyard. Sister ships make this difficult, because they can differ by one digit in the name. The 11,345 reported sales resolve to about 10,200 ships.
- **Keeping two dates.** Every figure is stored with the week it describes and the time it was published. This makes it possible to ask what was known on any past date.

About 6,000 of the sales are of bulk carriers of the sizes covered. The models are fitted on the 3,691 that were [ordinary sales](#sales-left-out) with an exact price.

The sales come from one broker. The other broker's reports also list sales, which were used as a check: where the two can be compared, 98% of build years match and 96% of prices are within 5%.

---

## Model

There are five models, one for each group of sizes that trade alike: Handysize, Supramax/Ultramax, Panamax/Kamsarmax, Post-Panamax and Capesize/Newcastlemax. Each uses the charter rate and newbuilding price for its size. A market value and its range are calculated in three steps.

**1. Regression.** A hedonic regression, which prices a ship from its characteristics, is fitted by least squares to the log of the sale price:

\\[\ln P = f(a) + g(x) + \alpha \ln N + (\beta {+} \gamma a) \ln R\\]

where \\(P\\) is the price, \\(a\\) the ship's age, \\(N\\) the price of a new ship and \\(R\\) the one-year charter rate. The quadratic \\(f(a)\\) describes how ships lose value with age, and \\(\gamma\\) lets the effect of charter rates change with it. \\(g(x)\\) covers size, shipyard, scrubber and time to the next special survey. Shipyard effects are shrunk towards the average for their country with a ridge penalty, so a few sales cannot give a yard a large premium.

**2. Recent sales.** Prices can stay above or below the regression for months. The result is scaled by the average gap between price and regression in the previous eight weeks. Each sale is weighted by how close the ship is in age: one five years older or younger counts for 61% of one the same age, and one ten years apart for 14%. Sales of other sizes count for a tenth. This helps Capesizes most, as they are sold less often.

**3. Range.** The range comes from the model's own errors on ships within three years of the same age, each measured as if that sale had been left out of the fit. It is set to contain about 80% of sale prices.

A regression was chosen because each effect can be checked against how the market works. A gradient-boosted tree was also trained on its errors, with 39 features, and did not improve the accuracy.

---

## Market reasoning

These are the main rules in the model and the reasons for them.

**Charter rates count for more on older ships.** An old ship has only a few years left to trade, so a good one-year charter can cover a large part of its price. A young ship has 20 years of earnings ahead and one good year changes little. Its price depends more on what it would cost to order a new one. For Supramaxes and Ultramaxes, with newbuilding prices unchanged, a 10% rise in charter rates adds about 0.2% to the value of a 5-year-old ship, 3% at 15 years and 5% at 22. These figures are approximate, for the reason given under [Limits](#limits).

**Recent sales of similar age set the level.** Brokers start from the last comparable sales, and the model does the same. Sales of ships close in age count the most, because young and old ships do not always move together. An early version treated all recent sales alike. When prices of younger ships rose, it raised old ships too, and valued those aged 20 to 24 about 5.6% too high. That is now about 2%.

**An upcoming special survey lowers the price.** A buyer who takes a ship with its survey due soon also takes on the cost of the drydocking and the time off hire. In the models, a ship that has just passed its survey is worth 7% to 10% more than the same ship with the survey due now.

**Nearly new ships follow the price of a new one.** A buyer can order a new ship instead, so nearly new ones rarely sell for much more. Those under two years old sold for 1.03 times the newbuilding price at the median, but in strong markets the model valued some at up to 1.45 times. Only 40% of any value above the price of a new ship is now counted.

**Larger is not always dearer.** Post-Panamaxes of 87,000 to 100,000 tonnes sell for less than smaller Kamsarmaxes of the same age. In 2025 and 2026, those built in China from 2010 to 2012 sold for about 14% less.

**Scrap value is the minimum.** An owner would not normally sell a ship for less than the breakers would pay. Scrap value is calculated separately, and the final value is the higher of the two.

---

## Sales left out

Some reported prices do not show what a ship would fetch in an ordinary sale. They are identified mainly from the comments in the reports and kept out of the model.

| Type of deal (sales) | Why it is left out |
|---|---|
| Auction or court sale (117) | The seller may have no choice over timing or price |
| Financing (79) | In a hire purchase or a sale and leaseback, the price is part of a loan |
| Special design (48) | Self-discharging ships, for example, have their own market |
| Newbuilding resale (42) | The ship has not been delivered yet |
| Poor condition (13) | The ship was damaged, laid up or out of class |
| Related companies (11) | The price was not agreed between independent parties |
| Purchase option (9) | The price was agreed years earlier, in a different market |

Prices for several ships sold together are left out too, along with a few likely misprints.

Even a few such sales can matter. In an earlier version, two of the purchase options were about 35% below the model's value. One was the only young ship sold in its eight weeks, so it lowered the values of ships near its age. In one week of 2024, a ship built in 2022 came out worth more than the same ship built in 2023. That error led to the purchase options being found and removed. The model now also limits how far any single sale can move the others.

---

## Testing

The model was tested as it would have been used. At the end of each month from December 2018, it was refitted using only what had been published by then, and used to value the sales reported in the following month. That gives 2,957 test sales. The table shows the regression alone, and the same values with the adjustments above.

| | Regression alone | Final value |
|---|---|---|
| Median error | 7.8% | 6.0% |
| Within 10% of the price | 61% | 73% |
| Within 20% of the price | 91% | 95% |
| Price inside the 80% range | 69% | 80% |
{: .table-results}

<figure class="figure-wide">
  <div class="figure-wide__scroll">
    <img src="/assets/images/hullmarq/error-by-quarter.png" alt="Line chart of median error by quarter from 2019 to 2026. Adjusting for recent sales lowers the error most in 2022 and 2026, from 16% and 12% to 8% and 6%." loading="lazy">
  </div>
  <figcaption>Recent sales help most when the market moves quickly, as in 2022 and 2026.</figcaption>
</figure>

By size, the median error ranges from about 5% to 8%:

| Size (test sales) | Median error | Within 10% of the price |
|---|---|---|
| Handysize (765) | 6.3% | 71% |
| Supramax (802) | 5.7% | 75% |
| Ultramax (270) | 4.9% | 82% |
| Panamax (312) | 7.6% | 66% |
| Kamsarmax (317) | 5.4% | 76% |
| Post-Panamax (118) | 5.4% | 73% |
| Capesize (313) | 6.0% | 73% |
| Newcastlemax (60) | 6.6% | 63% |
{: .table-results}

Some of this cannot be avoided. When two near-identical ships are sold within six weeks of each other, their own prices differ by 6% to 7% at the median, and by 9% for ships over 20 years old. Much of that comes down to condition, which the reports do not describe.

---

## Web page and API

The web page needs a bulk carrier's size and build year, and gives a value for the latest week or any week since 2017. The size decides which model is used. The country of build, yard, scrubber and survey date can be added if they are known.

When something makes a value less certain, the page says what the effect is. The country of build matters most. Without it, the value is an average across countries and the range is wider. For Supramaxes and Ultramaxes, the median error was 8.7% without the country and 5.7% with it. The page also warns when few similar ships have been sold, or when a size has recently sold for more or less than its values.

The page also answers three further questions:

- **How has the value changed?** A chart shows the ship's value each week since 2017. It can use all the data to date, or only what had been published at the time, which shows what the estimate would have been then.
- **What is a difference worth?** The ship can be compared with the same ship with some details changed, such as a scrubber, a different yard or a survey just passed.
- **How does it lose value with age?** A second chart shows what the same ship would be worth in the same week if it were newer or older.

The API gives the same results to other programs, for example to value a list of ships. Neither shows ship names or individual sales.

---

## Limits

- The model does not see a ship's condition, fuel consumption or any charter attached to it.
- Values can lag a sharp market move by a few weeks, until new sales are reported.
- Ships over 20 years old are valued less accurately, and Newcastlemaxes about 4% too low.
- Some sizes are not covered because too few are sold, such as 41,000 to 46,000 and 100,000 to 165,000 dwt.
- Charter rates and newbuilding prices have mostly moved together since 2017, so the model cannot reliably separate their effects. Questions such as "what if charter rates double?" are left out for this reason.
- These are estimates for demonstration, not certified valuations.

---

## Stack

- **Data:** Python, pdfplumber, PostgreSQL, SQLAlchemy, S3-compatible storage
- **Model:** NumPy
- **Serving:** FastAPI, Pydantic, plain HTML, CSS and JavaScript
- **Delivery:** Docker, GitHub Actions, Terraform, pytest, Playwright
