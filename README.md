# Diamond Price Analysis (SAS Enterprise Guide)

What really makes a diamond expensive? This project analyses **53,940 diamonds** to find which of the 4 Cs (carat, cut, colour, clarity) has the greatest influence on price. Built for the **Business Intelligence** course at the University of Debrecen.

## Main Finding: Carat Is King

**Carat weight is by far the strongest driver of price** (correlation with price ≈ 0.92). It is so strong that it hides the effect of cut, colour and clarity.

| Carat category | Average price |
|---|---|
| Small (< 0.5 ct) | ~$1,000 |
| Medium (0.5–1 ct) | ~$2,300 |
| Large (1–2 ct) | ~$7,200 |
| Exceptional (2+ ct) | ~$15,000 |

## The Price Paradox

At first sight, "worse" diamonds look more expensive:

- **Fair** cut diamonds average more than **Ideal** cut ones
- **J** colour (the most yellow grade) averages more than **D** (colourless)
- **SI2** clarity averages more than the clearest grades

The reason: lower-grade diamonds tend to be **larger**. Fair cut diamonds average about 1.05 carats, while Ideal cut diamonds average about 0.70 carats.

When carat is held at the high end (diamonds over 2 carats only), better cuts do command higher prices again. Among diamonds above $10,000, Ideal and Premium cuts make up over 68%, and Fair cut is under 3%.

**Conclusion:** carat gets a diamond into the luxury tier, but cut, colour and clarity decide which diamonds reach the very top.

## Analysis Steps

1. **Imported and checked the data**: 53,940 rows, no missing values
2. **Created new variables**: `volume` (x × y × z), `price_category` (Budget / Mid-Range / Luxury / Ultra) and `carat_category` (Small / Medium / Large / Exceptional)
3. **Summary statistics and frequency tables** for price, carat, cut, colour and clarity
4. **Charts**: average price by cut, colour, clarity and carat category; average carat by cut; price distribution box plot
5. **Filters and queries**: diamonds over 2 carats, and diamonds above $10,000, to test the hypothesis

## Tools

| Tool | Purpose |
|---|---|
| SAS Enterprise Guide | Data import, Query Builder, computed columns, summary statistics, charts and filters |

## Dataset

**Source:** [Diamonds dataset – Kaggle](https://www.kaggle.com/datasets/shivam2503/diamonds)

| Property | Value |
|---|---|
| Rows | 53,940 |
| Key fields | carat, cut, color, clarity, price, x, y, z |

## Charts

<!-- Add exported chart images here, for example the "price by carat category" staircase chart -->

## Key Learnings

- Forming and testing a hypothesis with real data
- Spotting a confounding variable (carat) that hides the true effect of other factors
- Creating computed columns and categories to make patterns visible
- Presenting data findings as a clear story

## Author

**Basmala Soliman**
- GitHub: [github.com/basmalas](https://github.com/basmalas)
- LinkedIn: [linkedin.com/in/basmalaraafatt](https://linkedin.com/in/basmalaraafatt)
