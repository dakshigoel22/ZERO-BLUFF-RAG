# RL impact report

Validation: 499 matched examples. Balanced accuracy change: **+13.20 percentage points**.
Paired, class-stratified bootstrap 95% interval: [+10.06, +16.49] points (2,000 draws, seed 0).
This interval describes held-out example variability, not variability across training seeds. A degenerate interval does not establish population certainty.

Improved: 68; regressed: 7; unchanged: 424; responses changed: 285.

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

- 5abd94525542992ac4f382d2 (success change +1): evidence / 'WINNER' → evidence / 'YG Entertainment'
- 5a877e5d5542993e715abf7d (success change +1): invalid / '' → llm / 'unknown'
- 5adddccd5542997dc7907069 (success change +1): evidence / 'unknown' → llm / 'unknown'
- 5a8e1027554299653c1aa15f (success change +1): evidence / 'unknown' → llm / 'unknown'
- 5a87c13f5542996e4f30890c (success change +1): invalid / '' → llm / 'unknown'
- 5a8b20335542996c9b8d5fb3 (success change +1): invalid / '' → llm / 'unknown'
- 5a85fb085542994775f606de (success change +1): evidence / 'unknown' → llm / 'unknown'
- 5a80840f554299485f59863b (success change -1): evidence / 'Charmed' → llm / 'unknown'
