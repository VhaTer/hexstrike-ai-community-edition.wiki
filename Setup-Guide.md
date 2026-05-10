# Setup Guide

## Prerequisites

- Python 3.10+
- Git
- Linux (recommended) or macOS
- ~10GB free disk for tools and wordlists

## Installation

```bash
git clone https://github.com/VhaTer/hexstrike-ai-community-edition.git
cd hexstrike-ai-community-edition

python3 -m venv hexstrike-env
source hexstrike-env/bin/activate
pip install -r requirements.txt
```

## Verifying Installation

```bash
# Check the CLI works
python3 hexstrike.py --version

# List all available tools
python3 hexstrike.py tools

# Check which binaries are installed
python3 hexstrike.py validate
```

## Installing External Tools

Many tools require external binaries. Install them via your package manager:

```bash
# Essential tools
sudo apt install nmap masscan nikto whatweb hydra gobuster dirb hashcat john sqlmap

# Web fuzzing
sudo apt install ffuf wfuzz
pip install dalfox arjun

# WiFi (requires wireless card with monitor mode)
sudo apt install aircrack-ng hcxdumptool mdk4 wifite

# Binary analysis
sudo apt install gdb radare2 binwalk foremost steghide exiftool
pip install ropper pwntools one-gadget

# Cloud
pip install prowler checkov
```

Check what's missing at any time:

```bash
python3 hexstrike.py validate
python3 hexstrike.py validate --verbose  # Show full paths
```

## Running the Server

```bash
# Default: http://127.0.0.1:8888
python3 hexstrike.py serve

# Custom bind
python3 hexstrike.py serve --host 0.0.0.0 --port 8080

# Verify it's running
python3 hexstrike.py status
```

## AI Client Configuration

### Claude Desktop

```json
{
  "servers": {
    "hexstrike-ai": {
      "url": "http://127.0.0.1:8888/mcp",
      "type": "http"
    }
  }
}
```

### OpenCode

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "hexstrike-pulse": {
      "type": "remote",
      "url": "http://127.0.0.1:8888/mcp",
      "enabled": true
    }
  }
}
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `HEXSTRIKE_HOST` | `127.0.0.1` | HTTP server bind address |
| `HEXSTRIKE_PORT` | `8888` | HTTP server port |
| `HEXSTRIKE_DATA_DIR` | `data/` | Data directory for scans and results |
| `HEXSTRIKE_LOG_LEVEL` | `INFO` | Log level: DEBUG, INFO, WARNING, ERROR, CRITICAL |
