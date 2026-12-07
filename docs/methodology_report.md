
# CRP SupeRR Selector Season 2
## Identifying the Most Reliable Players Under Pressure

### 1. Objective
The objective is to identify reliable IPL batters and bowlers under pressure,
using ball-by-ball data from IPL seasons 2022–2026. The analysis aims to
rank players based on pressure performance, consistency and exposure.

### 2. Data
The analysis uses the competition data pack, including ball-by-ball records,
match metadata, player mappings, teams and playing-eleven data.

IPL seasons 2022–2026 were selected. Regular innings 1 and 2 were used
for the main analysis. Super Over records were excluded.

### 3. Pressure-State Reconstruction
Pressure states were reconstructed from delivery-level information,
including score before delivery, wickets, legal balls elapsed, balls remaining,
runs required and required run rate.

Chase pressure was categorized using required run rate:

- Baseline: RRR below 10
- Moderate: RRR from 10 to below 12
- High: RRR from 12 to below 18
- Extreme: RRR of 18 or higher

High and Extreme states were grouped for the primary pressure-performance
analysis. Moderate states were retained for supplementary analysis.

### 4. Batter Analysis
Batters were evaluated using pressure-related batting metrics, including
pressure strike rate, strike-rate improvement, adjusted runs per delivery,
boundary rate and sample confidence.

Minimum exposure requirements were applied:
- Baseline sample: at least 100 balls
- Pressure sample: at least 50 balls

The initial eligible pool consisted of 45 batters. A stricter validation
pool required participation in at least 8 pressure matches, resulting
in 16 validated batters.

### 5. Bowler Analysis
Bowlers were evaluated using pressure wickets, pressure economy,
bowling strike rate, bowling average, dot-ball percentage and exposure.

Initial eligibility criteria:
- At least 75 pressure legal balls
- At least 5 pressure matches

The eligible pool consisted of 53 bowlers. A stricter validation criterion
of at least 8 qualifying pressure matches resulted in 47 validated bowlers.

### 6. Final Selection Rating
The final selection rating combines three components:

- Performance: 60%
- Match-level consistency: 25%
- Exposure confidence: 15%

Final Selection Rating =
(0.60 × Performance Score) +
(0.25 × Consistency Rating) +
(0.15 × Exposure Rating)

Performance scores are based on the respective batter and bowler
performance models. Consistency scores reflect match-level variability
under qualifying pressure exposure. Exposure ratings account for the
available pressure sample.

### 7. Sensitivity Analysis
Three rating configurations were evaluated:

| Scenario | Performance | Consistency | Exposure |
|---|---:|---:|---:|
| Current | 60% | 25% | 15% |
| Performance-focused | 70% | 20% | 10% |
| Consistency-focused | 50% | 30% | 20% |

The batter Top 10 retained all 10 players under both alternative scenarios.
The bowler Top 10 retained 9 of 10 players under both alternative scenarios.

### 8. Validation
The analysis checked:
- Final rating formula consistency
- Duplicate player names
- Missing final ratings
- Ratings outside the 0–100 range
- Minimum exposure requirements
- Ranking stability under alternative weighting scenarios
- Rating distributions and exposure distributions
- Exposure versus final rating correlation

All final formula checks passed. No duplicate players or missing ratings
were found in the final eligible pools. Ratings remained within the
0–100 range, and all validated players met the exposure criteria.

### 9. Results
Eligible pools:
- Batters: 45
- Bowlers: 53

Validated pools:
- Batters: 16
- Bowlers: 47

Reserve pools:
- Batters: 29
- Bowlers: 6

Top-10 stability:
- Batters: 100% under both alternative models
- Bowlers: 90% under both alternative models

### 10. Limitations
- Dataset-derived legal-ball classification is a proxy and has not been
  independently verified against an authoritative ball classification.
- Some extras-accounting fields have provisional interpretations.
- Bowler run-concession calculations are provisional.
- Incomplete, interrupted or revised-target innings may affect reconstructed
  pressure states.
- Required run rate and pressure classifications are analytical choices,
  not official IPL definitions.
- Match-level consistency is computed using qualifying pressure exposure
  and does not represent all match situations.
- The rating weights are analyst-designed.
- Ratings should be interpreted as comparative analytical indicators,
  not guarantees of future performance.

### 11. Conclusion
The framework combines pressure performance, consistency and sample
confidence to create a structured player-selection ranking.

Sensitivity testing indicates that the batter shortlist is highly stable
and the bowler shortlist is largely stable across alternative weighting
configurations. The results provide a data-driven shortlist of players
whose pressure performance can be considered during auction planning.
