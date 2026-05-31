![HexStriKe-Ai Pulse](https://github.com/VhaTer/hexstrike-ai-community-edition/blob/main/assets/hexstrike-pulse-logo.png)

AI-powered penetration testing platform — 162+ security tools, real-time LLM feedback, MCP native. 92% test coverage (5704 stmts), 1900+ tests.

Connect any AI agent (Claude, GPT, Copilot, OpenCode) to a full offensive security arsenal. Every tool execution streams live progress directly into your AI conversation — the AI sees what's happening, suggests next steps, and asks for confirmation before running destructive actions.

```mermaid
flowchart TB

classDef entry fill:#0f172a,stroke:#22c55e,stroke-width:2px,color:#ffffff
classDef routing fill:#111827,stroke:#3b82f6,stroke-width:2px,color:#ffffff
classDef engine fill:#111827,stroke:#f59e0b,stroke-width:2px,color:#ffffff
classDef exec fill:#111827,stroke:#a855f7,stroke-width:2px,color:#ffffff
classDef tools fill:#0b1220,stroke:#64748b,stroke-width:1.5px,color:#d1d5db

linkStyle default stroke:#475569,stroke-width:2px

subgraph ENTRY["🟢 ENTRY"]
    cli["📟 CLI"]
    http["🌐 HTTP"]
    mcp["🔌 MCP"]
end

subgraph ROUTE["🔷 ROUTING"]
    setup["⚙ setup"] --> runner["▶ run"]
end

subgraph AI["🔶 AI ENGINE"]
    ide["🧠 Decision"]
    ctf["🚩 CTF"]
    exploit["💥 Exploit AI"]
    cache["💾 Cache"]
end

subgraph EXEC["🟣 EXECUTORS"]
    recon["🛰 recon"]
    scan["📡 scan"]
    web["🌍 web"]
    vuln["☠ vuln"]
    wifi["📶 wifi"]
    ad["🏢 AD"]
    osint["🕵 osint"]
    misc["🧰 misc"]
end

subgraph TOOLS["⚫ TOOLCHAIN"]
    net["📡 nmap / masscan / naabu"]
    webt["🌐 nuclei / dalfox / whatweb"]
    exp["💣 metasploit / sqlmap"]
    rect["🕵 sherlock / bbot"]
end

cli --> setup
http --> setup
mcp --> setup
ide --> runner
ctf --> runner
exploit --> runner
cache --> runner
runner --> recon
runner --> scan
runner --> web
runner --> vuln
runner --> wifi
runner --> ad
runner --> osint
runner --> misc
recon --> net
scan --> net
web --> webt
vuln --> webt
wifi --> exp
ad --> exp
osint --> rect
misc --> rect

class cli,http,mcp entry
class setup,runner routing
class ide,ctf,exploit,cache engine
class recon,scan,web,vuln,wifi,ad,osint,misc exec
class net,webt,exp,rect tools
```

## Features

- **160+ security tools** — recon, web, network, WiFi, Active Directory, cloud, binary analysis, forensics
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
| [[Tools Reference]] | Parameter reference for all 129 tools |
| [[Architecture]] | System architecture and module overview |
| [[API Docs]] | MCP tool architecture and entrypoints reference |
| [[CTF Workflows]] | CTF challenge workflow categories and steps |
| [[Tool Validation Report]] | Real-world toolchain validation against web application lab |
