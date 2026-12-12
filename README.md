# Maruti Suzuki India Ltd: Financial Model & Equity Valuation

A three-statement financial model and valuation of Maruti Suzuki India Ltd (NSE: MARUTI), built from five years of annual reports with forecasts to FY31.

**View the model online (view-only):** [Google Sheets link]((https://docs.google.com/spreadsheets/d/1LrOfPt-IG6RFbv-LWVoqNUIhuIb1VJe027v2CeWAK5I/edit?usp=sharing))  
**Summary report:** [`Maruti_Suzuki_Valuation_Summary.pdf`](Maruti_Suzuki_Valuation_Summary.pdf)  
**Full working Excel model:** available on request

![Cover](images/01_cover.png)

---

## What's in the model

| Sheet | What it covers |
|---|---|
| Dashboard | Valuation summary, football field chart, key financials |
| Assumptions | Scenario dropdown (Bull / Base / Bear) and all forecast drivers |
| Revenue | Revenue built from domestic and export volumes × realisation per vehicle, with a capacity check |
| IS / BS / CF | Income statement, balance sheet and cash flow statement, FY22A–FY31E, fully linked |
| Schedules | Capex and depreciation, working capital (days), retained earnings, treasury income |
| Ratios | Profitability, efficiency, solvency, 3-step and 5-step DuPont |
| Horizontal / CommonSize | Year-on-year trend analysis and common-size statements |
| Beta | 3-year weekly regression of Maruti returns on the Nifty 50 |
| WACC | CAPM cost of equity and weighted average cost of capital |
| DCF | FCFF valuation with perpetuity growth and exit multiple methods |
| DDM_FCFE | Gordon growth and two-stage dividend discount models, FCFE cross-check |
| Comps | Peer multiples: Mahindra & Mahindra, Tata Motors PV, Hyundai Motor India, Force Motors |
| Sensitivity | Value per share across WACC × terminal growth and WACC × exit multiple |

The balance sheet balances in every year, and historical totals tie back to the annual reports (check rows are included on each statement).

---

## Key outputs (Base case)

| Method | Value per share (₹) |
|---|---|
| DCF: perpetuity growth | 8,407 |
| DCF: exit multiple (15.2x EV/EBITDA) | 13,417 |
| FCFE + net cash | 8,392 |
| Peer P/E (median) | 12,501 |
| Peer EV/EBITDA (median) | 12,855 |
| **Weighted value** | **10,437** |
| Share price (12-Dec-2026) | 13,750 |

| Scenario | DCF value (₹) | Weighted value (₹) |
|---|---|---|
| Bull | 10,136 | 11,773 |
| Base | 8,407 | 10,437 |
| Bear | 5,928 | 8,516 |

**What I found:** on a perpetuity-growth DCF, the market price sits above my base-case range. The gap comes down to three things: a regression beta of 1.14 (cost of equity 13.5%), the margin squeeze in H1 FY27 (EBITDA margin fell to 9.1% from 12.6% as material costs rose), and the fact that peers trade at about 15x EV/EBITDA while my perpetuity DCF implies only 7.2x at exit. Using the peer multiple instead brings the value close to the current price.

![Dashboard](images/02_dashboard.png)

---

## Key assumptions

- **Volumes:** domestic growth of 18% in FY27 (H1 FY27 was +31.6% after the GST cut), slowing to 5–6%; exports growing 5–10% a year. Volumes stay within planned capacity (2.9 million units by FY27, 3.65 million by FY31).
- **Margins:** material costs at 75.8% of revenue in FY27, easing to 72.6% by FY31, taking EBITDA margin from 8.8% to 12.0%.
- **Capex:** 4.5–5.5% of revenue to fund capacity expansion.
- **Cost of capital:** risk-free rate 5.36% (10-year G-sec of 7.23% less India's 1.87% default spread), equity risk premium 7.08% (Damodaran, Jan 2026), beta 1.14, terminal growth 6%.
- **Discounting:** end-of-year, FY27 = year 1, from 31-Mar-2026 (latest audited balance sheet).

![DCF](images/03_dcf.png)

---

## Data sources

- Maruti Suzuki annual reports FY2021-22 to FY2025-26 (consolidated statements, notes, Board's Report)
- Q2 FY27 investor presentation (H1 FY27 results and volumes)
- FY26 annual reports of Mahindra & Mahindra, Tata Motors Passenger Vehicles, Hyundai Motor India and Force Motors
- Weekly prices for Maruti and the Nifty 50 (Investing.com), India 10-year G-sec yield (Investing.com)
- Damodaran, Country Default Spreads and Risk Premiums (January 2026)

Full notes on methodology and limitations are in the Notes sheet.

---

## Viewing the model

- The **Google Sheet** shows the full model with formulas (view-only). Click any cell to see how it is calculated.
- The **PDF summary** covers the cover page, dashboard, financial statements, ratios, DCF, peer comparison and sensitivity tables.
- The working Excel file, with the live Bull / Base / Bear scenario dropdown, is **available on request**. Feel free to reach out on LinkedIn.

Colour key: blue = input, black = formula, green = link from another sheet.

---

## Skills

Financial statement analysis · Three-statement modelling · DCF (FCFF) · DDM · Relative valuation · CAPM & WACC · Regression · Scenario and sensitivity analysis · Excel

---

## Disclaimer

This is a personal learning project built from public information. It is not investment advice or a recommendation to buy, sell or hold any security, and it does not give a target price. I am not registered with SEBI as a research analyst or investment adviser, and I hold no position in the companies covered.

**Sri Harshith** · FMVA® · CFA Level I Candidate

© 2026 Sri Harshith. All rights reserved. This work may not be copied, republished or reused without permission.
