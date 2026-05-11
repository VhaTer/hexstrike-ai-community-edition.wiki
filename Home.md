![HexStriKe-Ai Pulse](https://github.com/VhaTer/hexstrike-ai-community-edition/blob/419b9999b6c3213bf88200631969c124fb359b12/assets/hexstrike-pulse-logo.png)
AI-powered penetration testing platform — 150+ security tools, real-time LLM feedback, MCP native.

Connect any AI agent (Claude, GPT, Copilot, OpenCode) to a full offensive security arsenal. Every tool execution streams live progress directly into your AI conversation — the AI sees what's happening, suggests next steps, and asks for confirmation before running destructive actions.

## Features

- **150+ security tools** — recon, web, network, WiFi, Active Directory, cloud, binary analysis, forensics
- **Real-time streaming** — scan progress, results, and intelligent suggestions flow directly to the LLM as they happen
- **Intelligent attack planning** — `plan_attack()` analyzes a target and generates an ordered attack chain with tool selection and success probabilities
- **Smart parameter tuning** — WAF detected → stealth mode applied automatically, WordPress detected → relevant extensions injected
- **Workflow prompts** — one-call multi-tool attack sequences for bug bounty, WiFi, CTF, SMB lateral movement, and cloud audits
- **Safety gates** — `aireplay-ng`, `metasploit`, `responder`, `mdk4`, `mitm6` require explicit confirmation before execution
- **MCP native** — built on FastMCP 3.x with Resources, Prompts, Elicitation, and Context streaming

## Getting Started

```bash
python3 -m venv hexstrike-env
source hexstrike-env/bin/activate
pip install -r requirements.txt

# Start the server
python3 hexstrike.py serve

# Or run tools directly
python3 hexstrike.py scan nmap scanme.nmap.org
```

## Wiki Contents

| Page | Description |
|------|-------------|
| [[Home]] | This page — overview and quick links |
| [[Setup Guide]] | Installation, dependencies, environment setup |
| [[CLI Usage]] | Complete CLI reference for all 7 subcommands |
| [[Tools Reference]] | Parameter reference for all 83+ tools |
| [[Architecture]] | System architecture and module overview |
| [[CTF Workflows]] | CTF challenge workflow categories and steps |
