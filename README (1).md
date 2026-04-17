# Safety Stock & Production Planning Optimization

A multi-phase operations research project covering demand forecasting, scenario-based production optimization, and materials procurement planning for a three-part manufacturing environment.

---

## Overview

This project models a complete supply chain planning cycle — from raw historical shipment data through to optimized material purchase orders — for a manufacturer producing **Part 1**, **Part 2**, and **Part 3**. The analysis spans roughly three years of actuals (Aug 2023 – Mar 2026) and produces a 13-month forward-looking plan (Apr 2026 – Apr 2027) under low, average, and high demand scenarios.

---

## Methodology

### 1. Demand Forecasting

Three distinct forecasting approaches are developed and compared across parts:

**Part 3 — Rolling Average**
A 3-month rolling average is used as the base forecast. Prediction intervals are constructed using the empirical standard deviation of rolling-average errors (~±13,186 units for a ~95% interval).

**Part 1 — Regression on Part 3**
OLS regression establishes that Part 3 shipments are a statistically significant predictor of Part 1 demand (R² ≈ 51.7%, p < 0.0001). The fitted model is:

```
Part 1 = 33,843 + 0.774 × Part 3
```

Prediction bounds are derived from the regression's standard error (~4,408 units), yielding low/average/high forecast bands used as inputs to the production LP.

Additional regression specifications are explored — including month-number as a covariate and full monthly dummy variables — and found not to materially improve fit, confirming no strong seasonal pattern in Part 1 demand.

**Part 2 — Rolling Average with Outlier Context**
Part 2 exhibits high volatility (σ ≈ 1,969 units) and a notable spike in Jun'24 (8,174 units). Regression of Part 2 on Part 1 and Part 3 yields R² ≈ 2.3% (not significant), confirming Part 2 demand is largely independent. A 3-month rolling average is used for the forward forecast, converging to ~3,370 units/month.

---

### 2. Production Planning (Linear Programming)

A 13-period LP is formulated and solved under each demand scenario. Three separate optimization problems are solved, one per scenario.

**Decision Variables**
- `Production_{p,t}` — units of part *p* produced in period *t*

**Objective**
Minimize total production cost over the planning horizon, where per-unit costs vary by part and escalate over time (e.g., Part 1 increases from \$1.00 to \$1.50/unit starting Jan 2027).

**Constraints**
| Resource | Normal Capacity | High Scenario |
|---|---|---|
| Labor hours/month | 3,000 (15 workers × 200 hrs) | 3,400 (17 workers × 200 hrs) |
| Machine hours/month | 1,440 (3 machines × 480 hrs) | 1,725 (3 machines × 575 hrs) |

Per-unit resource requirements:

| Part | Labor hrs | Machine hrs |
|---|---|---|
| Part 1 | 0.010 | 0.005 |
| Part 2 | 0.015 | 0.008 |
| Part 3 | 0.040 | 0.020 |

**Inventory Balance**
Starting inventory (Part 1: 40,000; Part 2: 2,000; Part 3: 36,000) is tracked period by period. Holding costs apply: \$0.02/unit for Part 1, \$0.03 for Part 2, \$0.04 for Part 3.

**Optimal Policy (all scenarios)**
The solver recommends a "build-ahead" strategy: concentrate production in Dec 2026 to take advantage of lower per-unit costs before the Jan 2027 price increase, then draw down inventory through early 2027. Total 13-month costs:

| Scenario | Total Production Cost |
|---|---|
| Low | ~\$1.62M |
| Average | ~\$2.51M |
| High | ~\$4.65M |

---

### 3. Bill of Materials (BOM) Explosion

Each part's production plan is exploded into 8 raw material requirements using the following BOMs:

| Material | Used In | Qty per Unit |
|---|---|---|
| Material 1 | Part 1, Part 2 | 1× each |
| Material 2 | Part 1, Part 2 | 1× each |
| Material 3 | Part 1 | 2× |
| Material 4 | Part 1 | 1× |
| Material 5 | Part 2, Part 3 | 2× each |
| Material 6 | Part 2, Part 3 | 2×, 5× |
| Material 7 | Part 3 | 3× |
| Material 8 | Part 3 | 1× |

---

### 4. Procurement Optimization

A separate LP is solved per scenario to determine optimal monthly purchase orders for each of the 8 materials, balancing procurement cost, inventory holding cost, lead times, and maximum order quantities.

