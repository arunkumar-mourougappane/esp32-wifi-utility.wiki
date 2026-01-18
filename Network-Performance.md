# Network Performance Testing

The ESP32 WiFi Utility includes professional-grade tools for testing network performance, including bandwidth (iPerf) and latency/jitter analysis.

## Latency & Jitter Analysis

The Latency module provides advanced network quality testing.

### Features

- **Multiple Protocols**: UDP Echo, TCP Connect, HTTP Request.
- **Metrics**: Min/Max/Avg latency, Jitter, Packet Loss.
- **Quality Score**: Overall network quality calculation (0-100).

### Usage

```bash
# Basic UDP echo test (default target Google DNS)
latency test

# Test specific host
latency test 192.168.1.1

# TCP connection test
latency test tcp

# HTTP response test
latency test http
```

### Visual Feedback (Feather S3 TFT)

- 🔵 **Cyan**: Test in progress
- 🟢 **Green**: Success
- 🔴 **Red**: Failure
- 🟡 **Yellow**: Warning (high latency)

---

## iPerf Bandwidth Testing

Measure network throughput using standard iPerf3 compatibility.

### Client Mode

Run performance test against an iPerf server.

```bash
# TCP Test (10s duration)
iperf client tcp <server-ip>

# UDP Test (15s duration, 10Mbps bandwidth)
iperf client udp <server-ip> 5201 15 10
```

### Server Mode

Accept connections from other iPerf clients.

```bash
# Start TCP Server
iperf server tcp

# Start TCP Server on custom port
iperf server tcp 8080
```

### Web Interface

Both Latency and iPerf testing can be controlled via the **Analysis** menu in the Web Interface.
Page: `http://<device-ip>/iperf` or `http://<device-ip>/latency`
