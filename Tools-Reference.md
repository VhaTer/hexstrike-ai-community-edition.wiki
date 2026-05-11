# Tools Reference

Complete parameter reference for all 131 tools available through `hexstrike.py scan`.

## Network Reconnaissance

### nmap — Port scan and service detection
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `scan_type` | | `-sCV` | Nmap scan flags |
| `ports` | | `""` | Port specification (`80,443` or `1-1000`) |
| `additional_args` | | `-T4 -Pn` | Extra raw Nmap flags |

### nmap_advanced — Advanced Nmap with NSE
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `scan_type` | | `-sS` | Scan type |
| `ports` | | `""` | Port specification |
| `timing` | | `T4` | Timing template |
| `nse_scripts` | | `""` | NSE scripts (`vuln`, `safe`, etc.) |
| `os_detection` | | `false` | Enable OS detection (`-O`) |
| `version_detection` | | `false` | Enable version detection (`-sV`) |
| `aggressive` | | `false` | Aggressive scan (`-A`) |
| `stealth` | | `false` | Stealth mode (`-T2 -f --mtu 24`) |
| `additional_args` | | `""` | Extra raw Nmap flags |

### masscan — Fast mass port scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/range |
| `ports` | | `1-65535` | Port range |
| `rate` | | `1000` | Packets per second |
| `additional_args` | | `""` | Extra flags |

### rustscan — Ultra-fast port scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `additional_args` | | `""` | Extra flags |

### autorecon — Automated multi-tool recon
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `output_dir` | | `/tmp/autorecon` | Output directory |
| `port_scans` | | `top-100-ports` | Port scan profile |
| `service_scans` | | `default` | Service scan profile |
| `timeout` | | `300` | Timeout in seconds |
| `additional_args` | | `""` | Extra flags |

## OSINT & Reconnaissance

### amass — Subdomain enumeration
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `domain` | ✅ | — | Target domain |
| `mode` | | `enum` | Scan mode (`enum`, `intel`, `passive`) |
| `additional_args` | | `""` | Extra flags |

### subfinder — Passive subdomain discovery
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `domain` | ✅ | — | Target domain |
| `silent` | | `true` | Silent output |
| `all_sources` | | `false` | Use all sources |
| `additional_args` | | `""` | Extra flags |

### theHarvester — OSINT information gathering
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `domain` | ✅ | — | Target domain |
| `additional_args` | | `""` | Extra flags |

## SMB & Active Directory

### enum4linux — SMB/RPC enumeration
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP |
| `additional_args` | | `-a` | Extra flags |

### netexec — Protocol-aware authentication testing
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP |
| `protocol` | | `smb` | Protocol (`smb`, `winrm`, `ldap`, `ssh`, `rdp`) |
| `username` | | `""` | Username |
| `password` | | `""` | Password |
| `hash` | | `""` | NTLM hash |
| `module` | | `""` | Module name |
| `additional_args` | | `""` | Extra flags |

### smbmap — SMB share enumeration
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP |
| `additional_args` | | `""` | Extra flags |

### rpcclient — Windows RPC enumeration
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP |
| `username` | | `""` | Username |
| `password` | | `""` | Password |
| `domain` | | `""` | Domain |
| `commands` | | `enumdomusers;enumdomgroups;querydominfo` | RPC commands |

## Web Fuzzing & Discovery

### gobuster — Directory and file brute-forcer
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `mode` | | `dir` | Mode (`dir`, `dns`, `fuzz`, `vhost`) |
| `wordlist` | | `dirb/common.txt` | Path to wordlist |
| `additional_args` | | `""` | Extra flags |

### ffuf — Fast web fuzzer
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `mode` | | `directory` | Mode (`directory`, `vhost`, `parameter`) |
| `wordlist` | | `dirb/common.txt` | Path to wordlist |
| `match_codes` | | `200,204,301,302,307,401,403` | Match HTTP codes |
| `additional_args` | | `""` | Extra flags |

### feroxbuster — Recursive content discovery
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `wordlist` | | `dirb/common.txt` | Path to wordlist |
| `threads` | | `10` | Number of threads |
| `additional_args` | | `""` | Extra flags |

### dirb — Classic web content scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `wordlist` | | `dirb/common.txt` | Path to wordlist |
| `additional_args` | | `""` | Extra flags |

### wfuzz — Web fuzzer
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL with FUZZ keyword |
| `wordlist` | | `dirb/common.txt` | Path to wordlist |
| `additional_args` | | `""` | Extra flags |

## Web Reconnaissance

