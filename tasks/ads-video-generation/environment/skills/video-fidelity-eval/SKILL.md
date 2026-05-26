---
<<<<<<< HEAD
name: video-output-eval
description: Use this skill when a task needs deterministic local evaluation of a generated advertisement video using semantic alignment, OCR text evidence, and a fixed rubric.
---

# Video Output Eval

Use this skill when a generated ad video must be evaluated with local tools only and the task requires deterministic pass/fail scoring.

## Workflow

1. Compare the generated video against the structured specification with a fixed semantic alignment model.
2. Run OCR as a soft auxiliary signal for visible text, brand, or slogan evidence.
3. Combine semantic and OCR scores with a fixed rubric.
=======
name: video-fidelity-eval
description: Use this skill when a task needs deterministic local comparison between a generated video and a reference video, including visual similarity, temporal similarity, OCR text fidelity, and final rubric-based scoring.
---

# Video Fidelity Eval

Use this skill when a generated video must be compared against a reference clip using local tools only.

## Workflow

1. Compare the generated video and reference video with fixed visual and temporal metrics.
2. Compute a composite fidelity score from deterministic local metrics.
3. Run OCR as a soft auxiliary signal for visible text, brand, or slogan evidence.
4. Combine semantic, fidelity, and OCR scores with a fixed rubric.

## Required metrics

- Frame histogram similarity
- Temporal delta similarity
- SSIM
- PSNR
>>>>>>> 6abe6ef38924812c48d7843e718ca72dadfdfd6d

## Requirements

- Keep every score bounded in `[0, 1]`.
- Use deterministic thresholds.
- Do not rely on external judge APIs.

## Outputs

<<<<<<< HEAD
- Semantic alignment score.
- OCR text evidence score.
=======
- Reference fidelity score.
- OCR text fidelity score.
>>>>>>> 6abe6ef38924812c48d7843e718ca72dadfdfd6d
- Final deterministic pass/fail result.
