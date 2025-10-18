# botnet-httpx
Run distributed VPS scans using HTTPX and distribute the load to speed up scans

Botnet-httpx splits subdomain enumeration across your VPS infrastructure,
cutting scan time in half (or more) by running simultaneous HTTPX checks on distributed targets.

You can also scale into a cluster if you wanted too.

# Installation 

```
git clone https://github.com/yourusername/botnet-httpx.git
cd botnet-httpx
chmod +x botnet-httpx
```

Recommended to download and install my `bbsetup` script to avoid installing all scripts manually

```
https://github.com/bewgsy1/bbsetup
```

# Configuration 

Edit the script and update these variables to your vps

```
VPS_IP="YOUR.VPS.IP.HERE"          # Your VPS IP
VPS_USER="your_username"           # SSH username for VPS
SSH_KEY="~/.ssh/your_ssh_key"      # Path to your SSH private key
```

# Usage 

```
./botnet domain.com
```

This tool will

1. Run subfinder to enumerate subdomains 
2. Split results evenly between local and vps or vps to vps ( depending on your setup)
3. Send vps portion to remote server 
4. Run HTTPX scans in parallel on both 
5. Merge results into `~/results/domain.com/live.txt` 

# Performance 

With a single VPS there is more drain on HOST machine but its still faster. 
With two vps it's 50% faster speeds by distributing loads.

# Disclaimer 

This tool is for authorized security testing only. 
Ensure you have permission before scanning any domain. 
Unauthorized scanning is illegal.