### httpx — HTTP probing and tech detection
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target URL |
| `probe` | | `true` | Probe for HTTP(s) |
| `tech_detect` | | `false` | Enable tech detection |
| `status_code` | | `false` | Show status codes |
| `title` | | `false` | Show page titles |
| `additional_args` | | `""` | Extra flags |

### whatweb — Web technology fingerprinting
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |

### wafw00f — Web application firewall detection
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `additional_args` | | `""` | Extra flags |

### arjun — HTTP parameter discovery
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `method` | | `GET` | HTTP method |
| `wordlist` | | `""` | Custom wordlist |
| `threads` | | `25` | Thread count |
| `stable` | | `false` | Stable scan mode |
| `additional_args` | | `""` | Extra flags |

## Vulnerability Scanning

### nuclei — Template-based vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target URL |
| `severity` | | `critical` | Severity filter (when no template/tags set) |
| `tags` | | `cve` | Tag filter (when no template/tags set) |
| `template` | | `""` | Specific template path |
| `ports` | | `""` | Port specification |
| `timeout` | | `300` | Scan timeout in seconds |
| `additional_args` | | `""` | Extra flags |

> **Note**: When no severity/tags/template are specified, defaults to `severity=critical,tags=cve` to avoid loading all ~12k templates.

### nikto — Web server vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target URL |
| `additional_args` | | `""` | Extra flags |

### wpscan — WordPress vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | WordPress URL |
| `additional_args` | | `""` | Extra flags |

### joomscan — Joomla vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Joomla URL |
| `additional_args` | | `""` | Extra flags |

## Web Exploitation

### sqlmap — Automatic SQL injection
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `data` | | `""` | POST data body |
| `additional_args` | | `""` | Extra flags |

### dalfox — XSS vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `blind` | | `false` | Blind XSS mode |
| `additional_args` | | `""` | Extra flags |

### xsser — Cross-site scripting scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `params` | | `""` | Parameter to test |
| `additional_args` | | `""` | Extra flags |

### commix — Command injection exploitation
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | Target URL |
| `level` | | `""` | Test level |
| `additional_args` | | `""` | Extra flags |

## Exploitation Frameworks

### metasploit — Execute Metasploit module
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `module` | ✅ | — | Metasploit module path |
| `options` | | `{}` | Module options (JSON dict) |
| `additional_args` | | `""` | Extra flags |

⚠️ Requires user confirmation before execution.

### msfvenom — Payload generator
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `payload` | ✅ | — | Payload name |
| `format` | | `elf` | Output format |
| `lhost` | | `""` | Listener IP |
| `lport` | | `4444` | Listener port |
| `additional_args` | | `""` | Extra flags |

### searchsploit — Exploit-DB search
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `query` | ✅ | — | Search term |
| `additional_args` | | `""` | Extra flags |

## Password Cracking & Brute Force

### hydra — Network login brute-forcer
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target (host:port/service) |
| `service` | ✅ | — | Service name (`ssh`, `ftp`, `http-post-form`, etc.) |
| `username` | | `""` | Single username |
| `username_file` | | `""` | Username wordlist |
| `password` | | `""` | Single password |
| `password_file` | | `""` | Password wordlist |
| `additional_args` | | `""` | Extra flags |

### hashcat — GPU-accelerated password cracking
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `hash_file` | ✅ | — | File containing hashes |
| `hash_type` | ✅ | — | Hash type number (0=MD5, 1000=NTLM, etc.) |
| `attack_mode` | | `0` | Attack mode (0=straight, 3=mask) |
| `wordlist` | | `rockyou.txt` | Wordlist path |
| `mask` | | `""` | Mask for mask attack |
| `additional_args` | | `""` | Extra flags |

### hashid — Hash type identification
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `hash` | ✅ | — | Hash string to identify |
| `additional_args` | | `""` | Extra flags |

## SSL/TLS Testing

### testssl — SSL/TLS vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target host:port |
| `protocols` | | `true` | Test protocol support |
| `server_defaults` | | `true` | Check server defaults |
| `server_preference` | | `false` | Check cipher ordering |
| `forward_secrecy` | | `false` | Test forward secrecy |
| `headers` | | `false` | Check HTTP headers |
| `vulnerable` | | `false` | Test for vulnerabilities |
| `full` | | `false` | Run all checks |
| `severity` | | `""` | Minimum severity (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) |
| `starttls` | | `""` | STARTTLS protocol |
| `json_output` | | `false` | JSON output |
| `quiet` | | `true` | Quiet mode |
| `proxy` | | `""` | Proxy address |
| `additional_args` | | `""` | Extra flags |

