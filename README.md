# Proactive Work Board

Proactive Work Board is a Python engineering demo for exploring how a work-board assistant could propose a bounded change, obtain an exact approval, and inspect its effects. It uses a fictional board, scripted events, and a local SQLite host; it does not call a model or a paid service.

**Status: construction source only. Runtime, tests, and acceptance have not been verified.** The demo is not evidence of an effective assistant, a production authorization system, or a scientific study.

## Example

The scripted scenario starts with a task blocked by a dependency. The source describes a proposed dependency change, an approval tied to the exact proposal digest, an atomic apply, and a later effect check. Other scripted variants describe rejection, stale evidence, duplicate requests, and adverse changes. These are intended behaviors, not results from executed tests.

## Inspect the demo

Python 3.12 or newer is specified in [pyproject.toml](pyproject.toml); the project declares no runtime dependencies. To inspect the intended CLI preview from the repository root in PowerShell:

```powershell
$env:PYTHONPATH = (Join-Path (Get-Location) 'src')
python -m workboard.cli
```

The command and execution paths have not been validated in this publication. The [demo guide](docs/DEMO-QUICKSTART.md) documents the intended options and output boundaries. Execution writes local SQLite and report files only when explicitly requested with a new absolute output directory.

## Scope and limitations

The fixture and approvals are synthetic and scripted. Actor labels are not production authentication. The original scientific admission and independent evaluation remain incomplete; no measured results, security assurance, or durability claims are made. See [demo limitations](docs/DEMO-LIMITATIONS.md), [contracts](docs/CONTRACTS.md), and [data admission](docs/DATA-ADMISSION.md) for the documented boundaries.
