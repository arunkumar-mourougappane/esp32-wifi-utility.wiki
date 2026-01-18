# Port Scanner

## Overview

The Port Scanner is a comprehensive network security auditing tool that scans target devices to discover open TCP ports and identify running services. This feature enables network administrators and security professionals to assess network security posture and identify potential vulnerabilities.

## Features

### Scan Types

The Port Scanner supports four different scan modes:

#### 1. **Common Ports Scan (Fast)**

- **Ports Scanned**: 16 most commonly used ports (21, 22, 23, 25, 53, 80, 443, etc.)
- **Duration**: ~10-30 seconds
- **Best For**: Quick security assessment

#### 2. **Well-Known Ports Scan**

- **Ports Scanned**: 1-1024 (IANA well-known ports)
- **Duration**: ~10-30 minutes
- **Best For**: Standard security audit

#### 3. **Custom Range Scan**

- **Ports Scanned**: User-defined range
- **Best For**: Targeted port analysis

#### 4. **All Ports Scan (Comprehensive)**

- **Ports Scanned**: 1-65535
- **Duration**: ~8-12 hours
- **Best For**: Complete security assessment

### Service Identification

The Port Scanner automatically identifies 25+ common services like HTTP, HTTPS, SSH, FTP, Telnet, MySQL, RDP, etc.

## Web Interface usage

Navigate to: **`http://<device-ip>/portscan`**

1. **Target IP**: Enter the IP address to scan (defaults to gateway).
2. **Scan Type**: Select Common, Well-Known, Custom, or All.
3. **Start Scan**: Click to begin.

The results table will show open ports and identified services in real-time.

## API Usage

The Port Scanner exposes a REST API:

- `GET /portscan/start?ip=<ip>&type=<type>`
- `GET /portscan/stop`
- `GET /portscan/status`

## Security Considerations

⚠️ **IMPORTANT**: Port scanning without authorization may be illegal.

- **Authorization**: Only scan devices you own or have permission to test.
- **Network Impact**: Port scanning generates traffic and may trigger IDS/IPS.
- **Legal**: Comply with all local laws and organizational policies.