## WiFi Penetration Testing

### airmon-ng — Monitor mode management
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | ✅ | — | Wireless interface name |
| `action` | ✅ | — | Action (`start`, `stop`, `check kill`) |
| `channel` | | `""` | Channel to use |

### airodump-ng — 802.11 capture
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | ✅ | — | Wireless interface |
| `bssid` | | `""` | Target BSSID |
| `channel` | | `""` | Channel |
| `essid` | | `""` | ESSID filter |
| `output_prefix` | | `capture` | Output file prefix |

### aireplay-ng — Packet injection
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | ✅ | — | Wireless interface |
| `attack_mode` | ✅ | — | Attack mode (0-7, 9) |
| `bssid` | | `""` | Target BSSID |
| `client_mac` | | `""` | Client MAC |
| `count` | | `0` | Packet count |

⚠️ Requires user confirmation before execution.

### aircrack-ng — WPA key cracking
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `capture_files` | ✅ | — | Capture file(s) |
| `wordlist` | ✅ | — | Wordlist path |
| `bssid` | | `""` | Target BSSID |

### wifite — Automated wireless auditing
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | ✅ | — | Wireless interface |
| `target_essid` | | `""` | Target ESSID |
| `target_bssid` | | `attack_wps` | Target BSSID |
| `attack_pmkid` | | `true` | PMKID attack |
| `attack_handshake` | | `true` | Handshake capture |
| `wordlist` | | `""` | Wordlist for cracking |
| `timeout` | | `300` | Attack timeout |

### mdk4 — WiFi DoS
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | ✅ | — | Wireless interface |
| `attack_mode` | ✅ | — | Mode (`b`, `d`, `a`, `m`, `e`, `p`) |
| `target_bssid` | ✅ | — | Target BSSID |
| `burst_rate` | | `50` | Packet burst rate |

⚠️ Requires user confirmation before execution.

## Binary Analysis & Reverse Engineering

### checksec — Binary security properties
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `file` | ✅ | — | Path to binary |

### ropgadget — ROP gadget finder
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `file` | ✅ | — | Path to binary |

### ropper — ROP/JOP gadget finder
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `binary` | ✅ | — | Path to binary |
| `gadget_type` | | `rop` | Type (`rop`, `jop`, `sys`) |
| `quality` | | `1` | Quality filter (1-4) |
| `arch` | | `""` | Target architecture |
| `search_string` | | `""` | Search for specific gadgets |

### one_gadget — One-gadget RCE finder
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `libc_path` | ✅ | — | Path to libc |
| `level` | | `1` | Constraint level |

### gdb — GNU debugger
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `binary` | ✅ | — | Path to binary |
| `commands` | | `""` | GDB commands to run |
| `script_file` | | `""` | GDB script file |

### radare2 — Binary analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `file` | ✅ | — | Path to binary |
| `commands` | | `""` | r2 commands |

### binwalk — Firmware analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `file` | ✅ | — | Path to firmware image |
| `additional_args` | | `""` | Extra flags |

## Forensics

### volatility — Memory forensics v2
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `memory_file` | ✅ | — | Memory dump path |
| `plugin` | ✅ | — | Plugin name |
| `profile` | | `""` | Profile string |

### volatility3 — Memory forensics v3
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `memory_file` | ✅ | — | Memory dump path |
| `plugin` | ✅ | — | Plugin name |
| `output_file` | | `""` | Output file path |

### foremost — File carving
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `input_file` | ✅ | — | Disk image path |
| `output_dir` | | `/tmp/foremost_output` | Output directory |
| `file_types` | | `""` | File type filter |

### steghide — Steganography
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `cover_file` | ✅ | — | Cover file path |
| `action` | | `extract` | Action (`extract`, `embed`, `info`) |
| `embed_file` | | `""` | File to embed |
| `passphrase` | | `""` | Passphrase |
| `output_file` | | `""` | Output file |

### exiftool — Metadata analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `file_path` | ✅ | — | Path to file |
| `output_format` | | `""` | Output format |
| `tags` | | `""` | Tag filter |

### strings — Extract strings from binary
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `file` | ✅ | — | Path to file |
| `additional_args` | | `""` | Extra flags |

## Cloud & Container Security

### trivy — Container vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Image name or path |
| `scan_type` | | `image` | Scan type (`image`, `fs`, `repo`) |
| `severity` | | `""` | Severity filter |
| `additional_args` | | `""` | Extra flags |

### prowler — Cloud security audit
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `provider` | | `aws` | Cloud provider |
| `profile` | | `default` | AWS profile |
| `region` | | `""` | AWS region |
| `checks` | | `""` | Specific checks |
| `additional_args` | | `""` | Extra flags |

