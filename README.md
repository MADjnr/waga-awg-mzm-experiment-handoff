# Waga AWG-MZM Experiment Handoff

This repository is a public-facing handoff pack for planning and executing the AWG + per-arm MZM experiment.

## Purpose

The goal is to help Waga quickly answer:
- what the architecture is trying to realize physically
- what equipment is needed
- how the bench should be connected
- what order the measurements should be run
- what data should be recorded
- how the current Interconnect scaffold maps into a real experiment

## Recommended reading order

1. `docs/experimental-plan-and-lab-setup.md`
2. `docs/bench-procedure.md`
3. `docs/bench-run-sheet.md`
4. `docs/conceptual-analysis.md`
5. `docs/thesis-anchor.md`
6. `code/waga-interconnect-scaffold.lsf.md`

## What is included

### docs/
- `experimental-plan-and-lab-setup.md` — full experiment framing, equipment map, physical interpretation, and staged measurement sequence
- `bench-procedure.md` — operator-facing procedure with setup flow, health checks, and measurement progression
- `bench-run-sheet.md` — fillable single-session run log for actual bench execution
- `conceptual-analysis.md` — dynamic-range bottleneck, coefficient-realizability framing, and what the experiment must prove
- `thesis-anchor.md` — how to use thesis-style MZM measurement logic to anchor the experiment plan

### code/
- `waga-interconnect-scaffold.lsf.md` — current Lumerical Interconnect scaffold showing the 127-arm AWG + dual-drive MZM model structure

### references/
- `bibliography.md` — local reading map of papers/slides that inform the experiment, without redistributing the source PDFs

## Notes

- This repo intentionally excludes the local PDF collection from the collaboration folder.
- The PDFs are referenced in `references/bibliography.md` so the experiment can be planned without republishing copyrighted files.
- Some copied notes still contain Obsidian wikilinks from the working vault; they are preserved as authored collaboration context where useful.
