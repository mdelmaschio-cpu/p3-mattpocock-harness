# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**p3-mattpocock-harness** is a Python plugin for the P3 Swarm multi-agent framework that integrates three AI-assisted development techniques: TDD (Test-Driven Development), GRILL-ME (Socratic design review), and to-PRD (product requirements generation). It supports both **Solo mode** (unattended autonomous execution) and **Collaborative mode** (step-by-step confirmation). The codebase and its documentation are primarily in Chinese.

## Setup & Commands

```bash
# Install in editable mode (Python 3.10+ required)
pip install -e .

# Run the demo/showcase script
python scripts/start_harness.py

# Run the plugin test script (validates all mode detections)
python scripts/test_plugin.py

# Run tests with pytest (tests are auto-generated into tests/)
python -m pytest tests/ -v

# Run a single named test
python -m pytest tests/test_tdd_solo_{project_name}.py::test_{test_name} -v
```

There is no linter, formatter, or CI configuration in this project.

## Architecture

### Mode Detection & Routing

`MattpocockHarness` is the single entry point. On construction it reads `user_intent` and sets `self.mode` via `_detect_mode()`, which uses Chinese keyword matching:

| Keywords in `user_intent` | Mode |
|---|---|
| `继续` / `独自` / `不管` / `自己` | `solo` → `TDDSoloEngine` |
| `审查` / `追问` / `grill` / `质疑` | `grill-me` → `GrillMeSoloSupervisor` |
| `prd` / `文档` / `需求` | `to-prd` (stub, not yet implemented) |
| anything else | `collab` (asks questions, generates suggestions) |

`activate()` dispatches to the corresponding `_run_*` method and writes a summary to `.tdd_logs/HARNESS_SUMMARY.md`.

### Component Responsibilities

- **`src/mattpocock_harness.py`** — Entry point and router. Also exposes `MattpocockHarness.suggest()` as a static method intended to be called by OpenClaw during normal conversation to proactively recommend the plugin.
- **`src/solo_engine.py` (`TDDSoloEngine`)** — Executes the RED→GREEN TDD cycle autonomously. Writes/appends tests to `tests/test_tdd_solo_{project_name}.py`, runs them via `subprocess` + pytest, and logs every decision. `_write_implementation()` and `_infer_implementation()` are stubs that require LLM integration to be functional.
- **`src/grill_me_supervisor.py` (`GrillMeSoloSupervisor`)** — Runs a 6-dimension design review (边界情况, 依赖关系, 权衡取舍, 扩展性, 可逆性, 盲点). In solo mode it self-answers every question using hardcoded rule templates. Actual LLM-driven answers would replace `_answer_question()`.
- **`src/decision_logger.py` (`DecisionLogger` + `SoloState`)** — `DecisionLogger` appends structured Markdown entries to `DECISION_LOG.md`. `SoloState` persists checkpoint data (current step, completed steps, mode) as JSON so solo runs can be resumed after interruption.

### Persistence & State Files

All runtime artifacts live under `{project_path}/.tdd_logs/` (gitignored):

| File | Purpose |
|---|---|
| `DECISION_LOG.md` | Append-only audit trail of every step and decision |
| `HARNESS_SUMMARY.md` | Execution summary written by `MattpocockHarness` after each `activate()` |
| `.harness_state.json` | Top-level harness mode/project state (`SoloState`) |
| `.solo_state.json` | Per-engine step checkpoint used by `TDDSoloEngine` |

### No External Dependencies

The entire library uses only the Python standard library (`os`, `sys`, `json`, `pathlib`, `datetime`, `typing`, `subprocess`). pytest is invoked as a subprocess and must be installed separately in the target project environment.

## Key Conventions

**Adding a new mode:** Add a keyword branch in `_detect_mode()`, add a `_run_<mode>()` method in `MattpocockHarness`, and dispatch it in `activate()`.

**Adding a new component:** Create the module under `src/`, export the class from `src/__init__.py`, and wire it into `MattpocockHarness`.

**Decision log format:** Every entry must include `行为` (behavior), `决策` (decision), `理由` (reason), `状态` (status), and optionally `如果没有solo模式，会问` (what would be asked if not in solo mode). Use `DecisionLogger.log_step()` for TDD steps and `log_decision_point()` for architectural decisions.

**Solo mode automatic pauses:** The engine stops and returns `{"status": "failed"}` when a GREEN test fails. It does not retry; it surfaces the failure for human review. The `on_waiting_user` callback hook on `TDDSoloEngine` is the intended mechanism to notify the caller.
