# RL impact report

Validation: 499 matched examples. Balanced accuracy change: **+12.23 percentage points**.
Paired, class-stratified bootstrap 95% interval: [+9.17, +15.34] points (2,000 draws, seed 0).
This interval describes held-out example variability, not variability across training seeds. A degenerate interval does not establish population certainty.

Improved: 60; regressed: 3; unchanged: 436; responses changed: 240.

EM is normalized exact match on answerable examples. Fallback accuracy requires the llm path on unanswerable examples.
Task success changes use EM for answerable examples and correct fallback routing for unanswerable examples.
Rising training reward alone does not establish better held-out task performance.


## Figures

![training_diagnostics.png](training_diagnostics.png)
![training_schedule_and_format.png](training_schedule_and_format.png)
![validation_curves.png](validation_curves.png)
![baseline_comparison.png](baseline_comparison.png)
![routing_transitions.png](routing_transitions.png)
![reward_comparison.png](reward_comparison.png)

## Example improvements and regressions

- 5a877e5d5542993e715abf7d (success change +1): invalid / '' → llm / 'unknown'
- 5ab3b0bf5542992ade7c6e39 (success change +1): invalid / '' → evidence / '1999'
- 5adddccd5542997dc7907069 (success change +1): evidence / 'unknown' → llm / 'unknown'
- 5a7a0e1e5542990783324e1a (success change +1): evidence / 'unknown' → evidence / 'Scotch Collie'
- 5a8e1027554299653c1aa15f (success change +1): evidence / 'unknown' → llm / 'unknown'
- 5a87c13f5542996e4f30890c (success change +1): invalid / '' → llm / 'unknown'
- 5a8b20335542996c9b8d5fb3 (success change +1): invalid / '' → llm / 'unknown'
- 5a85fb085542994775f606de (success change +1): evidence / 'unknown' → llm / 'unknown'
