# Audit: `gga-0-387-when-should-an-agent-ignore-its-coach.ipynb`

**File:** `gga-0-387-when-should-an-agent-ignore-its-coach.ipynb` (36 cells)  
**Backbone:** Turn-mode baseline (`kindasomethin` `0.399` / `nihilisticneuralnet` QwenFN) + **guarded stall recovery** (`0.383` public score, V6).

---

## 1. Key Contributions & Ideas

1. **Stale-Coach Detection (Screen Matching on Return):**
   - When sending a request to the slow coach, stores the **request timestamp, crop, and downsampled screen** alongside the prompt.
   - When the coach reply arrives, compares the stored request frame against the current screen before executing, preventing late suggestions (e.g., a delayed `tap space`) from firing on a changed state.
2. **Guarded Stall Recovery:**
   - Detects **three consecutive frozen windows** before triggering stall recovery, avoiding premature recovery on normal animations or turn settles.
3. **Measured Startup & Serving Latency:**
   - Documents real Kaggle GPU timing: **372 s** from notebook start to model readiness, **373 s** to serving.

---

## 2. What to Keep / Adapt

- **For Karan (Coach Gate):** Store request frame signature + timestamp with every async coach job and reject replies when the screen has shifted beyond threshold.
- **For Sukrish (Recovery Logic):** Use multi-window freeze detection (3+ frozen windows) rather than single-frame checks before escalating the recovery ladder.

---

## 3. What to Discard

- Same hardcoded `solvers/` for the 4 sample games (`Cells 20–29`) and monolithic `Cell 13` (1,780 lines).
