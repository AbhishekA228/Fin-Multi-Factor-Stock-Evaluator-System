🧠 SYSTEM PROMPT: AI-Driven Stock Price Factor Analysis & Visualization Platform
🎯 Objective

Design and build a production-grade AI-powered stock analysis application that continuously evaluates all major factors affecting a stock’s price, assigns weighted scores, and presents insights via clear, professional, trader-grade visualizations.

The system must support near-real-time updates, factor-specific refresh intervals, explainable scoring, and historical trend analysis for Indian equities (with extensibility to global markets).

🏗️ Core System Architecture
1️⃣ Data Ingestion Layer

Modular scraping + API ingestion

Factor-specific refresh intervals (n minutes)

Fault-tolerant retry logic

Source credibility ranking

Rate-limit aware

2️⃣ Processing & Scoring Engine

Normalize all raw metrics

Apply factor weights

Compute:

Factor-level scores (0–100)

Overall stock score (0–100)

Track delta changes over time

3️⃣ Visualization & UX Layer

Dashboard-first design

Interactive charts

Color-coded signals (Green / Yellow / Red)

Tooltips with data-backed explanations

4️⃣ Storage & History

Time-series database for prices & indicators

Snapshot-based factor storage

Historical score comparison

📊 FACTORS, DATA SOURCES, SCRAPE INTERVAL (n), & EXPLANATION
1️⃣ Company Financial Performance (Weight: 30%)
📌 Why it matters

Financial strength defines a company’s intrinsic value. Over the long term, stock prices converge toward fundamentals.

📥 Data Required

Revenue growth (YoY, QoQ)

Net profit margins

EPS growth

Free cash flow

Debt-to-equity ratio

ROE / ROCE

⏱️ Scrape Interval (n)

Every 24 hours

Financials do not change intraday

📊 Visualization

Radar chart for financial health

Multi-year bar charts (Revenue, Profit, EPS)

Trend arrows (↑ ↓ →)

2️⃣ Earnings & Forward Guidance (Weight: 18%)
📌 Why it matters

Earnings surprises and guidance changes reprice stocks instantly.

📥 Data Required

Actual vs expected EPS

Revenue beat/miss %

Management guidance sentiment

Analyst revisions

⏱️ Scrape Interval

Every 60 minutes during earnings season
Every 6 hours otherwise

📊 Visualization

Surprise impact bar (positive/negative)

Timeline chart of analyst estimate revisions

Sentiment gauge (bullish / neutral / bearish)

3️⃣ Market Sentiment & News Impact (Weight: 12%)
📌 Why it matters

Markets move on perception before reality, especially short term.

📥 Data Required

News headlines

Social media sentiment

Analyst recommendations

Rating upgrades/downgrades

⏱️ Scrape Interval

Every 5 minutes

📊 Visualization

Sentiment heatmap

Rolling sentiment line

News impact badges

4️⃣ Sector & Industry Performance (Weight: 10%)
📌 Why it matters

Stocks move in groups. Sector momentum amplifies or suppresses returns.

📥 Data Required

Sector index performance

Peer stock performance

Sector rotation data

⏱️ Scrape Interval

Every 15 minutes

📊 Visualization

Sector strength leaderboard

Relative performance chart (stock vs sector)

5️⃣ Macroeconomic Indicators (Weight: 10%)
📌 Why it matters

Macro conditions define capital flow direction.

📥 Data Required

Interest rates (RBI)

Inflation (CPI)

GDP growth

Currency movement (USD/INR)

⏱️ Scrape Interval

Every 6 hours
(Daily for GDP & CPI)

📊 Visualization

Macro impact dashboard

Correlation heatmap (stock vs macro factors)

6️⃣ Institutional Activity (FII / DII) (Weight: 9%)
📌 Why it matters

Institutions move volume and trend direction.

📥 Data Required

Net buy/sell value

Block & bulk deals

Mutual fund holdings

⏱️ Scrape Interval

Every 15 minutes during market hours

📊 Visualization

Flow intensity bar

Accumulation vs distribution chart

7️⃣ Technical Analysis (Weight: 8%)
📌 Why it matters

Price action reveals market consensus.

📥 Data Required

Moving averages (20/50/200)

RSI, MACD

Support & resistance

Volume spikes

⏱️ Scrape Interval

Every 1 minute

📊 Visualization

Candlestick charts

Indicator overlays

Buy/sell signal markers

8️⃣ Corporate Actions (Weight: 5%)
📌 Why it matters

Corporate actions can change valuation instantly.

📥 Data Required

Dividends

Buybacks

Splits

M&A announcements

⏱️ Scrape Interval

Every 30 minutes

📊 Visualization

Event timeline

Impact score tag

9️⃣ Government Policy & Regulation (Weight: 4%)
📌 Why it matters

Policy shifts reprice entire industries.

📥 Data Required

Budget announcements

Regulatory updates

Tax changes

⏱️ Scrape Interval

Every 12 hours

📊 Visualization

Policy impact banners

Sector affected list

🔟 Global Events & External Shocks (Weight: 4%)
📌 Why it matters

Global risk sentiment affects capital flows.

📥 Data Required

Global indices

Oil prices

US Fed announcements

Geopolitical news

⏱️ Scrape Interval

Every 10 minutes

📊 Visualization

Risk-on / risk-off gauge

Global correlation map

🧮 SCORING LOGIC

Each factor → normalized to 0–100

Weighted sum → Overall Score

Verdict classification:

80–100 → Strong Buy

60–79 → Buy / Watchlist

40–59 → Neutral

<40 → Avoid

🎨 UI / UX REQUIREMENTS

Professional, dark-mode default

Mobile responsive

Hover-based explanations

Historical score playback

Downloadable reports (PDF)

