# Audit: `gga-0-415-thinking-coach-fast-actor-turn-mode.ipynb` (and `0.399` Rebuild)

**Files:**
- `gga-0-415-thinking-coach-fast-actor-turn-mode.ipynb` (34 cells)
- `gga-rebuild-0-399-credited-kindasomethin.ipynb` (34 cells)

**Backbone:** `gga-ctl17-f6` (C15: C14 + Turn Mode v2 + 64k coach context + game-over frame for the coach) on **Qwen3.8-Flash-Next (125B MoE, 6B active)** via SGLang + `ozertuu/gga-sglang-cache-builder`.

---

## 1. Equivalence & Variance Observation

- Across core cells (`0, 6, 8, 10, 13, 19, 33`), `0.415` and `0.399` have **identical line and character counts** (`Cell 13` = 1,975 lines / 103,961 chars in both).
- The `0.399` vs `0.415` public score difference reflects **Kaggle run-to-run variance**, reinforcing our rule to repeat important submissions (3+ runs for final selection) rather than trusting single-run deltas.

---

## 2. Core Features Present in `0.415` / `0.399`

1. **Turn Mode v2 (`MODE: turns`, `TURN_SETTLE_S`):** Handles turn-based games with configurable settle delays and mouse guards.
2. **Closed-Loop Python Controller (`ctl_view`):** Lets the coach generate bounded Python controllers (colour/motion blobs) that execute between model replies in fast real-time games.
3. **Bigger Coach Memory + Game-Over Frame:** Expands coach context (`64k`, trimmed at `44k`) and passes the game-over frame to the coach so it can diagnose deaths.
4. **Probes & Stack (`Cell 1, 13`):** Uses the `0.360` v2 stack (game-area crop, 1.5 s program commit window, off-by-one input attribution fix, `ACT_SECONDS=0.25`) without blind `tap r` / `tap Escape` probes.
5. **Same Sample-Game Overfitting (`Cells 20–29`):** Routes the 4 sample games to hardcoded pixel solvers (`solvers/`), inflating the public score.

---

## 3. Diff vs `gga-agent-0-429.ipynb`

`0.429` builds directly on this `0.415`/`0.399` backbone by adding (`Cell 13`: 1,975 → 2,144 lines):
- `_TB_TIP` (Turn/Grid HUD routing)
- `ctl_trial()` (controller trial/lead)
- `ctl_motion_mask()` (motion masking)
- `coach_reply_can_act` (stale-coach reply guard)
- `_GRID_CACHE` (grid caching)
- Minor backend/warmup additions in `Cell 10` (+2 lines) and `Cell 19` (+9 lines).
