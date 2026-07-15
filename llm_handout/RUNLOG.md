# RUNLOG

## Run 0: Baseline
Hypothesis: Establish a reference under the fixed compute budget.

Configuration:
- GPT-style model
- Parameters: 1,339,840
- Steps: 2000

Result:
- Dev BPB: 2.3718

## Run 1: Weight Tying
Hypothesis:
Sharing token embeddings and output projection may improve parameter efficiency.

Change:
Enabled weight tying.

Configuration:
- Parameters: 1,298,880
- Steps: 2000

Result:
- Dev BPB: 2.4122

Conclusion:
Weight tying reduced parameters but did not improve BPB. The experiment highlighted the tradeoff between parameter efficiency and validation performance.