### kube-hunter — Kubernetes pentesting
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `additional_args` | | `""` | Extra flags |

### kube-bench — CIS Kubernetes benchmark
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `targets` | | `""` | Benchmark targets |
| `version` | | `""` | Kubernetes version |
| `output_format` | | `json` | Output format |

### checkov — IaC security scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `directory` | | `.` | Scan directory |
| `framework` | | `""` | Framework filter |
| `check` | | `""` | Specific check IDs |
| `skip_check` | | `""` | Check IDs to skip |
| `output_format` | | `json` | Output format |

### terrascan — IaC policy scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `scan_type` | | `all` | Scan type |
| `iac_dir` | | `.` | IaC directory |
| `severity` | | `""` | Severity filter |
| `output_format` | | `json` | Output format |

## Intelligence Tools

### analyze-target — Target profile analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |

### create-attack-chain — AI attack chain generation
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `objective` | | `comprehensive` | Objective type |

### smart-scan — AI-driven smart scan
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `objective` | | `comprehensive` | Objective type |
| `max_tools` | | `5` | Max tools to use |

---

## New in v0.7.5

Tools added or aliased in v0.7.5, bringing total from 83 to 131.

## API Security

### api_schema_analyzer — API schema extraction and analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | API base URL |
| `methods` | | `GET,POST,PUT,DELETE,PATCH` | HTTP methods to probe |
| `headers` | | `{}` | Custom headers (JSON dict) |
| `additional_args` | | `""` | Extra flags |

### graphql_scanner — GraphQL endpoint vulnerability scanner
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | GraphQL endpoint URL |
| `additional_args` | | `""` | Extra flags |

### api_fuzzer — API endpoint fuzzing
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `url` | ✅ | — | API base URL |
| `wordlist` | | `""` | Custom wordlist |
| `methods` | | `GET,POST` | HTTP methods to test |
| `additional_args` | | `""` | Extra flags |

## Database Assessment

### postgresql — PostgreSQL security assessment
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target IP/hostname |
| `port` | | `5432` | PostgreSQL port |
| `username` | | `""` | Username |
| `password` | | `""` | Password |
| `database` | | `""` | Database name |
| `query` | | `""` | SQL query to execute |
| `additional_args` | | `""` | Extra flags |

## Network Packet Analysis

### tcpdump — Packet capture and analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | ✅ | — | Network interface |
| `filter` | | `""` | BPF filter expression |
| `count` | | `0` | Packet count (0=unlimited) |
| `output_file` | | `""` | Output PCAP path |
| `additional_args` | | `""` | Extra flags |

### tshark — Wireshark CLI packet analyzer
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `interface` | | `""` | Capture interface |
| `input_file` | | `""` | PCAP file to analyze |
| `display_filter` | | `""` | Display filter |
| `fields` | | `""` | Field extraction |
| `additional_args` | | `""` | Extra flags |

## OSINT & Reconnaissance

### bbot — OSINT automation
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `target` | ✅ | — | Target domain/IP |
| `modules` | | `""` | Module list |
| `output_dir` | | `""` | Output directory |
| `additional_args` | | `""` | Extra flags |

## Binary Analysis & Reverse Engineering

### libc — libc database lookup
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `symbol` | | `""` | Symbol name to look up |
| `function` | | `""` | Function name |
| `address` | | `""` | Known address |
| `build_id` | | `""` | Build ID |
| `additional_args` | | `""` | Extra flags |

## Forensics

### bulk_extractor — Digital forensic media analysis
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `image_file` | ✅ | — | Disk image path |
| `output_dir` | | `/tmp/bulk_extractor` | Output directory |
| `additional_args` | | `""` | Extra flags |

### scalpel — File carving and data recovery
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `image_file` | ✅ | — | Disk image path |
| `output_dir` | | `/tmp/scalpel` | Output directory |
| `config` | | `""` | Config file |
| `additional_args` | | `""` | Extra flags |

## Container Security

### falco — Container runtime threat detection
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `rule` | | `""` | Specific rule |
| `output_format` | | `json` | Output format |
| `additional_args` | | `""` | Extra flags |

## Web Fuzzing & Discovery

### qsreplace — Query string parameter replacement
| Param | Required | Default | Description |
|-------|----------|---------|-------------|
| `urls` | ✅ | — | URLs or file with URLs |
| `search` | | `""` | Search pattern |
| `replace` | | `""` | Replacement value |
| `additional_args` | | `""` | Extra flags |
