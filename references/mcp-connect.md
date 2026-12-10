# Connect Prompting Master Brain as an MCP 2.0 Server

Generated: 2026-12-10
Protocol: MCP 2.0 (`2026-07-28`, stateless native + dual-stack legacy handshake bridge for Claude Code, Codex, and `agy`; read-only, Python 3.11+ stdlib only)
Server script: `<BRAIN_DIR>/scripts/brain_mcp_server.py`

Replace `<BRAIN_DIR>` below with the absolute path to this brain directory.

## Exposed Capabilities

- Tools (read-only): `search_brain`, `read_note`, `list_claims`, `get_sources`, `get_brain_health`
- Skills (`io.modelcontextprotocol/skills`): `SKILL.md` and `agents/*.md` via `skills/list` and `skills/get`
- Resources: `note://`, `claim://`, `source://`, `skill://`

## Verify Over STDIO

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"server/discover"}\n' | python3 -I "<BRAIN_DIR>/scripts/brain_mcp_server.py" --transport stdio
```

## Claude Code

CLI registration (project or user scope via `--scope project|user`):

```bash
claude mcp add prompting-master-brain -- python3 -I "<BRAIN_DIR>/scripts/brain_mcp_server.py" --transport stdio
```

Or add to `.mcp.json` in a project directory:

```json
{
  "mcpServers": {
    "prompting-master-brain": {
      "command": "python3",
      "args": [
        "-I",
        "<BRAIN_DIR>/scripts/brain_mcp_server.py",
        "--transport",
        "stdio"
      ]
    }
  }
}
```

## OpenAI Codex

CLI registration:

```bash
codex mcp add prompting-master-brain -- python3 -I "<BRAIN_DIR>/scripts/brain_mcp_server.py" --transport stdio
```

Or add to `~/.codex/config.toml`:

```toml
[mcp_servers.prompting-master-brain]
command = "python3"
args = ["-I", "<BRAIN_DIR>/scripts/brain_mcp_server.py", "--transport", "stdio"]
```

## Antigravity (`agy`)

CLI registration:

```bash
agy mcp add prompting-master-brain -- python3 -I "<BRAIN_DIR>/scripts/brain_mcp_server.py" --transport stdio
```

Or add to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "prompting-master-brain": {
      "command": "python3",
      "args": [
        "-I",
        "<BRAIN_DIR>/scripts/brain_mcp_server.py",
        "--transport",
        "stdio"
      ]
    }
  }
}
```

## Optional Localhost HTTP Transport

Loopback only (`127.0.0.1` or `::1` on `POST /mcp`):

```bash
python3 -I "<BRAIN_DIR>/scripts/brain_mcp_server.py" --transport http --host 127.0.0.1 --port 8765
```
