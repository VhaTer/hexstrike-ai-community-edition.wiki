# Architecture

## Overview

HexStrike AI-PULSE evolved from a Flask-based monolith (V6) to a modular FastMCP-based architecture with direct tool execution.

```
V6:  MCP Client → HTTP → Flask → subprocess  (3 layers)
CE:  MCP Client → HTTP → FastMCP → DIRECT_TOOLS → *_direct.py → subprocess  (1 layer)
```

## Core Components

### `hexstrike.py` — Unified CLI
Entry point with 7 subcommands: `serve`, `scan`, `tools`, `status`, `validate`, `mcp`, `ctf`. Routes tool execution through `DIRECT_ROUTES` dict (128 routes) with lazy imports.

### `hexstrike_server.py` — HTTP/SSE Server
Production server using FastMCP 3.x native HTTP transport. Registers dashboard routes (`/dashboard`, `/health`, `/ping`, `/web-dashboard`). Serves SPA from `server_static/`.

### `hexstrike_mcp.py` — MCP stdio Bridge
For Claude Desktop integration. Suppresses protocol log noise, applies colored formatter.

### `mcp_core/server_setup.py` — Central Wiring
- `setup_mcp_server_standalone()` — wires middleware, skills, tools, resources, prompts
- `run_security_tool()` — central executor routing through `DIRECT_TOOLS` dict (130 entries)
- 162 tool definitions registered with FastMCP
- `validate_environment` tool checking 131 tool binaries

### `tool_registry.py` — Tool Definitions
162 tool definitions with compact JSON schemas including:
- Required/optional parameters
- Category classification
- Effectiveness scores
- Skill mappings (91 tool-to-skill mappings across 13 skill directories)

### `*_direct.py` Modules — Tool Executors
16 modules, each with an `*_exec()` dispatch function:

| Module | Tools |
|--------|-------|
| `recon_direct.py` | amass, subfinder, autorecon, theharvester, dnsenum, fierce, whois |
| `net_scan_direct.py` | nmap, nmap_advanced, masscan, rustscan, arp_scan |
| `web_scan_direct.py` | nikto, sqlmap, wpscan, dalfox, xsser |
| `web_fuzz_direct.py` | gobuster, ffuf, feroxbuster, dirsearch, dirb, wfuzz, dotdotpwn |
| `web_recon_direct.py` | katana, hakrawler, gau, waybackurls, httpx, wafw00f, arjun, paramspider, x8 |
| `password_cracking_direct.py` | hydra, hashcat, john, medusa, patator, hashid |
| `exploit_framework_direct.py` | metasploit, msfvenom, searchsploit, exploit_db |
| `web_probe_direct.py` | whatweb, commix, joomscan |
| `vuln_intel_direct.py` | vulnx |
| `testssl_direct.py` | testssl |
| `wifi_direct.py` | airmon_ng, airodump_ng, aireplay_ng, aircrack_ng, hcxdumptool, wifite, mdk4, airbase_ng, airdecap_ng, bettercap, tcpdump, tshark |
| `smb_enum_direct.py` | enum4linux, netexec, rpcclient, smbmap, nbtscan, evil_winrm |
| `security_direct.py` | prowler, trivy, kube_hunter, kube_bench, checkov, terrascan |
| `misc_direct.py` | nuclei, testssl, ropgadget, ropper, one_gadget, volatility, volatility3, gdb, radare2, strings, objdump, checksec, binwalk, steghide, foremost, exiftool, mysql, sqlite, libc, api_schema_analyzer, graphql_scanner, api_fuzzer, bbot, bulk_extractor, scalpel, falco, qsreplace |

## Data Flow

```
User/Client → FastMCP Server (HTTP/SSE)
                │
                ▼
          Server Setup (middleware, auth, caching)
                │
                ▼
          Tool Registry (params, categories, skills)
                │
                ▼
          run_security_tool() ← central executor
                │
                ▼
          DIRECT_TOOLS dict → *_direct.py exec()
                │
                ▼
          EnhancedCommandExecutor (subprocess)
                │
                ▼
          External binary (nmap, sqlmap, etc.)
```

## Caching

- **AdvancedCache**: LRU + TTL eviction, max 500 entries
- **_ScanCache**: Adaptive TTL (30-90 min based on execution time)
- Key: `{session_id}:{tool}:{target}:[hash]`
- Thread daemon cleanup every 60 seconds

## Timeout Hierarchy

```
FastMCP mcp.tool(timeout=None)  ← no framework timeout
  └→ run_security_tool() polling loop (progress every 12-15s)
       └→ EnhancedCommandExecutor(timeout=COMMAND_TIMEOUT)  ← real timeout + process kill
```

## Security

- **5 destructive tools** require user confirmation: `aireplay-ng`, `metasploit`, `responder`, `mdk4`, `mitm6`
- CancelledError safety net in `run_security_tool`
- Session-persisted state isolation
- No secrets/keys in codebase

## Key Modules

### `server_core/`
- `intelligence/intelligent_decision_engine.py` — Attack chain generation (14 patterns)
- `workflows/ctf/` — CTFWorkflowManager, CTFChallenge models
- `modern_visual_engine.py` — Dashboard and UI components
- `singletons.py` — Cache, telemetry, process manager
- `config_core.py` — Configuration management

### `shared/`
- `target_types.py` — TargetType enum, TechnologyStack, TargetProfile
- `colored_formatter.py` — Log formatting

### `mcp_core/`
- `server_setup.py` — Main server wiring
- `mcp_entry.py` — MCP bridge entry point
- `ctf_engine.py` — CTF tool definitions (4 tools)