All three scenarios share the same procurement constraints, ensuring a fair apples-to-apples comparison of ordering strategies across demand levels.

**Key constraints per material:**

| Material | Lead Time (months) | Max Order/Month | Holding Cost |
|---|---|---|---|
| Material 1 | 2 | 180K | 1.0% |
| Material 2 | 3 | 150K | 3.0% |
| Material 3 | 1 | 315K | 5.0% |
| Material 4 | 1 | 215K | 1.1% |
| Material 5 | 1 | 203K | 1.3% |
| Material 6 | 4 | 428K | 2.1% |
| Material 7 | 2 | 245K | 3.1% |
| Material 8 | 5 | 221K | 3.4% |

Material unit costs vary over time (e.g., Material 2 rises from \$0.30 to \$0.45 in Jan 2027), adding incentive to pre-build inventory before the price change. Total procurement costs by scenario:

| Scenario | Total Procurement Cost |
|---|---|
| Low | ~\$471K |
| Average | ~\$923K |
| High | ~\$1.44M |

---

## Workbook Structure

| Sheet | Contents |
|---|---|
| `Past Ship` | Historical and forecast shipments for all three parts |
| `Data Exploration` | Log transforms, normalization, and descriptive statistics |
| `Regress_Part1_Part3` | Primary regression: Part 1 ~ Part 3 |
| `Part1_Part3_Month` | Regression with month number as additional covariate |
| `Part1_Part3_dummies` | Regression with monthly dummy variables |
| `Part1_Part2_Part3` | Multiple regression: Part 1 ~ Part 2 + Part 3 |
| `Regress_Part2` | Regression: Part 2 ~ Part 1 + Part 3 |
| `Regress_Part2_dummies` | Part 2 regression with monthly dummy variables |
| `Sheet1 (Rolling Average)` | 2- and 3-month rolling averages for all parts |
| `Sheet1 (Dummies)` | Monthly dummy variable encoding |
| `Month Numbers` | Month-to-number lookup table |
| `Forecast_Part1` | Part 1 forecast with low/average/high confidence bands |
| `Forecast_Part2` | Part 2 rolling average forecast with prediction intervals |
| `Forecast_Part3` | Part 3 rolling average forecast with prediction intervals |
| `Sheet4` | Blank LP template (no production assigned) |
| `Low_12month` | Production LP solution — low demand scenario |
| `Average_12month` | Production LP solution — average demand scenario |
| `High_12month` | Production LP solution — high demand scenario |
| `Production Comparison` | Side-by-side production decisions across all scenarios |
| `Inventory Comparison` | Side-by-side inventory levels across all scenarios |
| `Production Cost Comparison` | Monthly cost comparison across scenarios |
| `BOMs+low_forecast` | BOM explosion for low scenario production plan |
| `BOMs+average_forecast` | BOM explosion for average scenario production plan |
| `BOMs+high_forecast` | BOM explosion for high scenario production plan |
| `BOMs+opt_order_low` | Optimal procurement orders — low scenario |
| `BOMs+opt_order_average` | Optimal procurement orders — average scenario |
| `BOMs+opt_order_high` | Optimal procurement orders — high scenario |

---

## Key Findings

- **Part 1 and Part 3 are strongly correlated.** About 52% of Part 1 demand variance is explained by Part 3 alone, making Part 3 a useful leading indicator for production planning.
- **Part 2 demand is highly erratic** and not predictable from other parts. The Jun'24 spike (8,174 units vs. a ~1,500 baseline) appears to be an outlier. A simple rolling average is the most defensible forecasting approach.
- **The optimal production strategy is scenario-robust in structure**: in all three scenarios, the solver front-loads production into a Dec 2026 batch to exploit pre-escalation pricing, then runs down inventory through Q1 2027.
- **Material 6 and Material 8 are procurement bottlenecks**: long lead times (4 and 5 months respectively) require orders to be placed far in advance, and their holding costs drive meaningful inventory spend under high-demand scenarios.

---

## Tools & Techniques

- Microsoft Excel (Solver add-in for LP optimization)
- Ordinary Least Squares (OLS) regression via Excel Data Analysis ToolPak
- 3-month rolling average forecasting
- Prediction interval construction from residual standard deviation
- Bill of Materials explosion
- Multi-period linear programming (production and procurement)
- Scenario analysis (Low / Average / High demand)
