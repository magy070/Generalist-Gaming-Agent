# Audit: `gga-agent-0-429.ipynb`

**File:** `gga-agent-0-429.ipynb` (34 cells)  
**Primary Stack:** Qwen3.8-Flash-Next (125B MoE, 6B active; W4A16 AutoRound + MTP drafter) served via SGLang with `ozertuu/gga-sglang-cache-builder`

---

## 1. Architecture Summary

| Cells | Component | Purpose |
| :--- | :--- | :--- |
| `00–04` | Credits & Changelog | Documents lineage (`kindasomethin` Turn Mode v2, `nihilisticneuralnet` QwenFN, `huikang` sample solvers, `kozykappa` v2 stack). |
| `05–10` | Config & SGLang Server | Launches Qwen3.8-Flash-Next in the background via SGLang (`Cell 8`: 449 lines) and configures model backends (`Cell 10`: 215 lines). |
| `11–13` | `QwenAgent` (Core Generalist) | 1,934-line implementation combining a background 64k Thinking Coach, fast 1-image Actor, and 5 Hz closed-loop Python controller. |
| `14–19` | `o1/` Two-Tier Modules | Writes `o1_perception.py`, `o1_actions.py`, `o1_pickers.py`, `o1_agent.py`; sets `MODEL_AGENT = QwenAgent`. |
| `20–29` | `solvers/` (Sample Solvers) | Hardcoded pixel-level solvers for `asteroid_capitalist`, `blarglike`, `cavebots`, `off_line`, plus `dispatch.py` and `generic.py`. |
| `30–33` | Router & Submission | Routes the 4 sample games to `solvers/`, unseen games to `StartStepAgent` + `QwenAgent`, then runs `GGAInferenceServer().run()` after waiting up to `SERVE_AT_S` (15 min hard limit). |

---

## 2. What to Keep / Adapt

1. **Serving & Startup (`Cells 6, 8, 10`, for Karan):**
   - SGLang background launch with prebuilt cache (`ozertuu/gga-sglang-cache-builder`) for ~6.5 min startup.
   - `SERVE_AT_S` guard (`Cell 33`) so the server begins serving before the 15-minute startup limit even if model warmup is still finishing (falling back to cheap scripted probes until ready).
2. **Off-by-One Input Attribution Fix (`Cell 1, 13`, for Sukrish):**
   - A reply takes effect at the next observation point, so screen changes belong to the *previous* command rather than the one just sent. Fixing this prevents false loop-detector triggers and inaccurate "no-op input" warnings.
3. **Program Commit Window (`Cell 1, 13`):**
   - Lets timed action sequences (up to 1.5 s) finish by replying `skip` instead of interrupting multi-step actions every ~0.4 s, while still cutting waits on major screen changes (death/level transition).
4. **Game-Area Crop (`Cell 1, 13`):**
   - Crops flat-colour borders around fixed-size game canvases and maps `0–999` coordinates back to the cropped region, improving visual resolution and reducing image tokens.
5. **Stale-Coach & Mouse Guards (`Cell 0, 13`):**
   - `coach_reply_can_act` prevents acting on outdated coach plans; `MODE: turns` mouse guard protects turn-based states.

---

## 3. What to Discard / Avoid

- **Hardcoded Sample-Game Solvers (`Cells 20–29`):**
  - `asteroid_capitalist.py`, `blarglike.py`, `cavebots.py`, and `off_line.py` use game-specific pixel constants and mechanics. They inflate the 16-game public leaderboard score (`0.429`) but contribute **0** to the 16 unseen private leaderboard games.
- **Monolithic 1,934-line Cell (`Cell 13`):**
  - Difficult to test, trace, or ablate cleanly. Our codebase separates perception, controllers, memory, and coach worker into modular files under `agent/` with a local tracer and replay viewer (`lab/`).
