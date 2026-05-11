# CLI Usage

The unified CLI gateway (`hexstrike.py`) provides 7 subcommands — no need to remember separate entrypoints.

```bash
python3 hexstrike.py --help          # Overview
python3 hexstrike.py --version       # Show version
python3 hexstrike.py <command> --help  # Per-command help
```

## 1. `serve` — Start the Pulse HTTP/SSE Server

```bash
python3 hexstrike.py serve                          # Default :8888
python3 hexstrike.py serve --host 0.0.0.0 --port 8080
python3 hexstrike.py serve --debug                  # Verbose logging
```

Dashboard at `http://<host>:<port>/dashboard`, health at `/health`, MCP endpoint at `/mcp`.

## 2. `scan` — Run Tools Directly (No Server Required)

Execute any of 131 security tools in a single command:

```bash
python3 hexstrike.py scan <tool> <target> [-p key=val ...]
```

The target auto-maps to both `target` and `url` params. Use `-p` for additional parameters.

### Examples

```bash
# Basic port scan
python3 hexstrike.py scan nmap scanme.nmap.org

# Custom scan type and ports
python3 hexstrike.py scan nmap scanme.nmap.org -p scan_type=-sV -p ports=80,443

# Directory fuzzing with custom wordlist
python3 hexstrike.py scan gobuster http://example.com -p mode=dir -p wordlist=/usr/share/wordlists/directory-list-2.3-medium.txt

# Nuclei with severity filter
python3 hexstrike.py scan nuclei http://scanme.nmap.org -p severity=high -p tags=tech -p timeout=120

# SQL injection test with POST data
python3 hexstrike.py scan sqlmap http://example.com/login -p "data=user=admin&pass=test"

# Mass port scan
python3 hexstrike.py scan masscan 10.10.10.0/24 -p ports=22,80,443,3306 -p rate=5000

# Hash cracking
python3 hexstrike.py scan hashcat hashes.txt -p hash_type=0 -p wordlist=/usr/share/wordlists/rockyou.txt

# Subdomain enumeration
python3 hexstrike.py scan amass example.com -p mode=passive
python3 hexstrike.py scan subfinder example.com -p all_sources=true
```

### Output Options

```bash
# Print results as JSON (suppresses ANSI progress output)
python3 hexstrike.py scan --json nmap scanme.nmap.org

# Write results to a file
python3 hexstrike.py scan -o results.txt nmap scanme.nmap.org -p ports=80,443

# JSON output to file
python3 hexstrike.py scan --json -o scan-results.json nuclei http://scanme.nmap.org
```

The `--json` flag suppresses the executor's ANSI progress output and prints clean JSON to stdout. The `-o FILE` flag writes raw output to the specified file. Can be combined for JSON-serialized results saved to disk.

### Tool Auto-Suggest

Mistype a tool name? The CLI suggests similar tools:

```
❌ Unknown tool: nmsp
   Did you mean: nmap, nmap_advanced?
```

## 3. `tools` — List Available Tools

```bash
python3 hexstrike.py tools                          # All tools by category
python3 hexstrike.py tools --filter nmap            # Search by name
python3 hexstrike.py tools --filter sql             # Case-insensitive partial match
```

## 4. `status` — Check Server Health

```bash
python3 hexstrike.py status                         # Localhost :8888
python3 hexstrike.py status --host 192.168.1.10 --port 8888
```

Example output:

```
🟢 Pulse server: ready
   Uptime: 1h23m
   Tools: 3/3 essential
   Disk: 874.6 GB free (13.1% used)
```

## 5. `validate` — Check Tool Binary Availability

```bash
python3 hexstrike.py validate                       # Summary
python3 hexstrike.py validate --verbose             # Full paths
python3 hexstrike.py validate --filter nmap         # Check specific
```

Example:

```
✅ 60 present   ❌ 23 missing   Total: 83

Missing (23):
  metasploit: metasploit
  searchsploit: exploit_db
```

## 6. `mcp` — MCP stdio Bridge (Claude Desktop)

```bash
python3 hexstrike.py mcp                            # Connect to local server
python3 hexstrike.py mcp --server http://192.168.1.10:8888
python3 hexstrike.py mcp --debug                    # Verbose MCP logging
python3 hexstrike.py mcp --compact                  # Compact mode for small LLMs
python3 hexstrike.py mcp --auth-token "bearer-token-here"
```

## 7. `ctf` — CTF Workflow Analysis

```bash
python3 hexstrike.py ctf --category web --difficulty medium
python3 hexstrike.py ctf --category pwn --difficulty hard
python3 hexstrike.py ctf --category crypto --name "RSA Oracle" --points 500
```

Example output:

```
🏴 CTF: RSA Oracle [crypto, medium]
   Points: 500 | Target: (unknown)

Workflow (8 steps):
   1. cipher_identification Identify cipher type and properties
   2. key_space_analysis     Analyze key space and potential weaknesses
   3. automated_attacks      Launch automated cryptographic attacks
   ...
```

Categories: `web`, `pwn`, `crypto`, `forensics`, `re`, `misc`, `osint`, `cloud`, `mobile`, `hardware`.

## Parameter Passing Rules

The `scan` subcommand uses this parameter resolution order:

1. Positional `target` → sets both `target` and `url` params
2. `-p key=val` → overrides or adds any param

```bash
# These are equivalent:
python3 hexstrike.py scan nmap scanme.nmap.org
python3 hexstrike.py scan nmap "" -p target=scanme.nmap.org
```

## Chaining Tools (Shell Pipelines)

```bash
# Discover subdomains → probe for HTTP → scan with nuclei
python3 hexstrike.py scan amass example.com -p mode=passive | grep example.com > subs.txt
cat subs.txt | while read d; do
  python3 hexstrike.py scan httpx "https://$d" -p tech_detect=true
done

# Port scan → extract open ports → service scan
python3 hexstrike.py scan nmap 10.10.10.10 -p scan_type=-sS -p ports=1-1000
python3 hexstrike.py scan nmap 10.10.10.10 -p scan_type=-sV -p ports=80,443,3306
```
