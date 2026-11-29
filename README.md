# Kaggel Working Repo — Squares in Squares Competition

**Competition:** [Squares in Squares](https://www.kaggle.com/competitions/squares-in-squares)  
**Account:** `Rishidev-20thcenturey`  
**Status:** Active — targeting top 10

---

## Competition Overview

**Task:** Pack `n` unit squares (n = 1…1000) into the smallest possible axis-aligned square container.  
**Score:** Sum of `L/√n − 1` across all puzzles (lower is better).  
**Prize:** $50,000 (top 5) + $5k milestones at 3/6 months  
**Deadline:** 18 July 2027  
**Submissions:** 10/day, public leaderboard = final score  
**No hidden test set** — what you submit is what you get

---

## Current Best Score

| Submission | Local Metric | Kaggle Public | Date | Gap to #1 |
|---|---|---|---|---|
| `submission_v2_22.1994.csv` | 22.199369 | **22.199369** | 2026-11-29 | ~0.139 |

**Top 10 cutoff:** ~22.0607 (rank 10)  
**Current rank:** ~1000  
**Gap to top 10:** ~0.139

---

## Pipeline Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    AUTONOMOUS LOOP                          │
├─────────────────────────────────────────────────────────────┤
│  1. MERGE latest public packs (9+ banks)                   │
│  2. CLOSURES: add-L / delete-squares                       │
│  3. FAULT DP: optimal gadget chains along fault lines      │
│  4. GPU BASIN-HOPPING: Numba SAT + L-BFGS-B (5h overnight) │
│  5. PROJECTOR: float64 round-trip + dilation ladder        │
│  6. CERTIFY with official metric (mpmath 500-digit)        │
│  7. SUBMIT via autopilot (policy: 5/day, CV gate)          │
└─────────────────────────────────────────────────────────────┘
```

---

## Infrastructure

| Component | Spec |
|---|---|
| **GPU** | Kaggle T4 x2 (30 h/week quota) |
| **Autopilot** | `/root/kaggle-agent-mcp/autopilot.py` — validates, enforces policy, submits |
| **Policy** | `/root/kaggle-agent-mcp/policy.json` — autonomous, 5 subs/day, 3 GPU runs/day |
| **Metric** | Official `metric.py` from starter kit (mpmath interval arithmetic) |
| **MCP** | GitHub (local binary, OAuth, read-only: repos, issues, PRs) |
| **Workspace** | `/root/kaggle-agent-work/competitions/squares-in-squares/` |

---

## Key Files

| Path | Purpose |
|---|---|
| `kaggle_agent_mcp/autopilot.py` | Guardrailed submit/GPU-run/validate |
| `kaggle_agent_mcp/policy.json` | Autonomous limits & allowlists |
| `kaggle_agent_mcp/BOOTSTRAP.md` | Environment install record |
| `kaggle_agent_mcp/README.md` | Harness documentation |
| `kaggle_agent_work/competitions/squares-in-squares/` | Data, submissions, kernels |

---

## GPU Kernels Running (as of 2026-11-29)

| Kernel | Status | Target | Time Budget |
|---|---|---|---|
| `merge-faultdp-quench` | **RUNNING** | Full merge + 300 min search | 9h |
| `gpu-polish-v2` | **RUNNING** | 20 targets (ranks 10-29) | 9h |
| `gpu-polish-v1` | queued | 10 targets (ranks 10-19) | 9h |

**GPU used:** 1.83h / 30h (weekly)

---

## Research-Backed Strategy

> *"Almost every gain came from merging public outputs as soon as they appeared; our own search ideas barely moved it."*  
> — ResearchForge (rank 250 → 22.0910)

**Proven gains (from archive):**
| Stage | Score | Gain |
|---|---|---|
| Grid baseline | 28.9377 | — |
| + 45° family | 23.0861 | 5.85 |
| + Best-known records | 22.7755 | 0.31 |
| + Closures (add-L, delete) | 22.7200 | 0.055 |
| **Certified merge (2026-11-01)** | **22.2603** | **0.46** |
| ResearchForge (2026-11-25) | 22.0910 | 0.169 |
| **Current #1** | ~22.04 | — |

---

## Next Actions (Autonomous)

1. **Wait for kernels to complete** (3–9h each)
2. **Download outputs** → merge into `best_current.csv`
3. **Score locally** with official metric
4. **Submit best** via autopilot (policy allows 3 more today)
5. **Repeat** overnight

---

## Manual Override

```bash
# Check status
cd /root/kaggle-agent-mcp
./autopilot.py status

# Dry-run submit
./autopilot.py submit --competition squares-in-squares \
  --file ~/kaggle-agent-work/competitions/squares-in-squares/submission_new.csv \
  --cv 0.2210 -m "merged v3" --dry-run

# Actual submit (policy: autonomous, no --approved needed)
./autopilot.py submit --competition squares-in-squares \
  --file ~/kaggle-agent-work/competitions/squares-in-squares/submission_new.csv \
  --cv 0.2210 -m "merged v3"

# GPU run (policy: autonomous)
./autopilot.py gpu-run --dir ~/kaggle-agent-work/competitions/squares-in-squares/kaggle_kernel_gpu_polish3 \
  --accelerator NvidiaTeslaT4
```

---

## GitHub Integration

- **MCP Server:** Local `github-mcp-server` binary (v2.3.0)
- **Auth:** OAuth (browser flow, token in memory only)
- **User:** `Rishidev-20thcenturey`
- **Toolsets:** `repos`, `issues`, `pull_requests` (read-only)
- **Config:** `/root/.config/opencode/opencode.json`

---

## Environment Snapshot

| Tool | Version |
|---|---|
| Python | 3.14.4 |
| Node.js | 24.22.3 |
| OpenCode | 2.4.2 |
| uv | 0.13.10 |
| Kaggle CLI | 2.2.5 |
| GitHub MCP | 2.3.0 |

---

*Generated 2026-11-29 — this repo is the control center for the autonomous Kaggle pipeline.*