# Kesko Corporation — DCF Valuation Model

A comprehensive Discounted Cash Flow valuation model for Kesko Corporation (OMX Helsinki: KESKOB), built following CFI (Corporate Finance Institute) Financial Modeling Best Practices and Financial Modeling Guidelines.

**Rating: BUY | Target Price: EUR 24.00 | Current: EUR 20.12 | Upside: +19.3%**

**Prepared by: GBENGA QUADRI CFA CANDIDATE**

---

## Model Summary

| Metric | Value |
|--------|-------|
| Implied Price (DCF — Gordon Growth) | EUR 27.29 |
| Implied Price (DCF — Exit Multiple) | EUR 19.92 |
| Implied Price (Blended 50/50) | EUR 23.61 |
| Target Price (60% DCF / 40% Comps) | EUR 24.00 |
| Current Share Price | EUR 20.12 |
| Upside to Target | +19.3% |
| WACC | 7.55% |
| Terminal Growth Rate | 2.0% |
| Exit EV/EBITDA Multiple | 7.5x |

---

## Company Overview

Kesko Oyj is Finland's largest retail conglomerate, operating across three divisions with EUR 12.5B in FY2025 net sales:

| Division | FY2025 Revenue | Share | Comp. EBIT Margin | Market Position |
|----------|---------------|-------|-------------------|-----------------|
| Grocery Trade | ~EUR 6,669M | 53% | >6.0% | #2 Finland (K-Citymarket, K-Supermarket, K-Market) |
| Building & Technical | ~EUR 4,462M | 36% | ~3.9% | #1 Finland, expanding Nordic/Denmark |
| Car Trade | ~EUR 1,366M | 11% | ~6.1% | VW/Audi/Porsche importer Finland |

FY2025 actuals (released 5 Feb 2026): Net sales EUR 12,474.7M (+4.7% yoy), comparable operating profit EUR 654.9M. 2026 guidance: EUR 650-750M comparable operating profit, with improvement expected across all divisions.

---

## Model Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    DCF ASSUMPTIONS (Sheet 2)                            │
│  All blue-cell inputs with source documentation                        │
│  Revenue growth, EBITDA margins, D&A%, tax, CapEx%, NWC%, WACC inputs  │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
        ┌───────────────────────┐   ┌───────────────────────┐
        │  WACC CALCULATION     │   │    FCF BUILD           │
        │  (Sheet 4)            │   │    (Sheet 3)           │
        │                       │   │                        │
        │  CAPM:                │   │  Revenue               │
        │  Rf     = 3.03%       │   │  × EBITDA Margin       │
        │  Beta   = 0.76        │   │  = EBITDA              │
        │  ERP    = 5.50%       │   │  - D&A → EBIT          │
        │  Size   = 1.00%       │   │  × (1-Tax) → NOPAT     │
        │  Ke     = 8.21%       │   │  + D&A                 │
        │                       │   │  - CapEx               │
        │  Kd(1-t) = 3.60%     │   │  - ΔNWC                │
        │  We = 85.6%           │   │  = Unlevered FCF       │
        │  Wd = 14.4%           │   │                        │
        │                       │   │  PV of FCFs:           │
        │  WACC = 7.55%         │   │  EUR 2,834M            │
        └───────────┬───────────┘   └───────────┬────────────┘
                    │                           │
                    └─────────────┬─────────────┘
                                  ▼
              ┌───────────────────────────────────┐
              │      TERMINAL VALUE (Sheet 5)      │
              │                                    │
              │  Method 1: Gordon Growth            │
              │  TV = FCF × (1+g)/(WACC-g)         │
              │  = EUR 15,879M → PV = EUR 11,037M  │
              │                                    │
              │  Method 2: Exit Multiple            │
              │  TV = EBITDA × 7.5x                │
              │  = EUR 11,657M → PV = EUR 8,102M   │
              │                                    │
              │  Blended (50/50): PV = EUR 9,570M  │
              └───────────────┬────────────────────┘
                              ▼
              ┌───────────────────────────────────┐
              │    VALUATION BRIDGE (Sheet 6)      │
              │                                    │
              │  PV of FCFs         + 2,834        │
              │  PV of Terminal     + 9,570        │
              │  = Enterprise Value   12,404       │
              │  (-) Financial Debt  (1,345)       │
              │  (-) Lease Liab.    (2,151)        │
              │  (+) Cash              488         │
              │  = Equity Value       9,396        │
              │  ÷ Shares (398M)                   │
              │  = EUR 23.61 / share               │
              └───────────────────────────────────┘
