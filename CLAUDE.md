# CLAUDE.md

## What this is

LLM-PDDLStream (Mendez et al., "A Systematic Study of Large Language Models for Task and Motion Planning With
PDDLStream", IROS 2026): a fork of Caelan Garrett's PDDLStream in which components of the TAMP pipeline are replaced by
prompting Gemini 2.5 Flash (direct or "thinking" mode): the PDDL task planner (`-pddl_llm`), the continuous pose /
configuration samplers (`-pose_sampler_llm`), or both in one prompt (`-integrated_llm`). Two outer algorithms:
PDDLStream **Adaptive** (`-a adaptive`) and a **Bilevel** / SeSamE-style backtracking planner (`-a sesame`, implemented
with `solve_binding(..., backtracking_search=True)` in `pddlstream/algorithms/meta.py`). Domains: PR2 "packed" (k=3,4,5
blocks) and "blocked" in PyBullet, and Turtlebot rovers (k=2,3,4). The repo also ships the raw results of the paper's
4,874 runs (`results/`, ~0.9 GB of `store.pkl` + `llm_info.pkl`) and all LLM dialogs (`chats/`, ~0.6 GB).

## Layout

- `pddlstream/` - PDDLStream; LLM code is in `pddlstream/algorithms/scheduling/plan_streams.py`
  (`solve_llm_from_pddl_task`, `solve_llm_from_pddlstream_task`, `get_llm_prompts_*`) and
  `examples/pybullet/turtlebot_rovers/streams.py` (rover pose sampler); both `from google import genai` at import time
  and read `GEMINI_API_KEY` only when an LLM option is enabled.
- `examples/pybullet/tamp/run.py`, `examples/pybullet/turtlebot_rovers/run.py` - entry points; flags `-a`, `-n`,
  `-problem`, `-t` (max time), `-seed`, `-r/--results_dir`, `-gui`, the LLM flags above. Write `store.pkl` and
  `llm_info.pkl` (dill pickles) into the results dir.
- `results_analyzer.py` - parses `results/` (directory names encode `<algorithm><llm args><module> <args>_<seed>`) into
  the paper's figures/tables (success-rate CLD bar charts with McNemar + Holm, times, failures, token cost heatmaps).
- `prompt_templates/` - illustrative prompts (not loaded by code). `chats/` - recorded dialogs.
- Submodules (declared with `git@` SSH URLs): `downward` (FastDownward fork, `./downward/build.py`) and
  `examples/pybullet/utils` (pybullet-planning fork, itself with submodule `motion` = motion-planners).

## Build / run (upstream)

```bash
git submodule update --init --recursive && ./downward/build.py
pip install pybullet numpy scipy dill google-genai
python -m examples.pybullet.tamp.run -problem packed -n 3 -t 300 -a adaptive -seed 0 --results_dir results/x
GEMINI_API_KEY=... python -m examples.pybullet.tamp.run ... -pddl_llm -thinking_llm   # LLM variants
python results_analyzer.py      # needs pandas matplotlib seaborn statsmodels compactletterdisplay
```

## Docker (replication)

- `Dockerfile` (ubuntu:22.04, Python 3.10, pinned pip versions): clones the two submodules at the pinned commits over
  HTTPS (+ `motion`), compiles PR2 IKFast (shim `/opt/pyshim/python2.7/Python.h` -> `<Python.h>`, because the fork's
  `ikfast.h` includes `python2.7/Python.h`), builds FastDownward release, copies the repo (`.dockerignore` drops
  `chats/` and `.git`). CPU only; no GPU needed.
- `docker/run_demo.sh` (default CMD): runs 7 non-LLM baseline problems for one seed with the paper's command line
  (`-t 300`), then `docker/analyze.py`.
- `docker/analyze.py`: success-rate table over the shipped `results/` (50 seeds) via `results_analyzer.success_df_from_dir`,
  the authors' `success_rate_cld_barchart` (8 PDFs into `/out`), and a comparison of each demo run with the shipped
  run of the same name/seed. Prints `[demo] RESULT: PASS|FAIL`.

```bash
docker build --progress=plain -t osrr/jorge-a-mendez__llm-pddlstream:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void -v $PWD/out:/out osrr/jorge-a-mendez__llm-pddlstream:demo
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void -e DEMO_SKIP_PLAN=1 -v $PWD/out:/out osrr/jorge-a-mendez__llm-pddlstream:demo
```

LLM variants need a Gemini API key (`-e GEMINI_API_KEY=...`); not exercised in the replication.
