---
name: mcp-pyaedt-cae-bridge
description: "MCP Server for PyAEDT / Motor-CAD Read-Only Project Inspection. Use when the user asks to automate mcp server for pyaedt / motor-cad read-only project inspection, run cross ide agents workflows (mcp.server, ansys.aedt.core, ansys.motorcad.core), or generate validated engineering outputs (cae_mcp_capabilities.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# MCP Server for PyAEDT / Motor-CAD Read-Only Project Inspection

## Purpose
LLMs hallucinate ANSYS design variables, material names, and setup parameters because they cannot query live AEDT project trees.

## Engineering Context
Provides read-only MCP tools to list AEDT designs, materials, boundary conditions, and solved report quantities with strict write guards.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `cae_mcp_server.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/cae_mcp_server.py`

| Flag | Description |
| --- | --- |
| `--project` | CLI parameter for `cae_mcp_server.py` |
| `--mock` | CLI parameter for `cae_mcp_server.py` |
| `--dry-run` | CLI parameter for `cae_mcp_server.py` |
| `--self-test` | CLI parameter for `cae_mcp_server.py` |

Example invocation:
```bash
python .agents/skills/mcp-pyaedt-cae-bridge/scripts/cae_mcp_server.py --input .agents/skills/mcp-pyaedt-cae-bridge/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `cae_mcp_capabilities.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