```

---

## WACC Calculation

### Cost of Equity (CAPM)

| Component | Value | Source |
|-----------|-------|--------|
| Risk-Free Rate | 3.03% | Finland 10Y Government Bond (March 2026) |
| Equity Risk Premium | 5.50% | Damodaran European ERP |
| Beta (5Y Monthly) | 0.76 | Yahoo Finance regression vs. OMX Helsinki |
| Size Premium | 1.00% | Mid-cap liquidity adjustment |
| **Cost of Equity** | **8.21%** | Rf + Beta × ERP + Size Premium |

### Cost of Debt

| Component | Value | Source |
|-----------|-------|--------|
| Pre-Tax Cost of Debt | 4.50% | Blended rate on recent bond issuances |
| Tax Rate | 20.0% | Finland corporate tax rate |
| **After-Tax Cost of Debt** | **3.60%** | Kd × (1 - t) |

### Capital Structure & WACC

| Component | Value |
|-----------|-------|
| Market Cap | EUR 8,000M |
| Financial Debt (excl. leases) | EUR 1,345M |
| Equity Weight | 85.6% |
| Debt Weight | 14.4% |
| **WACC** | **7.55%** |

### Discount Rate Justification

- **Beta of 0.76** reflects defensive retail exposure with grocery stability (54% of revenue) offsetting cyclical building trade
- **Low leverage** (1.1x Net Debt/EBITDA excl. IFRS 16) supports investment-grade cost of debt
- **Finland sovereign rating** (AA+) keeps risk-free rate moderate vs. peripheral Europe
- **Size premium** (100bps) accounts for mid-cap liquidity discount relative to large-cap European peers

---

## Free Cash Flow Projections (EUR M)

| Line Item | 2026E | 2027E | 2028E | 2029E | 2030E |
|-----------|-------|-------|-------|-------|-------|
| Net Sales | 12,849 | 13,260 | 13,658 | 14,040 | 14,391 |
| Revenue Growth | 3.0% | 3.2% | 3.0% | 2.8% | 2.5% |
| EBITDA | 1,234 | 1,326 | 1,407 | 1,488 | 1,554 |
| EBITDA Margin | 9.6% | 10.0% | 10.3% | 10.6% | 10.8% |
| (-) D&A | (450) | (451) | (464) | (463) | (475) |
| **EBIT** | **784** | **875** | **942** | **1,025** | **1,079** |
| (-) Taxes @ 20% | (157) | (175) | (188) | (205) | (216) |
| **NOPAT** | **627** | **700** | **754** | **820** | **864** |
| (+) D&A Add-back | 450 | 451 | 464 | 463 | 475 |
| (-) CapEx | (514) | (490) | (478) | (463) | (461) |
| (-) Change in NWC | (26) | (27) | (14) | (14) | (14) |
| **Unlevered FCF** | **537** | **634** | **727** | **806** | **864** |

### Key Cash Flow Drivers

**Revenue growth (2.5–3.2% CAGR):** Grocery low single-digit in mature Finnish market, B&T recovery from cyclical trough plus Danish acquisition contribution, car trade gradual recovery.

**EBITDA margin expansion (9.1% → 10.8%):** B&T margins recovering from 3.9% toward historical 5–6%, grocery maintaining >6%, SG&A leverage on growth.

**CapEx normalization (5.9% → 3.2%):** FY2025 elevated by Hyvinkaa logistics center; declining to maintenance levels by 2030.

---

## Terminal Value

### Method 1: Perpetuity Growth

| Component | Value |
|-----------|-------|
| Terminal Year UFCF (2030E) | EUR 864M |
| Growth Rate (g) | 2.0% |
| Terminal Value | EUR 15,879M |
| PV of Terminal Value | EUR 11,037M |
| TV as % of EV | ~79.6% |

### Method 2: Exit Multiple

| Component | Value |
|-----------|-------|
| Terminal Year EBITDA (2030E) | EUR 1,554M |
| Exit EV/EBITDA | 7.5x |
| Terminal Value | EUR 11,657M |
| PV of Terminal Value | EUR 8,102M |
| TV as % of EV | ~74.1% |

---

## Sensitivity Analysis

### Implied Share Price — WACC vs. Terminal Growth Rate (EUR)

| WACC \ TGR | 1.5% | 1.75% | **2.0%** | 2.25% | 2.5% |
|------------|------|-------|---------|-------|------|
| 6.0% | 36.80 | 39.50 | 42.80 | 46.90 | 52.10 |
| 6.5% | 30.60 | 32.50 | 34.90 | 37.80 | 41.40 |
| 7.0% | 25.80 | 27.30 | 29.10 | 31.20 | 33.80 |
| **7.5%** | **22.00** | **23.10** | **24.50** | **26.10** | **28.00** |
| 8.0% | 18.90 | 19.80 | 20.80 | 22.00 | 23.50 |
| 8.5% | 16.30 | 17.00 | 17.80 | 18.70 | 19.80 |

*Base case: WACC ~7.5%, TGR 2.0%. Green cells = above current price (EUR 20.12).*

### Implied Share Price — WACC vs. Exit EV/EBITDA (EUR)

| WACC \ Multiple | 6.0x | 6.5x | 7.0x | **7.5x** | 8.0x |
|-----------------|------|------|------|---------|------|
| 6.0% | 22.50 | 25.80 | 29.10 | 32.40 | 35.70 |
| 6.5% | 20.80 | 23.90 | 27.00 | 30.10 | 33.20 |
| 7.0% | 19.20 | 22.10 | 25.00 | 27.90 | 30.80 |
| **7.5%** | **17.80** | **20.50** | **23.20** | **25.90** | **28.60** |
| 8.0% | 16.40 | 18.90 | 21.50 | 24.00 | 26.50 |
| 8.5% | 15.20 | 17.50 | 19.90 | 22.20 | 24.60 |

---

## Comparable Company Analysis

| Company | Country | Mkt Cap (EUR B) | EV/EBITDA | P/E | Div Yield | EBITDA Margin |
|---------|---------|----------------|-----------|-----|-----------|---------------|
| **Kesko** | **Finland** | **8.0** | **7.5x** | **12.8x** | **4.5%** | **9.1%** |
| Ahold Delhaize | Netherlands | 28.5 | 5.8x | 11.2x | 4.2% | 8.1% |
| Carrefour | France | 12.8 | 4.2x | 8.5x | 5.8% | 5.2% |
| Tesco | UK | 24.1 | 5.5x | 12.8x | 3.8% | 6.8% |
| Axfood | Sweden | 5.2 | 11.5x | 22.4x | 2.8% | 6.5% |
| ICA Gruppen | Sweden | 8.9 | 8.2x | 18.5x | 3.2% | 5.8% |
| Colruyt | Belgium | 4.8 | 6.5x | 15.2x | 2.5% | 5.0% |
| **Peer Average** | | **14.1** | **6.9x** | **14.8x** | **3.7%** | **6.2%** |

### Premium Justification

Kesko trades at 7.5x EV/EBITDA vs. 6.9x peer average. This premium is warranted by: (1) superior EBITDA margin of 9.1% vs. 6.2% peer average; (2) market leadership in all Finnish segments; (3) balance sheet strength at 1.1x Net Debt/EBITDA excl. leases vs. ~2x peers; (4) three distinct business lines reducing volatility; (5) 4.5% dividend yield with quarterly payments.

---

## Scenario Analysis

| Scenario | Probability | Implied Price | Upside | Key Assumptions |
|----------|-------------|---------------|--------|-----------------|
| **Bear** | 20% | EUR 16.00 | -20.5% | WACC 8.5%, TGR 1.5%, B&T downturn persists, grocery margin pressure |
| **Base** | 60% | EUR 24.00 | +19.3% | WACC 7.5%, TGR 2.0%, gradual recovery, stable grocery, M&A on track |
| **Bull** | 20% | EUR 32.00 | +59.0% | WACC 6.0%, TGR 2.5%, strong B&T rebound, market share gains |
| **Probability-Weighted** | 100% | **EUR 23.20** | **+15.3%** | |

---

## Valuation Range (Football Field)

| Methodology | Low | Mid | High |
|-------------|-----|-----|------|
| DCF (Perpetuity Growth) | 19.80 | 29.10 | 42.80 |
| DCF (Exit Multiple) | 17.80 | 25.90 | 32.40 |
| DCF Blended (50/50) | 18.80 | 27.50 | 37.60 |
| Comp EV/EBITDA | 14.80 | 21.40 | 28.50 |
| 52-Week Range | 17.72 | 19.96 | 22.20 |
| Analyst Consensus | 18.00 | 20.83 | 22.50 |

### Target Price Derivation

| Method | Weight | Implied Price | Contribution |
|--------|--------|---------------|-------------|
| DCF Blended (50/50 PG/EM) | 60% | EUR 27.50 | EUR 16.50 |
| Comp EV/EBITDA (7.5x) | 40% | EUR 18.75 | EUR 7.50 |
| **Blended Target** | **100%** | | **EUR 24.00** |

---

## CFI Methodology Compliance

This model strictly follows the CFI Financial Modeling Best Practices (2018 Case Championships) and the CFI × Macabacus Financial Modeling Guidelines:

| CFI Guideline | Implementation |
|---------------|----------------|
| Blue font for inputs | All hardcoded assumptions in blue (RGB 0,0,255) |
| Black font for formulas | All calculated cells in black (RGB 0,0,0) |
| Green font for cross-sheet links | All inter-sheet references in green (RGB 0,128,0) |
| Yellow fill for key assumptions | Growth rates, margins, WACC inputs highlighted |
| No currency symbols in numbers | Global marker: "All figures in EUR millions unless stated" |
| Brackets for negatives | Format: #,##0.0;(#,##0.0);"-" |
| Dashes for zeroes | Custom format renders zero as "-" |
| Units column | Column B dedicated to units (EUR M, %, x) |
| Consistent column structure | Same period = same column across all sheets |
| Freeze panes | Frozen at C5 on all data sheets |
| No circular references | Interest on average balances avoids circularity |
| Error checks | Zero formula errors across 212 formulas |

---

## Excel Workbook Structure (10 Sheets)

| Sheet | Tab Color | Purpose |
|-------|-----------|---------|
| Cover | Navy | Rating, target price, model overview, attribution |
| DCF_Assumptions | Gold | All input drivers (blue cells) with sources |
| FCF_Build | Blue | Revenue → EBITDA → EBIT → NOPAT → UFCF + discount factors |
| WACC | Orange | Full CAPM build + cost of debt + capital structure |
| Terminal_Value | Green | Gordon Growth + Exit Multiple + Blended (50/50) |
| Valuation_Bridge | Purple | EV → subtract debt/leases → add cash → equity value → price/share |
| Sensitivity | Red | Two color-coded matrices (WACC vs TGR, WACC vs Multiple) |
| Comparables | Cyan | 7 European retail peers with multiples + implied valuation |
| Scenarios | Gold | Bear/Base/Bull with probability weighting + detailed drivers |
| Football_Field | Green | Valuation range summary across all methodologies |

---

## Data Sources

| Source | Usage |
|--------|-------|
| Kesko FY2025 Financial Statements Release (5 Feb 2026) | Revenue, EBIT, cash, debt, segment data |
| Kesko Q3 2025 Interim Report (30 Oct 2025) | YTD performance, updated guidance |
| Kesko 2025 Annual Report (27 Feb 2026) | Detailed financial statements |
| Yahoo Finance (KESKOB.HE) | Share price, market cap, beta, 52-week range |
| Investing.com | Analyst consensus, EPS, dividend yield |
| Damodaran Online | Equity risk premium, country risk |
| Trading Economics | Finland 10Y government bond yield |
| CFI Best Practices (2018) | Model structure, formatting, methodology |
| CFI Financial Modeling Guidelines | Number formats, color coding, corkscrews, schedules |

---

## File Structure

```
kesko-dcf-valuation/
├── Kesko_DCF_Valuation_Model.xlsx    # Complete 10-sheet Excel model
├── README.md                          # This documentation
└── assets/
    └── (optional screenshots)
