# Audit: `gga-public-solver.ipynb`

**File:** `gga-public-solver.ipynb`  
**Base:** `kindasomethin` (`GGA 0.388 | Stateful Thinking Coach + Fast Actor`) adapted to **Qwen4-35B-A3B-FP8**.

---

## 1. Model & Serving Changes (for Karan)

- **Model:** Swaps Qwen3.8-Flash-Next for **Qwen4-35B-A3B-FP8** (`huikang/qwen4-35b-a3b-fp8`) running on SGLang's `qwen4` image environment (`huikang/sglang-qwen4-cu130`, `huikang/cuda-13-0-nvcc`).
- **SGLang Image Prefix-Cache Patch:** Unpatched SGLang salted the prefix cache of every image request by its images, forcing the coach to re-read its entire conversation on every call. This notebook patches SGLang so requests with images share cached prefixes.
- **Decoding Settings:** Sets `reasoning_effort: low` on Qwen4 coach thinking calls and stops one-line actor replies at `<|im_end|>`.

---

## 2. Agent & Coach Design Highlights

1. **Stateful Thinking Coach:** 2,000 reasoning tokens per coach call, 64k context trimmed to recent exchanges, maintaining a **coach journal** (screen, score, rules learned, plan).
2. **Change Image + Game-Over Frame:** Sends pixel-diff between the last two screenshots plus the frame before the last scene change (game over / level transition).
3. **Probe Gate:** Restricts blind menu/unstick probes mostly to the first **15 s** and to screens classified as menu, pause, or game over.
4. **Genre Tactics in Prompt:** Includes tactical hints for idle, tower defence, 2048-like, racing, puzzle, card, and tutorial games.
5. **Measured Variance:** Explicitly notes that two runs of the exact same notebook scored **0.374 and 0.388** (~0.01–0.015 variance).

---

## 3. What to Discard

- Loads hardcoded sample-game solvers from `huikang/gga-scripted-solvers` (sample-game overfitting; 0 value on the 16 hidden private games).
