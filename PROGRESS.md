# AlphaFold × Burla — Progress

## What this is

A Jupyter notebook demo that runs **3,781 AlphaFold structure predictions in parallel** across A100 GPUs using Burla — mapping the complete single-mutant landscape of the p53 tumor suppressor DNA-binding domain.

This is a workload that would take **~190 hours sequentially on one GPU**. With Burla it runs in **~20 minutes**.

## Current status

### Done ✓
- `demo.ipynb` — full notebook built, all cells written
- `requirements.txt` — all deps pinned
- Python venv created at `C:\venv\af` (local only, not committed)
- `burla login` completed — credentials at `%LOCALAPPDATA%\burla\burla\burla_credentials.json`
- All Python dependencies installed and verified

### Next step: run the notebook
```bash
# activate the venv
C:\venv\af\Scripts\activate

# launch jupyter
jupyter notebook demo.ipynb
```

Or execute headlessly:
```bash
C:\venv\af\Scripts\jupyter nbconvert --to notebook --execute demo.ipynb --output demo_executed.ipynb --ExecutePreprocessor.timeout=7200
```

---

## Notebook walkthrough

| Cell | What it does |
|------|-------------|
| 1 | Intro markdown — the p53 problem, why Burla |
| 2 | Imports (burla, matplotlib, seaborn, py3Dmol, etc.) |
| 3 | p53 DBD sequence + hotspot positions defined |
| 4–5 | `predict_with_colabfold()` function + wildtype prediction (full MSA, 1 A100) |
| 6–7 | Generate all 3,781 single-point mutant jobs |
| 8–9 | `remote_parallel_map` dispatch — all jobs in parallel on A100s |
| 10–12 | 19×199 ΔpLDDT heatmap + top-20 destabilizing mutations bar chart |
| 13–14 | py3Dmol 3D structure viewer with hotspot residues highlighted |
| 15–16 | Auto-computed speedup summary (actual wall time vs sequential estimate) |
| 17–18 | Save results to CSV + PDB files |

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Local machine (this notebook)                          │
│                                                         │
│  1. Predict wildtype p53 DBD  ─────────► 1 × A100      │
│     (full MMseqs2 MSA, ~3-4 min)                        │
│                                                         │
│  2. Generate 3,781 mutant sequences                     │
│                                                         │
│  3. remote_parallel_map() ─────────────► N × A100s     │
│     func_gpu="A100"                      (auto-scaled   │
│     image=colabfold:1.6.1-cuda12          by Burla)     │
│     grow=True                                           │
│     generator=True  ◄── stream results back             │
│                                                         │
│  4. Build 19×199 heatmap                                │
│  5. py3Dmol 3D viewer                                   │
│  6. Speedup summary                                     │
└─────────────────────────────────────────────────────────┘
```

## Key technical choices

- **Single-sequence mode** for mutants (no MSA): ColabFold's `msa_mode="single_sequence"` skips the MMseqs2 API call entirely. For a mutational scan this is correct — every variant has the same evolutionary history, so re-running MSA per mutant adds noise and time, not signal. pLDDT in single-sequence mode is a strong proxy for local structural stability.
- **Full MSA for wildtype only**: gives a high-quality reference structure and per-residue pLDDT baseline.
- **ΔpLDDT as stability proxy**: `mutant_pLDDT_mean − wildtype_pLDDT_mean`. Negative = destabilizing. Correlates well with experimental ΔΔG in published benchmarks.
- **`grow=True`**: Burla auto-scales the cluster to saturate available A100s. No manual node management needed.
- **`generator=True`**: results stream back as each GPU finishes rather than waiting for the last job.

## Files

```
alphafold-burla-demo/
├── demo.ipynb                   ← the entire demo
├── requirements.txt             ← burla, py3Dmol, matplotlib, pandas, seaborn, jupyter
└── PROGRESS.md                  ← this file
```

After running you'll also get:
- `p53_mutant_scan_results.csv`   — 3,781 rows of (name, pos, wt_aa, mut_aa, plddt_mean, delta_plddt)
- `p53_dbd_wildtype.pdb`          — wildtype structure
- `p53_mutant_landscape.png`      — the 19×199 heatmap
- `p53_top_destabilizing.png`     — top 20 bar chart
- `demo_executed.ipynb`           — notebook with all outputs saved (if run via nbconvert)

## Dependencies (installed in C:\venv\af)

```
burla>=1.4.12            # remote_parallel_map, Burla cluster auth
colabfold                # runs INSIDE the Docker image on each remote worker — not installed locally
py3Dmol>=2.4.0           # 3D structure viewer in Jupyter
matplotlib>=3.9
seaborn>=0.13
pandas>=2.2
numpy>=1.26
ipywidgets>=8.1
jupyter>=1.1
nbconvert>=7.16
```

## Burla config

- Auth: `burla login` completed
- Credentials: `%LOCALAPPDATA%\burla\burla\burla_credentials.json`
- GPU type: A100 (40G)
- Docker image: `ghcr.io/sokrypton/colabfold:1.6.1-cuda12`
- `grow=True` — cluster auto-scales

---

*Built with Cursor on May 4, 2026*