```

---

## Key Risks

| Risk | Impact | Probability |
|------|--------|-------------|
| Finnish grocery price war | Margin compression below 6% | Medium |
| Construction cycle extension | B&T revenue and margin pressure | Medium |
| Danish integration risk (Davidsen, Roslev) | Dilutive if synergies miss | Low |
| Interest rate sensitivity | Higher WACC, consumer pressure | Medium |
| Goodwill impairment (Norway) | Non-cash signal of weakness | Medium |
| FX exposure (NOK, SEK, PLN, DKK) | Translation risk on 40% intl revenue | High |

---

## Related Projects

- [Kesko Three-Statement Model](https://github.com/gq23401/kesko-financial-model) — Integrated IS / BS / CFS projections
- [Kesko Equity Research Report](https://github.com/gq23401/kesko-equity-research) — 12-page PDF valuation report

---

## About

This DCF valuation model was built as part of my equity research and financial modeling portfolio, demonstrating investment banking-grade valuation methodology applied to a Nordic retail conglomerate.

I am a CFA candidate with a B.Eng. in Software Engineering from Metropolia University of Applied Sciences, combining quantitative finance skills with expertise in machine learning and full-stack development.

*Model structure developed with AI assistance; assumptions, methodology, data sourcing, and validation performed independently.*

**GBENGA QUADRI CFA CANDIDATE**

**Contact:** [GitHub @gq23401](https://github.com/gq23401)

---

## License

This project is available for educational and portfolio demonstration purposes. Financial data sourced from publicly available company reports and financial data platforms.

---

*Built with precision. Designed for decisions.*