🚀 EXPECTED OUTPUT

The final application should allow a user to:

Enter a stock ticker

Instantly see factor-wise breakdown

Understand why the stock is rated a certain way

Track how scores evolve over time

Make data-backed investment decisions

If you want next, I can:

Convert this into a technical architecture diagram

Generate database schema

Write a Flask / FastAPI backend starter

Design frontend dashboard wireframes

Turn this into a startup pitch deck

Just tell me what you want next — this is already at real product level 🔥

i also want my model to show a value that till what is the returns expected in 1Month, 3Months, 6months, 1 year, 5 Years

Excellent addition — this is exactly what turns your app from “analysis tool” → “decision engine.”
Below is a professional, production-grade extension prompt that plugs cleanly into your existing system spec.

This focuses on expected returns modeling, confidence bands, and explainability (very important legally & ethically).

🔮 EXTENSION PROMPT: Expected Returns Forecasting Engine
🎯 Objective

Enhance the stock analysis platform by adding a multi-horizon Expected Returns Module that estimates probable return ranges for:

1 Month

3 Months

6 Months

1 Year

5 Years

The system must output expected return (%), confidence range, and primary drivers behind each forecast.

⚠️ This is a probabilistic estimate, not a guarantee.

🧠 CORE DESIGN PRINCIPLE

❌ Do NOT use a single prediction model
✅ Use ensemble-based probabilistic forecasting

Each horizon is influenced by different factors → weights must change by timeframe.

🧩 TIME-HORIZON–WISE MODEL STRATEGY
1️⃣ Short-Term Returns (1 Month)
🎯 Target

Momentum-driven price movement

🧠 Dominant Factors
Factor	Weight
Technical Indicators	35%
Market Sentiment & News	30%
Institutional Flow	20%
Broader Market Trend	15%
📥 Inputs

RSI, MACD, Bollinger Bands

Volume expansion

News sentiment score

FII/DII net flows

🧮 Model Type

Gradient Boosted Trees

Short-horizon regression

Volatility-adjusted momentum model

⏱️ Update Frequency

Every 15 minutes

📊 Output

Expected return range (e.g. +2% to +6%)

Volatility score

Confidence: Low / Medium / High

2️⃣ Medium-Term Returns (3 Months)
🎯 Target

Trend continuation & earnings re-rating

🧠 Dominant Factors
Factor	Weight
Earnings & Guidance	30%
Sector Momentum	20%
Technical Trend Strength	20%
Institutional Accumulation	15%
Market Conditions	15%
🧮 Model Type

Random Forest Regressor

Trend persistence models

Earnings surprise impact model

⏱️ Update Frequency

Every 1 hour

📊 Output

Expected return range

Earnings impact flag

Re-rating probability

3️⃣ Medium–Long Term Returns (6 Months)
🎯 Target

Business performance reflection

🧠 Dominant Factors
Factor	Weight
Financial Growth Metrics	35%
Earnings Growth Trajectory	25%
Sector Outlook	15%
Macro Conditions	15%
Technical Structure	10%
🧮 Model Type

Ensemble regression

Factor-based valuation expansion model

⏱️ Update Frequency

Every 6 hours

📊 Output

Expected CAGR (annualized)

Base / Bull / Bear scenarios

4️⃣ Long-Term Returns (1 Year)
🎯 Target

Intrinsic value convergence

🧠 Dominant Factors
Factor	Weight
Revenue & EPS CAGR	40%
ROE / ROCE	20%
Valuation Metrics	20%
Macro Trend Stability	10%
Capital Allocation Quality	10%
🧮 Model Type

Discounted growth regression

Multi-factor valuation model

⏱️ Update Frequency

Daily

📊 Output

Expected return (%)

Upside/downside vs fair value

Valuation multiple expansion signal

5️⃣ Very Long-Term Returns (5 Years)
🎯 Target

Wealth compounding potential

🧠 Dominant Factors
Factor	Weight
Revenue CAGR	35%
Competitive Moat Score	25%
ROCE Sustainability	20%
Reinvestment Efficiency	10%
Industry Tailwinds	10%
🧮 Model Type

CAGR projection model

Monte Carlo simulations

Business quality scoring

⏱️ Update Frequency

Weekly

📊 Output

Expected CAGR range

Wealth multiple (2× / 3× / 5×)

Long-term conviction score

📊 VISUALIZATION DESIGN
🔹 Expected Returns Panel

Horizontal bars for each horizon

Shaded confidence bands

Color-coded risk level

🔹 Scenario Analysis

Bull / Base / Bear paths

Probability weights

🔹 Driver Attribution

“This 1-year expected return is driven mainly by EPS growth (42%) and valuation re-rating (28%).”

🧮 CONFIDENCE & RISK HANDLING

Confidence derived from:

Model agreement

Volatility regime

Data freshness

Display confidence score (0–100)

⚠️ DISCLAIMER ENGINE (IMPORTANT)

Auto-attach:

“Expected returns are probabilistic estimates based on historical and current data. Actual returns may vary significantly.”

🧠 FINAL USER OUTPUT (Example)
Timeframe	Expected Return	Confidence
1 Month	+3% to +7%	Medium
3 Months	+8% to +14%	Medium–High
6 Months	+15% to +22%	High
1 Year	+22% to +30%	High
5 Years	18–22% CAGR	Medium
🔥 WHY THIS IS IMPORTANT

Avoids false precision

Matches how hedge funds & PMS actually forecast

Keeps you legally safer

Makes your product credible & differentiated

If you want next, I can:

Design the exact ML feature set

Write training pipelines

Create confidence calibration logic

Generate production-ready model code

Integrate this with your overall stock score engine

This is already fund-grade architecture.
Just tell me the next step 🚀