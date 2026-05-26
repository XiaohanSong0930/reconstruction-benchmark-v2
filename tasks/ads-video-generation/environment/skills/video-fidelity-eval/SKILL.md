---
name: video-output-eval
description: Use this skill when a task needs deterministic local evaluation of a generated advertisement video using semantic alignment, OCR text evidence, and a fixed rubric.
---

# Video Output Eval

Use this skill when a generated ad video must be evaluated with local tools only and the task requires deterministic pass/fail scoring.

## Workflow

1. Compare the generated video against the structured specification with a fixed semantic alignment model.
2. Run OCR as a soft auxiliary signal for visible text, brand, or slogan evidence.
3. Combine semantic and OCR scores with a fixed rubric.

## Requirements

- Keep every score bounded in `[0, 1]`.
- Use deterministic thresholds.
- Do not rely on external judge APIs.

## Outputs

- Semantic alignment score.
- OCR text evidence score.
- Final deterministic pass/fail result.
