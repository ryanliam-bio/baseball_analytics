---
title: "2026 Preseason Bayesian Projection Model"
summary: "Extending the 2025 Bayesian MCMC model into a full preseason projection system: posterior-as-prior updating, PECOTA integration with continuity-weighted adjustments, GS-proportional rotation sampling, and full-season simulation."
tags:
  - R
  - Stan
  - Bayesian Modeling
  - PECOTA
categories:
  - Projections and Modeling
date: "2026-03-25"
share: false
profile: false
math: true
weight: 3
image:
  filename: "win_projections.png"
  caption: ""
  focal_point: "Smart"
  preview_only: false
---

---

### Overview

This project extends the [2025 Bayesian Scoring Model](https://ryanliam-bio.github.io/baseball_analytics/projects/bayesian-mcmc/) into a full preseason projection system for the 2026 MLB season. Rather than treating team strength as unknown and fitting from scratch as we did previously, the 2025 Stan posterior is used directly as an informative prior, encoding what was learned from last year's fit before layering in off-season roster adjustments with projections from PECOTA.

The pipeline connects four components:

1. **Posterior-as-prior**: Shrink 2025 Stan posterior toward the league mean, building a foundation from last year's analysis while acknowledging year-to-year regression
2. **PECOTA adjustment**: Blend in projected offensive and pitching quality, weighted by how much a roster has actually changed
3. **Season simulation**: Draw team strength samples and simulate all 2,430 games with game-specific starter assignment
4. **Evaluation**: Calibrate hyperparameters on 2023–2025 (each season projected from the prior year's posterior); evaluate against null baseline on MAE, RMSE, Spearman rank correlation, and prediction interval coverage

---

### Key Results

**How it held up.** These projections were built from 2025 data and the March 20 PECOTA snapshot only, and published in early April. Against the final 2026 standings they finished with an MAE of **6.71 wins** (RMSE 7.74, Spearman 0.67), compared with 8.27 for preseason market win totals (as of March 24), 7.26 for regressed 2025 win totals, and 8.50 for 81 wins across the board. 25 of 30 teams finished inside their 80% interval. One season is a small sample, so I'd call that encouraging rather than conclusive: the paired bootstrap 95% interval on the gap to the market runs from 0.3 to 2.8 wins in the model's favor.

**PHI, MIL, and LAD lead the 2026 projections** at 89–93 wins. NYY and TOR headline the AL at 88 wins each, while the AL Central projects tightly between 76–83 wins. Full division tables are [below](#2026-projected-win-totals).

**Backtest accuracy** (2023–2025, 90 team-seasons; the hyperparameters were tuned on these same three seasons, so treat these as in-sample):
- **MAE: 7.51 wins** — a 19.4% improvement over the 81-win null baseline (MAE 9.32)
- **80% interval coverage: 81.1%** against the expected 80%
- Largest misses are teams that both significantly changed their pythagorean win % YoY and over/underperformed that expectation (BAL 2023: +25 wins vs projected; CHW 2024: −28 wins)

**Methodology in plain English**: The model starts from what it learned watching every 2025 game, i.e. how well each team attacked and prevent runs across four run-event types, and how each pitcher performed; then shrinks those estimates toward the league mean to account for year-to-year regression. PECOTA projections for 2026 rosters are blended in, with more weight given to teams that changed their roster substantially. Starters are sampled game-by-game in proportion to their projected starts rather than assuming a fixed rotation, and a separate reliever adjustment updates each team's bullpen prior from 2025 rather than carrying it forward unchanged. The full 2,430-game schedule is then simulated 1,000 times to generate win total distributions.

*For the gory technical details (likelihood specification, prior math, and calibration grid) continue reading below.*

---

### Prior Construction

The 2025 Stan posterior provides team attack (`att_run_r`), defense (`def_run_r`), pitcher ability, bullpen effects, and park factors across four run-event types. Each parameter is shrunk toward zero before the PECOTA layer is applied:

$$\mu_{\text{prior}} = s \cdot \mu_{\text{posterior}}, \quad \sigma_{\text{prior}} = \sqrt{\sigma_{\text{posterior}}^2 + (1-s)^2 \cdot 0.04}$$

where $s$ is the shrinkage factor (calibrated to $s = 0.8$). This inflates uncertainty for teams whose 2025 performance may not carry forward, while retaining the directional signal.

---

### Offensive Adjustment

PECOTA projects each hitter's PA and wOBA for 2026. The team-level offensive signal is computed as a log-rate adjustment relative to the 2025 league average runs-per-team baseline:

$$\delta_{\text{off}} = \log\!\left(\bar{R}_{2025} + \sum_i \text{PA}_i \cdot \frac{\text{wOBA}_i - \bar{\text{wOBA}}}{\text{wOBA\_scale}}\right) - \log(\bar{R}_{2025})$$

This measures offensive quality as a rate departure from the prior year's empirical baseline, avoiding the need for per-player historical comparisons.

#### Roster Continuity Weighting

One of the major design questions was how much weight the PECOTA signal should receive versus the 2025 posterior. For a team that returns 90% of its lineup, the posterior already encodes most of what matters and PECOTA adds limited incremental information. For a team that turned over half its roster, PECOTA should be the primary signal. The exact balance is more art than science at this point, but I settled comfortably on the formula below after playing with a few different weighting structures.

Let $c$ be the fraction of projected 2026 PA contributed by players who were on the same team in 2025 (roster continuity). Then:

$$w_{\text{attack}} = 0.15 + 0.85 \cdot (1 - c)$$

At $c = 1.0$ (fully returning roster), PECOTA receives 15% weight- allowing a small correction for regression and projected development. At $c = 0.0$ (entirely new roster), PECOTA receives 100% weight as the posterior carries no information about this lineup. Historical continuity data (2021–2025) shows that MLB teams typically fall between $c = 0.50$ and $c = 0.87$, placing most teams in the 0.22–0.56 PECOTA weight range.

---

### Pitching Adjustment

Perhaps the most notable upgrade over our 2025 model is the explicit separation of team run prevention between starters and relief pitchers. The Stan model jointly estimates three distinct run-prevention parameters: `pitcher_ability` (individual starter quality), `bullpen_effect` (team reliever quality), and `def_run` (residual fielding and park effects after both pitching components are controlled). Each receives a separate PECOTA signal routed to the parameter it actually represents.

**Individual starter priors**: For pitchers with a 2025 posterior estimate, the Stan posterior mean is shrunk toward zero and overlaid with PECOTA DRA− where available. For new pitchers with no 2025 data, a K-BB% adjusted prior is derived from PECOTA projections. Pitchers with fewer than 5 projected starts are excluded from the starter pool.

**Bullpen adjustment**: Reliever quality is updated using a reliever-only (gs < 5) IP-weighted DRA− signal applied directly to the `bullpen_effect` prior:

$$\delta_{\text{bp}} = \log\!\left(\frac{\text{DRA}^-_{\text{RP,proj}}}{100}\right)$$

This was absent in earlier model versions, leaving bullpen priors anchored entirely to 2025 posteriors with no projection update.

**Fielding residual**: `def_run` receives a small PECOTA DRA− signal (weight = 0.10) as a weak regularizer, but is primarily governed by the shrunk 2025 posterior. Because `def_run` represents what remains of run prevention *after* individual SP and bullpen effects are extracted, applying heavy team-total DRA− to this parameter would double-count pitcher quality already captured elsewhere.

---

### Season Simulation

The preseason posterior is constructed by sampling from the prior distributions:

$$\text{att}_r^{(d)}, \text{def}_r^{(d)} \sim \mathcal{N}(\mu_r, \sigma_r), \quad d = 1, \ldots, 4000$$

Each sample is row-centered to enforce the sum-to-zero constraint from the Stan model's transformed parameters block. Individual game win probabilities are simulated using the same attack/defense Negative Binomial / Poisson structure as the 2025 model.

#### GS-Proportional Rotation Sampling

A key improvement over naive team-average pitcher assignment is game-specific starter sampling. Each team's rotation is represented as a pool of eligible starters, where each pitcher's sampling probability is proportional to their PECOTA projected games started:

$$P(\text{pitcher } p \text{ starts game } g) = \frac{\text{GS}_p}{\sum_{p' \in \text{team}} \text{GS}_{p'}}$$

This naturally handles 6-man rotations (the 6th starter accumulates their projected share of games) and injury-risk aces (a pitcher projected for 22 GS rather than 30 due to injury risk starts ~22/162 of games, not 1/5). All starter assignments are pre-sampled as an $N_{\text{sim}} \times N_{\text{games}}$ integer matrix before the simulation loop for efficiency.

For individual game queries, actual MLBAM pitcher IDs can be supplied directly to `simulate_game()`, bypassing the rotation sampling.

---

### 2026 Projected Win Totals

The model simulates the full 2,430-game schedule 1,000 times, drawing a fresh posterior sample each iteration.

![2026 Win Projections](win_totals_CI.png)
*Projected 2026 win totals with 80% CI.*

> **Note on mean-reversion:** Strong 2025 teams are pulled toward the mean by design; teams that heavily upgraded their rosters may appear conservative. The in-season update pipeline is the intended correction mechanism as 2026 results accumulate.

**American League**

<div style="overflow-x:auto; margin-bottom:1.2rem">
<table style="border-collapse:collapse; font-size:0.95em">
<thead>
  <tr>
    <th colspan="2" style="text-align:center; padding:6px 14px; border:1px solid #555">AL East</th>
    <th style="width:20px; border:none; background:transparent"></th>
    <th colspan="2" style="text-align:center; padding:6px 14px; border:1px solid #555">AL Central</th>
    <th style="width:20px; border:none; background:transparent"></th>
    <th colspan="2" style="text-align:center; padding:6px 14px; border:1px solid #555">AL West</th>
  </tr>
  <tr>
    <th style="padding:4px 14px; border:1px solid #555">Team</th>
    <th style="padding:4px 14px; border:1px solid #555">Proj W</th>
    <th style="border:none; background:transparent"></th>
    <th style="padding:4px 14px; border:1px solid #555">Team</th>
    <th style="padding:4px 14px; border:1px solid #555">Proj W</th>
    <th style="border:none; background:transparent"></th>
    <th style="padding:4px 14px; border:1px solid #555">Team</th>
    <th style="padding:4px 14px; border:1px solid #555">Proj W</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">NYY</td>
    <td style="padding:4px 14px; border:1px solid #444">88.2</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">DET</td>
    <td style="padding:4px 14px; border:1px solid #444">83.2</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">TEX</td>
    <td style="padding:4px 14px; border:1px solid #444">83.3</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">TOR</td>
    <td style="padding:4px 14px; border:1px solid #444">87.7</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">KCR</td>
    <td style="padding:4px 14px; border:1px solid #444">81.8</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">HOU</td>
    <td style="padding:4px 14px; border:1px solid #444">82.6</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">BOS</td>
    <td style="padding:4px 14px; border:1px solid #444">85.3</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">CLE</td>
    <td style="padding:4px 14px; border:1px solid #444">78.4</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">SEA</td>
    <td style="padding:4px 14px; border:1px solid #444">82.3</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">TBR</td>
    <td style="padding:4px 14px; border:1px solid #444">84.8</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">MIN</td>
    <td style="padding:4px 14px; border:1px solid #444">78.3</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">ATH</td>
    <td style="padding:4px 14px; border:1px solid #444">76.7</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">BAL</td>
    <td style="padding:4px 14px; border:1px solid #444">77.1</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">CHW</td>
    <td style="padding:4px 14px; border:1px solid #444">76.6</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">LAA</td>
    <td style="padding:4px 14px; border:1px solid #444">73.3</td>
  </tr>
</tbody>
</table>
</div>

**National League**

<div style="overflow-x:auto; margin-bottom:1.2rem">
<table style="border-collapse:collapse; font-size:0.95em">
<thead>
  <tr>
    <th colspan="2" style="text-align:center; padding:6px 14px; border:1px solid #555">NL East</th>
    <th style="width:20px; border:none; background:transparent"></th>
    <th colspan="2" style="text-align:center; padding:6px 14px; border:1px solid #555">NL Central</th>
    <th style="width:20px; border:none; background:transparent"></th>
    <th colspan="2" style="text-align:center; padding:6px 14px; border:1px solid #555">NL West</th>
  </tr>
  <tr>
    <th style="padding:4px 14px; border:1px solid #555">Team</th>
    <th style="padding:4px 14px; border:1px solid #555">Proj W</th>
    <th style="border:none; background:transparent"></th>
    <th style="padding:4px 14px; border:1px solid #555">Team</th>
    <th style="padding:4px 14px; border:1px solid #555">Proj W</th>
    <th style="border:none; background:transparent"></th>
    <th style="padding:4px 14px; border:1px solid #555">Team</th>
    <th style="padding:4px 14px; border:1px solid #555">Proj W</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">PHI</td>
    <td style="padding:4px 14px; border:1px solid #444">89.8</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">MIL</td>
    <td style="padding:4px 14px; border:1px solid #444">89.2</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">LAD</td>
    <td style="padding:4px 14px; border:1px solid #444">93.1</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">ATL</td>
    <td style="padding:4px 14px; border:1px solid #444">83.9</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">CHC</td>
    <td style="padding:4px 14px; border:1px solid #444">86.1</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">SDP</td>
    <td style="padding:4px 14px; border:1px solid #444">87.0</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">NYM</td>
    <td style="padding:4px 14px; border:1px solid #444">83.6</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">CIN</td>
    <td style="padding:4px 14px; border:1px solid #444">82.2</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">SFG</td>
    <td style="padding:4px 14px; border:1px solid #444">78.1</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">MIA</td>
    <td style="padding:4px 14px; border:1px solid #444">74.9</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">PIT</td>
    <td style="padding:4px 14px; border:1px solid #444">78.8</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">ARI</td>
    <td style="padding:4px 14px; border:1px solid #444">77.9</td>
  </tr>
  <tr>
    <td style="padding:4px 14px; border:1px solid #444">WSN</td>
    <td style="padding:4px 14px; border:1px solid #444">70.7</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">STL</td>
    <td style="padding:4px 14px; border:1px solid #444">73.3</td>
    <td style="border:none"></td>
    <td style="padding:4px 14px; border:1px solid #444">COL</td>
    <td style="padding:4px 14px; border:1px solid #444">62.8</td>
  </tr>
</tbody>
</table>
</div>

![Team Strength](team_strength.png)
*Preseason posterior distributions of overall team strength (attack − defense) across all run types, ordered by posterior mean.*

---

### Model Evaluation

Hyperparameters were calibrated using a grid search across 3 seasons (2023, 2024, 2025), where each season was projected from the previous year's Stan posterior, so there's no forward leakage in the priors. The same three seasons were used both to pick the hyperparameters and to score them, though, so the numbers below are in-sample; the 2026 results at the top are the first true out-of-sample test. The grid was scored on mean Pythagorean RMSE and on MAE (the two agreed; see the caveats below). One more caveat: the grid tuned a single attack weight (0.10), while the published projections used the continuity-weighted attack blend described above, so the backtested configuration and the published one aren't identical.

**Optimal hyperparameters:** shrinkage = 0.80, attack_weight = 0.10, defense_weight = 0.10, bullpen_weight = 0.35, pitcher_mean_weight = 0.50

#### Pooled Backtest Performance (2023–2025, 90 team-seasons, in-sample)

|                  | RMSE      | MAE       | Spearman ρ | Pearson r |
|------------------|-----------|-----------|------------|-----------|
| Null (81 wins)   | 12.23 wins | 9.32 wins | —          | —         |
| Model            | 9.57 wins  | 7.51 wins | 0.548      | 0.627     |

**21.7% RMSE improvement over the null baseline.** Model bias is +0.16 wins, effectively zero systematic over- or under-projection.

**Prediction interval coverage:**
- 80% interval (q10–q90): 73/90 team-seasons = **81.1%** (expected 80%) | in-sample; 25/30 in 2026
- 50% interval (q25–q75): 49/90 team-seasons = **54.4%** (expected 50%) | within the ±8pp margin at n=90

#### Calibration Curve

| Predicted bucket | n  | Mean predicted | Mean actual | Bias  |
|------------------|----|----------------|-------------|-------|
| <70              | 3  | 65.5           | 57.3        | +8.2  |
| 70–73            | 11 | 71.0           | 71.0        |  0.0  |
| 74–77            | 11 | 75.4           | 70.4        | +5.0  |
| 78–81            | 19 | 79.5           | 81.9        | −2.4  |
| 82–85            | 16 | 83.5           | 88.5        | −5.0  |
| 86–89            | 20 | 86.5           | 84.2        | +2.3  |
| 90–93            | 8  | 91.2           | 90.4        | +0.8  |
| 94+              | 2  | 95.1           | 91.0        | +4.1  |

The 82–85 bucket shows mild negative bias (−5 wins) as the flip side of our 74-77 bucket's +5 win positive bias, which is largely expected with our posterior shrinkage compressing slightly above- and below- average teams toward the mean. The <70 and 94+ buckets contain only 3 and 2 team-seasons respectively, not enough for calibration inference.

As previously mentioned, the largest individual misses across all three calibration years were dramatic organizational turnarounds who simultaneously beat expectations, good or bad: BAL 2023 (projected 76, actual 101), CHW 2024 (projected 69, actual 41), ATH 2023 (projected 73, actual 50). These are largely systematic unknowns- collective breakout or collapse years driven by development, injury, or organizational factors invisible at Opening Day.

#### Important Caveats on Evaluation

With only 3 calibration years (90 team-seasons), conclusions carry meaningful uncertainty:

- **MAE / Spearman**: Reliable for detecting differences larger than ~0.5 wins or ~0.05 in ρ
- **Calibration curve**: ~15 data points per win bucket; directionally informative, not statistically definitive
- **Coverage**: 90 binary outcomes; 95% CI on coverage proportion is approximately ±8 percentage points
- **Year effects**: The 2023 pitch clock and shift ban introduced a structural break; the model cannot separate this from genuine prediction error
- A minimum of 10 seasons would be needed to make strong calibration claims
- **MAE vs RMSE optimization**: The grid search was also run targeting MAE as an alternative loss function. The two targets produced identical optimal parameters, and at high-fidelity evaluation (500 simulations) win projections differed by less than 1 win for virtually every team. The final production model uses MAE-optimal parameters, but the choice of loss function is inconsequential given the available calibration data.

---

### Post-season audit and rebuild (October 2026)

Once the season wrapped I went back to review this whole pipeline with fresh eyes, where I found a team assignment bug, a grading approach whiff, and a familiar roadblock quietly spoiling my data.  

**Data.** First and foremost, Savant's 25k row export cap cut off about 3% of runs in the 2025 data this projection was built on, the same issue we hit with Bat Speed 2.0. This is now addressed with daily pulls that check against official final scores (we had done a similar check in 2025 but chalked it up to incomplete feeds). I also found that the model's offensive adjustment incorrectly credited hitters who changed teams over the offseason to their 2025 club, rather than their new one. The rebuild resolves this by grouping hitters by their PECOTA team.

**Model.** The original model passed raw per-game stats to Stan with no innings count, so a 1-inning opener incorrectly looked better than a 7-inning starter, extra innings inflated bullpen runs, and home offenses were indirectly penalized when the bottom of the 9th was skipped. v2 fixes all three by grading on an outs-recorded exposure offset, scoring regulation innings only (excluding ghost-runner extra innings from the team-strength fit), and splitting starter/bullpen baseline rates. Earlier versions also experimented with pitcher contact quality (xwOBA / xwOBAcon), but testing in the rebuild showed same-season xwOBA gave too much weight to batted ball variance and didn't help next-season prediction, so v2 dropped it and kept volume-regressed K-BB% and CSW% priors. CSW% is planned to be phased out in the 2027 revamp because it doesn't add much on top of K-BB%. Going forward, prior spreads are learned from the data rather than hard-coded, PECOTA is blended by uncertainty rather than fixed weights (small-sample players lean heavily on PECOTA while established vets keep more prior-year rating), and expected wins now come directly from each game's exact run-scoring probabilities instead of averaging random simulations.

**Validation.** Every season from 2022 to 2025 is projected from the previous season's posterior plus that spring's PECOTA, with each season held out in turn:

| | MAE (wins) | RMSE |
|---|---|---|
| Rebuilt model | 7.71 | 9.57 |
| Regressed prior-year Pythagorean wins | 8.30 | 10.3 |
| Regressed prior-year wins | 8.48 | 10.5 |
| 81 wins | 10.0 | 12.8 |

Against preseason market win totals (2023–2025 only) it's 7.45 vs 7.68, close enough to call it even.

**What did and didn't work.** The biggest takeaway of the audit was a tuning approach change. With only four seasons, which hyperparameter setting looks best flips from year to year depending on how spread out the standings ended up, so picking the single best one did worse on held-out seasons (8.14) than simply averaging across all of them (7.71).

**Intervals.** Evaluated out-of-sample, the uncalibrated intervals were too narrow (80% intervals covered 66% of held-out outcomes). Inflating the prior variances by a factor chosen on held-out seasons brings that to 79%.

**Where that leaves 2026.** The model rebuild was implemented after the season, so its 2026 number is a backtest, not a forecast: 7.44 wins MAE, behind the original's 6.71, with most of the gap coming from five teams (SEA, SDP, CHW, MIL, SFG). The original projections above stay as the published record, and the rebuild forms the foundation for 2027's extension.

---

### Final 2026 team ratings

Fitting the rebuilt model to all 2,429 games from 2026 (regulation innings only) gives a full-season estimate of each team's true strength, expressed in runs per 9 innings above or below a league-average team at a neutral park against an average opponent. Each net rating splits into four additive pieces (offense, starters, bullpen, team defense) and converts to an expected 162-game win pace (`Strength W`) via Pythagenpat.

![2026 Team Strength Posterior](team_strength_2026.png)
*Posterior distributions of full-season 2026 net team strength (1,000 joint posterior draws), ordered by posterior mean.*

![2026 Team Ratings by Component](team_ratings_components_2026.png)
*Full-season 2026 team ratings broken into offense, starters, bullpen, and team defense (runs per 9 innings vs. a league-average team at a neutral park; black lines on the net rating show 80% credible intervals).*

**What stood out.** Milwaukee (+0.78 runs/9), LAD (+0.68), and NYY (+0.65) finished on top while Colorado (−0.79), the Athletics (−0.70), and Cincinnati (−0.68) sat at the bottom. In this 2026-only fit, pitching did most of the separating across teams: starters (0.22 r/9 SD) and bullpens (0.19) spread out roughly 3–4× as wide as offense (0.065) and team defense (0.05). That ordering is a feature of this single-season model rather than a claim that offense didn't matter (see below), something we'll address for 2027. Gaps between actual wins and `Strength W` (such as LAA 62 vs. 76, ARI 86 vs. 76, or TBR 98 vs. 88) reflect a mix of sequencing luck, schedule, and mean shrinkage.

**Why the 2026 ratings track run differential less closely.** These ratings correlate with actual run differential at r = 0.90 in 2026, lower than the 0.96–0.975 range seen from 2021 to 2025. Two things combined here: team scoring was unusually bunched in 2026, so the model's separate per-play-type offense effects shrank offense roughly twice as hard as usual (making teams like CHC look muted on offense relative to their run differential). With offense compressed, the pitching inputs (K-BB% and CSW%) carried more of each team's net rating, and for a few clubs (PHI, CLE, ARI) those inputs disagreed sharply with runs allowed. Refitting without them brings the correlation back to 0.96, though closer agreement with single-season runs isn't necessarily proof the inputs were wrong. Letting offense share information across 1-, 2-, 3-, and 4-run plays is on the exploration list for the 2027 model.

<details>
<summary><strong>Full 30-team 2026 ratings table</strong></summary>

| Rank | Team | Net | Offense | Starters | Bullpen | Team defense | Strength W (80%) | Actual W |
|---|---|---|---|---|---|---|---|---|
| 1 | MIL | +0.78 | +0.14 | +0.36 | +0.22 | +0.06 | 95 (90–99) | 103 |
| 2 | LAD | +0.68 | +0.10 | +0.35 | +0.20 | +0.02 | 93 (89–97) | 100 |
| 3 | NYY | +0.65 | +0.07 | +0.34 | +0.18 | +0.06 | 92 (88–96) | 93 |
| 4 | PHI | +0.46 | -0.03 | +0.46 | +0.07 | -0.05 | 89 (85–93) | 88 |
| 5 | BOS | +0.44 | -0.04 | +0.16 | +0.30 | +0.03 | 89 (85–93) | 87 |
| 6 | TBR | +0.40 | +0.01 | +0.25 | +0.12 | +0.03 | 88 (84–92) | 98 |
| 7 | ATL | +0.34 | +0.04 | -0.02 | +0.26 | +0.07 | 87 (83–91) | 94 |
| 8 | CHC | +0.23 | +0.17 | -0.01 | 0.00 | +0.07 | 85 (81–89) | 89 |
| 9 | CLE | +0.23 | -0.07 | +0.23 | +0.13 | -0.06 | 85 (81–89) | 85 |
| 10 | PIT | +0.13 | +0.02 | +0.08 | +0.03 | -0.01 | 83 (79–87) | 82 |
| 11 | TOR | +0.11 | -0.07 | +0.05 | +0.13 | 0.00 | 83 (79–87) | 79 |
| 12 | NYM | +0.09 | -0.04 | 0.00 | +0.16 | -0.03 | 83 (79–86) | 74 |
| 13 | CHW | +0.07 | +0.11 | -0.15 | +0.09 | +0.02 | 82 (78–86) | 84 |
| 14 | DET | +0.06 | +0.04 | -0.05 | +0.01 | +0.06 | 82 (78–86) | 76 |
| 15 | SDP | +0.02 | +0.02 | -0.16 | +0.16 | 0.00 | 81 (77–86) | 91 |
| 16 | SEA | -0.02 | -0.04 | +0.16 | -0.07 | -0.07 | 81 (77–85) | 76 |
| 17 | MIA | -0.05 | 0.00 | -0.09 | -0.01 | +0.04 | 80 (76–84) | 80 |
| 18 | BAL | -0.09 | +0.02 | -0.15 | +0.06 | -0.02 | 79 (75–83) | 79 |
| 19 | TEX | -0.10 | -0.03 | +0.09 | -0.13 | -0.03 | 79 (76–83) | 80 |
| 20 | HOU | -0.12 | +0.01 | -0.16 | +0.05 | -0.02 | 79 (75–83) | 81 |
| 21 | MIN | -0.22 | +0.05 | 0.00 | -0.19 | -0.07 | 77 (73–81) | 77 |
| 22 | WSN | -0.25 | +0.08 | -0.08 | -0.28 | +0.03 | 77 (73–81) | 77 |
| 23 | LAA | -0.28 | -0.05 | -0.04 | -0.14 | -0.05 | 76 (73–81) | 62 |
| 24 | STL | -0.30 | +0.02 | -0.09 | -0.24 | +0.01 | 76 (72–80) | 77 |
| 25 | ARI | -0.32 | +0.02 | -0.26 | -0.08 | +0.01 | 76 (72–80) | 86 |
| 26 | KCR | -0.52 | -0.08 | -0.16 | -0.31 | +0.03 | 72 (69–77) | 69 |
| 27 | SFG | -0.54 | -0.07 | -0.16 | -0.31 | -0.01 | 72 (68–76) | 65 |
| 28 | CIN | -0.68 | -0.03 | -0.30 | -0.30 | -0.05 | 70 (66–74) | 75 |
| 29 | ATH | -0.70 | -0.07 | -0.20 | -0.31 | -0.12 | 70 (65–74) | 64 |
| 30 | COL | -0.79 | -0.01 | -0.48 | -0.18 | -0.12 | 68 (64–72) | 58 |

</details>

---

### Limitations

**Team-level offense modeling**: The offensive adjustment aggregates all projected PA at the team level. This treats a team adding a +4 WAR outfielder identically to a team with +4 WAR spread across six marginal upgrades. I'll be following this up with a full scale player-level model.

**Fielding signal**: The `def_run` prior represents the residual run prevention not explained by individual starters or the bullpen, primarily fielding quality and park factor interactions. It receives only a weak PECOTA regularization (weight = 0.10) because no reliable preseason fielding metric (OAA, DRS) is yet integrated at the team level. Teams with significant defensive overhauls in the offseason may be systematically over- or under-projected until an explicit fielding adjustment is added. 

**Bullpen transitions**: Mid-season roster changes are not modeled. The preseason model is a snapshot as of Opening Day rosters.

**No in-season updating**: The model is static. An in-season Bayesian update pipeline (daily posterior re-estimation from game results) is the intended next development phase.

**Calibration sample size**: Three calibration years represent the limit of available Stan posteriors. Hyperparameter uncertainty is non-trivial.

---

### Technical Notes

- **Software**: R 4.2.2, rstan, tidyverse, baseballr
- **Prior source**: Stan posterior from the 2025 regular season (~2,420 games). A post-season check against official box scores found 189 of those games missing at least one scoring play, about 3% of all 2025 runs, because the weekly Savant pulls ran into the export's 25,000-row cap
- **Projection source**: PECOTA 2026 (March 20 snapshot), depth-chart-only players
- **Simulation**: 1,000 season draws × 2,430 games; GS-proportional starter pools pre-sampled as $N_{\text{sim}} \times N_{\text{games}}$ matrix
- **Calibration**: Grid search over shrinkage ∈ {0.7, 0.8}, attack_weight ∈ {0.1–0.4}, defense_weight ∈ {0.00–0.15}, bullpen_weight ∈ {0.15–0.45}, pitcher_mean_weight ∈ {0.0–0.5}; 200 simulations × 3 years per grid point; pitcher_mean_weight refined via targeted sweep to 0.50
- **Schedule**: Retrieved via `baseballr::mlb_schedule(season = 2026)`
- **Final 2026 ratings fit (v2)**: 2,429 regular-season games (NYY–BAL on Sep 27 cancelled), regulation innings only (10th+ ghost-runner innings are excluded from the Stan fit so team strength is estimated on normal 0-on-base scoring, and used separately for the extra-inning tie-breaker multiplier in projections), daily Baseball Savant pulls validated against official MLB Stats API final scores; 4 chains × 1,000 draws, max R-hat = 1.005, 0 divergences; 80% intervals from 1,000 joint posterior draws

---

*This project builds directly on the [2025 Bayesian Scoring Model](https://ryanliam-bio.github.io/baseball_analytics/projects/bayesian-mcmc/). The 2025 Stan model and full methodology are documented there.*
