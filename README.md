# voxterm-eval

Speaker diarization evaluation tool for [VoxTerm](https://github.com/dmarzzz/VoxTerm). Computes Diarization Error Rate (DER) with proper Hungarian speaker matching, collar support, UEM regions, and overlap-aware scoring — matching the methodology of NIST's md-eval.pl.

## Install

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
```

## Usage

### Score hypothesis against reference RTTM

```bash
voxterm-eval score --ref ground_truth.rttm --hyp hypothesis.rttm --collar 0.25
voxterm-eval score --ref gt.rttm --hyp hyp.rttm --collar 0.0 --format json
voxterm-eval score --ref gt.rttm --hyp hyp.rttm --file-id ES2014c --uem regions.uem
```

### Convert VoxTerm output to RTTM

```bash
# Input: JSON array of [start_sec, end_sec, speaker_id] or {start, end, speaker}
voxterm-eval convert --input voxterm_output.json --output hypothesis.rttm
```

### From Python

```python
from voxterm_eval import compute_der, parse_rttm
from voxterm_eval.scorer import score_voxterm

# Score RTTM files
ref = parse_rttm("ground_truth.rttm", file_id="meeting1")
hyp = parse_rttm("hypothesis.rttm", file_id="meeting1")
result = compute_der(ref, hyp, collar=0.25)
print(f"DER: {result.der:.1%}")

# Score VoxTerm pipeline output directly
result = score_voxterm(
    ref_rttm_path="ground_truth.rttm",
    hyp_segments=[(0.0, 5.0, 1), (5.5, 10.0, 2)],  # VoxTerm output
    file_id="meeting1",
)
```

## Metrics

DER is decomposed into three error components, each as a fraction of total scored reference speech time:

| Component | Description |
|-----------|-------------|
| **Miss** | Reference speech with no hypothesis coverage |
| **False Alarm** | Hypothesis speech with no reference coverage |
| **Confusion** | Hypothesis covers reference but maps to wrong speaker |

**DER = (miss + false_alarm + confusion) / scored_reference_time**

## Key features

- **Hungarian matching**: Optimal one-to-one speaker mapping via `scipy.optimize.linear_sum_assignment` (replaces VoxTerm's existing greedy mapping)
- **Interval-based scoring**: O(B log B) in segment boundaries, not O(T) in recording duration
- **Collar**: Configurable no-score zone around reference segment boundaries (default 0.25s)
- **UEM support**: Restrict evaluation to specific time regions
- **Overlap handling**: Correctly scores overlapping speakers; optional `--skip-overlap` flag

## Tests

```bash
pytest tests/ -v
```
