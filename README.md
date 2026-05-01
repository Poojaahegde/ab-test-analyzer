# A/B Test Analyzer 🧪 — Statistical Significance Calculator for Product Managers

> **Stop guessing whether your experiment worked. Get statistically rigorous go/no-go decisions with confidence — in seconds.**
>
> [![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org) [![Streamlit](https://img.shields.io/badge/Streamlit-1.x-red.svg)](https://streamlit.io) [![SciPy](https://img.shields.io/badge/SciPy-Stats-blueviolet.svg)](https://scipy.org) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
>
> ---
>
> ## 🚀 Product Overview
>
> **The Problem:** A/B testing is a core PM skill — but most PMs either don't know the statistics behind their experiments, rely on dashboards that don't explain what the numbers mean, or make "ship it" decisions based on raw conversion rates without checking statistical significance. Bad A/B test interpretation leads to shipping regressions and rejecting real wins.
>
> **The Solution:** A/B Test Analyzer is a Streamlit tool that takes your experiment results (control and variant counts), runs the correct statistical test (two-proportion z-test), computes p-value, confidence intervals, relative lift, and minimum detectable effect — and outputs a **PM-readable go/no-go verdict with business impact framing**.
>
> **The Impact:**
> - ✅ Gives a clear **go / no-go / extend experiment** decision with reasoning
> - - 📊 Computes **statistical significance, confidence intervals, and effect size** automatically
>   - - 📐 Calculates **minimum sample size required** before running experiments
>     - - 💼 Frames results in **business language** — not just p-values
>      
>       - ---
>
> ## 🎯 Why This Matters (Product Perspective)
>
> PMs who understand A/B test statistics make better product decisions and have more credibility with engineering and data science partners. This tool demonstrates that I can interpret experiments correctly — distinguishing statistical significance from practical significance, understanding power calculations, and communicating results in business terms. The built-in go/no-go verdict is the feature that matters most: it closes the gap between raw statistics and product action.
>
> ---
>
> ## 🧠 Statistical Explanation
>
> | Concept | What It Means | Why PMs Need It |
> |---|---|---|
> | **p-value** | Probability of seeing this result (or more extreme) if there's no real difference | If p < 0.05, the result is unlikely to be random chance |
> | **Statistical Significance** | p < 0.05 (95% confidence level) | Standard threshold for shipping decisions |
> | **Confidence Interval** | Range where the true effect likely falls (e.g., +2.1% to +4.7%) | Shows the uncertainty in your estimate — not just the point estimate |
> | **Relative Lift** | % improvement of variant over control (e.g., +12.4%) | Business-meaningful framing of the effect size |
> | **Minimum Sample Size** | How many users needed per variant to detect a given effect | Pre-experiment planning to avoid underpowered tests |
> | **Statistical Power** | Probability of detecting a real effect when it exists (target: 80%) | Avoids false negatives — "no significant result" ≠ "no effect" |
>
> **Test Used:** Two-proportion z-test (for conversion rate experiments)
>
> **Formula:**
> ```
> z = (p1 - p2) / sqrt(p_pooled * (1 - p_pooled) * (1/n1 + 1/n2))
> p-value = 2 * (1 - Φ(|z|))  [two-tailed test]
> ```
>
> ---
>
> ## 🛠 Tech Stack
>
> | Layer | Technology |
> |---|---|
> | UI | Streamlit |
> | Statistical Tests | SciPy (stats.proportions_ztest, stats.norm) |
> | Data Processing | Pandas, NumPy |
> | Visualization | Matplotlib |
> | Language | Python 3.8+ |
>
> ---
>
> ## 📊 Sample Results
>
> **Experiment:** Redesigned onboarding flow (Variant B) vs. current flow (Control A)
>
> | Metric | Control A | Variant B |
> |---|---|---|
> | Users exposed | 5,000 | 5,000 |
> | Users converted | 1,050 | 1,231 |
> | Conversion rate | 21.0% | 24.6% |
> | Relative lift | — | +17.1% |
>
> **Statistical Results:**
> ```
> z-statistic:       4.23
> p-value:           0.0000234
> Confidence (95%):  [+2.3%, +5.9%]
> Statistical sig:   ✅ YES (p < 0.05)
> Practical sig:     ✅ YES (+3.6 pp lift, above 1 pp MDE threshold)
>
> VERDICT: 🚀 SHIP IT
> The variant shows a statistically significant +17.1% lift in conversion rate.
> At current traffic (10k users/week), this improvement represents an estimated
> +360 additional conversions per week.
>
> Business Impact: If weekly conversions → $50 LTV → +$18,000/week projected
> ```
>
> ---
>
> ## 📸 Demo Instructions
>
> ```bash
> # 1. Clone the repo
> git clone https://github.com/Poojaahegde/ab-test-analyzer.git
> cd ab-test-analyzer
>
> # 2. Install dependencies
> pip install -r requirements.txt
>
> # 3. Launch the app
> streamlit run app.py
> ```
>
> Open **http://localhost:8501** in your browser.
>
> **Inputs required:**
> - Control: number of users + number of conversions
> - - Variant: number of users + number of conversions
>   - - Significance level (default 0.05)
>     - - Minimum Detectable Effect (default 1%)
>      
>       - ---
>
> ## 🎯 Product Thinking Layer
>
> ### 👥 Target Users
> - **Product Managers** running conversion rate experiments (onboarding, checkout, feature adoption)
> - - **Growth Engineers** needing quick statistical checks on experiment results
>   - - **APMs** learning how to correctly interpret A/B test data
>     - - **Data-skeptical stakeholders** who need clear, jargon-free experiment verdicts
>      
>       - ### 😣 Pain Points Solved
>       - 1. **Misinterpreting raw rates** — PMs look at 21% vs 24.6% and say "it worked!" without checking if it's noise
>         2. 2. **Underpowered experiments** — teams call tests early before reaching statistical significance
>            3. 3. **p-value confusion** — "p = 0.03 means there's a 97% chance the variant is better" (this is wrong — tool explains correctly)
>               4. 4. **No business framing** — statistics without impact estimates don't drive decisions
>                 
>                  5. ### 🧩 Key Product Decisions Made
>                  6. - **Two-proportion z-test as default:** Most PM experiments test conversion rates (binary outcomes) — this is the correct test for that scenario
>                     - - **Two-tailed test:** Conservative choice — tests for both positive and negative effects, avoiding directional bias
>                       - - **Verdict system (Go/No-Go/Extend):** PMs need a decision, not just a p-value — the tool makes the recommendation
>                         - - **Business impact projection:** Adds "what does this mean in revenue/conversions" framing that makes statistical results actionable for executives
>                           - - **Sample size calculator built-in:** Pre-experiment planning is as important as post-experiment analysis
>                            
>                             - ### 🗺 Future Roadmap
>                             - | Priority | Feature | Expected Impact |
>                             - |---|---|---|
>                             - | P0 | Sequential testing / peeking correction (mSPRT) | Prevent false positives from checking results too early |
>                             - | P0 | Multiple metric support (track 3-5 metrics simultaneously) | Holistic experiment evaluation |
>                             - | P1 | Bayesian A/B testing mode | Probability of improvement framing instead of p-values |
>                             - | P1 | CSV upload for raw experiment data | Skip manual entry for large experiments |
>                             - | P2 | Experiment duration calculator (traffic + MDE → days needed) | Better sprint planning for experiments |
>                             - | P2 | Novelty effect detector (performance curve over time) | Flag experiments driven by user curiosity, not real improvement |
>                             - | P3 | Multi-variant testing (A/B/C/D) | Support more complex experiments |
>                            
>                             - ---
>
> ## 📁 Project Structure
>
> ```
> ab-test-analyzer/
> ├── app.py               # Streamlit dashboard — inputs, calculations, results
> ├── stats.py             # Statistical test engine: z-test, CI, power, MDE
> ├── requirements.txt     # Python dependencies
> └── README.md            # This file
> ```
>
> ---
>
> ## 🔗 Related Projects in This Portfolio
> - [**Product Metrics Dashboard**](https://github.com/Poojaahegde/product-metrics-dashboard) — DAU, retention, and conversion tracker
> - - [**PriorityLens**](https://github.com/Poojaahegde/prioritylens) — AI feature prioritization engine
>   - - [**ScopeCreep**](https://github.com/Poojaahegde/scopecreep) — Real-time scope drift detector
>    
>     - ---
>
> *Built as part of an AI PM portfolio — demonstrating that good product decisions require both statistical rigor and business judgment.*
