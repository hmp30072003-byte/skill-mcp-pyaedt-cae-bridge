# MCP Server for PyAEDT / Motor-CAD Read-Only Project Inspection

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
LLMs hallucinate ANSYS design variables, material names, and setup parameters because they cannot query live AEDT project trees.

## Engineering Context
Provides read-only MCP tools to list AEDT designs, materials, boundary conditions, and solved report quantities with strict write guards.

Key integrated APIs and concepts:
- `mcp.server`
- `ansys.aedt.core`
- `ansys.motorcad.core`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/mcp-pyaedt-cae-bridge/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/cae_mcp_server.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (mcp.server, ansys.aedt.core)"]
    M --> O["Structured Artifacts (cae_mcp_capabilities.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/mcp-pyaedt-cae-bridge` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/mcp-pyaedt-cae-bridge ~/.gemini/antigravity/skills/mcp-pyaedt-cae-bridge
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/mcp-pyaedt-cae-bridge .claude/skills/mcp-pyaedt-cae-bridge
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/mcp-pyaedt-cae-bridge ~/.codex/skills/mcp-pyaedt-cae-bridge
```

## Usage Example

```bash
python .agents/skills/mcp-pyaedt-cae-bridge/scripts/cae_mcp_server.py --input .agents/skills/mcp-pyaedt-cae-bridge/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/mcp-pyaedt-cae-bridge/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/mcp-pyaedt-cae-bridge/scripts/cae_mcp_server.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/mcp-pyaedt-cae-bridge/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/mcp-pyaedt-cae-bridge/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
