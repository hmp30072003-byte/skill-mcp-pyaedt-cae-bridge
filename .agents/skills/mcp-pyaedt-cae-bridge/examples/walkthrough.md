# Prompt Walkthrough: MCP Server for PyAEDT / Motor-CAD Read-Only Project Inspection

## Example User Prompt
> "Use `mcp-pyaedt-cae-bridge` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `mcp-pyaedt-cae-bridge` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/mcp-pyaedt-cae-bridge/scripts/cae_mcp_server.py --input .agents/skills/mcp-pyaedt-cae-bridge/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
