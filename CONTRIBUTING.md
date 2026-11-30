# Contributing to VCD Reviewer

Thanks for helping out! VCD Reviewer is a fast CLI tool for inspecting `.vcd` waveform dumps, maintained for **FOSSSoC Season 1 (December Phase: Dec 1 – Dec 31)** by [TKM FOSS](https://github.com/tkmfoss).

## 1. Setup

```bash
git clone https://github.com/<your-user>/vcd-reviewer.git
cd vcd-reviewer
python3 -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
```

## 2. Run & Test

```bash
python3 vcd-reviewer.py --load examples/sample.vcd
python3 -m pytest -v
```

Every bug fix or feature should include tests under `tests/`.

## 3. FOSSSoC Issue & PR Workflow

1. Browse open `soc-s1` issues on the Issues tab or report a new bug/feature using an issue template.
2. Wait for a mentor to approve new issues and apply `soc-s1` + `level:*` (`level:easy`, `level:medium`, `level:hard`) labels before starting work.
3. Comment `/claim` on the issue to assign yourself (max **1 active issue** across `tkmfoss`; **3-day** limit for Easy, **5-day** limit for Medium/Hard).
4. Create a focused branch (`fix/...` or `feat/...`), test with `pytest -v`, and open a PR targeting `main`.
5. Include `Fixes #<issue_number>` in the PR description so closing & leaderboard scoring work automatically.

## 4. Code Style & Conduct

- 4 spaces for indentation, small focused functions.
- Keep PRs scoped to one issue and do not commit `.venv` or `__pycache__`.
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

