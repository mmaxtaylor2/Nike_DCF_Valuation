# Nike DCF Valuation

**Skills:** Excel · DCF valuation · WACC · trading comps · football field · sensitivity tables

**Keywords:** DCF valuation · Comparable company analysis · Financial modeling · WACC · Equity research

I wanted to know whether Nike's share price after its sell-off made sense if margins recover to normal levels. I built a full DCF in Excel and checked it against trading multiples for Adidas, Lululemon, Puma and Under Armour.

![Valuation football field](assets/football_field.svg)

**What I found**
- **The DCF gives about $86.64 a share,** roughly 51% above the $57.34 price in the model (8.1% WACC, 2.5% terminal growth)
- **Trading comps bracket the current price:** $54–$73 on EV/revenue and $44–$59 on EV/EBITDA
- **So the DCF only works if margins recover.** The comps say the market is pricing Nike on today's depressed earnings, not a rebound
- **About 78% of the DCF value sits in the terminal value,** so small changes to WACC or long-term margins move the answer a lot

**What's in the workbook:** historical financials, assumptions, an operating forecast, the DCF, a WACC × terminal growth sensitivity table, public comps and a football field chart.

**Notes:** the median comps multiple leaves out Puma, whose EV/EBITDA (about 85x) is distorted by very low EBITDA.

## Pipeline

```mermaid
flowchart LR
    S0["Historical<br/>financials"]
    S1["Operating forecast<br/>growth, margins"]
    S2["Free cash flow<br/>and WACC"]
    S3["DCF and<br/>sensitivity"]
    S4["Comps and<br/>football field"]
    S0 --> S1 --> S2 --> S3 --> S4
```
