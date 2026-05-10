# CTF Workflows

Generate step-by-step CTF exploitation workflows using the `ctf` subcommand:

```bash
python3 hexstrike.py ctf --category <category> --difficulty <level> [options]
```

## Categories & Steps

### Web (web)
```
 1. automated_reconnaissance  Automated web recon and tech detection
 2. source_code_analysis      Source code and comment analysis
 3. directory_enumeration     Multi-tool directory/file enumeration
 4. parameter_discovery       Parameter discovery and testing
 5. vulnerability_scanning    Automated vulnerability scanning
 6. manual_testing            Manual testing of discovered vectors
 7. exploitation              Exploit discovered vulnerabilities
 8. flag_extraction           Extract and validate flag
```

### Pwn / Binary Exploitation (pwn)
```
 1. binary_reconnaissance     Binary analysis and protection identification
 2. static_analysis           Static analysis with multiple tools
 3. dynamic_analysis          Dynamic analysis and debugging
 4. vulnerability_identification  Identify exploitable vulnerabilities
 5. exploit_development       Develop exploit payload
 6. local_testing             Test exploit locally
 7. remote_exploitation       Execute against remote target
 8. post_exploitation         Post-exploitation and flag extraction
```

### Cryptography (crypto)
```
 1. cipher_identification     Identify cipher type and properties
 2. key_space_analysis        Analyze key space and weaknesses
 3. automated_attacks         Launch automated cryptographic attacks
 4. mathematical_analysis     Mathematical analysis of cipher properties
 5. frequency_analysis        Statistical and frequency analysis
 6. known_plaintext           Known/chosen plaintext attacks
 7. implementation_analysis   Analyze implementation for weaknesses
 8. solution_verification     Verify and extract flag
```

### Forensics (forensics)
```
 1. initial_triage            Initial evidence triage and classification
 2. file_carving              File carving and extraction
 3. steganalysis              Steganography detection and analysis
 4. metadata_analysis         Metadata and hidden data analysis
 5. disk_analysis             Disk and filesystem analysis
 6. memory_analysis           Memory forensics analysis
 7. network_analysis          Network traffic analysis
 8. correlation               Correlation and reconstruction
```

### Reverse Engineering (re)
```
 1. initial_analysis          Initial binary analysis and identification
 2. static_analysis           Static reverse engineering
 3. dynamic_analysis          Dynamic analysis and debugging
 4. deobfuscation             Deobfuscation and unpacking
 5. algorithm_reconstruction  Algorithm reverse engineering
 6. patching                  Binary patching and modification
 7. key_extraction            Key and credential extraction
 8. solution_verification     Verify and document solution
```

### Miscellaneous (misc)
```
 1. initial_triage            Initial challenge triage and classification
 2. recon                     General reconnaissance and information gathering
 3. tool_selection            Tool selection and preparation
 4. exploitation              Execute exploitation strategy
 5. analysis                  Results analysis and interpretation
 6. refinement                Refine approach based on findings
 7. solution                  Develop and verify solution
 8. documentation             Document methodology and findings
```

### OSINT (osint)
```
 1. passive_recon             Passive reconnaissance and OSINT gathering
 2. social_media              Social media investigation
 3. domain_analysis           Domain and infrastructure analysis
 4. breach_data               Breached data and credential analysis
 5. geolocation               Geolocation and physical intelligence
 6. correlation               Intelligence correlation
 7. reporting                 Intelligence report generation
```

### Cloud (cloud)
```
 1. cloud_enumeration         Cloud resource enumeration
 2. permission_analysis       Permission and IAM analysis
 3. storage_audit             Storage bucket and database audit
 4. container_analysis        Container and orchestration analysis
 5. secret_discovery          Secret and credential discovery
 6. privilege_escalation      Privilege escalation testing
 7. data_exfiltration         Data exfiltration simulation
```

## Usage Examples

```bash
# Basic web challenge
python3 hexstrike.py ctf --category web

# Hard pwn challenge with target
python3 hexstrike.py ctf --category pwn --difficulty hard --target 10.10.10.10

# Crypto challenge with name and points
python3 hexstrike.py ctf --category crypto --name "RSA Oracle" --points 500

# Forensics with description
python3 hexstrike.py ctf --category forensics --difficulty easy \
  --description "A memory dump from a compromised server"
```

## Workflow Categories Quick Reference

| Category | Difficulty Levels | Steps |
|----------|-----------------|-------|
| web | easy, medium, hard, insane | 8 |
| pwn | easy, medium, hard, insane | 8 |
| crypto | easy, medium, hard, insane | 8 |
| forensics | easy, medium, hard, insane | 8 |
| re | easy, medium, hard, insane | 8 |
| misc | easy, medium, hard, insane | 8 |
| osint | easy, medium, hard, insane | 7 |
| cloud | easy, medium, hard, insane | 7 |
| mobile | easy, medium, hard, insane | 7 |
| hardware | easy, medium, hard, insane | 7 |
