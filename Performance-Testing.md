# Performance Testing

Network performance measurement and analysis tools in ESP32 WiFi Utility v4.2.0.

## Overview

ESP32 WiFi Utility provides comprehensive network performance testing including latency analysis, jitter detection, throughput measurement with iPerf integration, and quality assessment.

## Latency Testing

### Basic Latency Test

**Command:**

```bash
> latency test <host>
```

**Example:**

```bash
> latency test google.com
Testing latency to google.com...
Protocol: TCP connection test
Packets: 10, Timeout: 5000ms

Results:
Min: 12.3ms | Avg: 15.7ms | Max: 23.1ms
Jitter: 2.8ms | Loss: 0% | Quality: Excellent
Standard Deviation: 3.2ms
95th Percentile: 19.4ms
```

### Test Parameters

**Default Configuration:**

- **Packet Count**: 10 tests
- **Timeout**: 5000ms per test
- **Protocol**: TCP connection establishment
- **Ports**: DNS (53), HTTP (80), HTTPS (443)

**Why TCP Instead of ICMP:**

- ICMP often blocked by firewalls
- TCP more reliable for internet testing
- Tests actual connection establishment
- Works with most hosts

### Quality Assessment

**Grading Scale:**

**Excellent (<20ms avg, <2ms jitter)**

- Real-time applications supported
- VoIP, gaming perform well
- Video conferencing excellent
- Web browsing instant

**Good (20-50ms avg, <5ms jitter)**

- Video conferencing suitable
- Web browsing smooth
- Most applications work well
- Gaming may notice slight delay

**Fair (50-100ms avg, <10ms jitter)**

- Web browsing acceptable
- Video quality may degrade
- Gaming challenging
- VoIP usable with some delay

**Poor (>100ms avg, >10ms jitter)**

- Performance issues likely
- Video conferencing difficult
- Gaming problematic
- General connectivity concerns

### Statistical Measurements

**Metrics Provided:**

**Minimum Latency**

- Best case round-trip time
- Indicates optimal conditions
- Useful for capacity planning

**Average Latency**

- Typical performance
- Most important metric
- Used for quality grading

**Maximum Latency**

- Worst case observed
- Identifies peak delays
- Important for real-time apps

**Jitter**

- Variation in latency
- Critical for VoIP/streaming
- Lower is better
- Calculated as standard deviation

**Packet Loss**

- Percentage of failed tests
- Network reliability indicator
- 0% ideal, >5% concerning

**Standard Deviation**

- Latency consistency measure
- Lower means more predictable
- Important for stable connections

**95th Percentile**

- Typical "bad" latency
- Excludes extreme outliers
- Better than maximum for planning

### Continuous Monitoring

**Command:**

```bash
> latency monitor <host>
```

**Features:**

- Runs tests every 10 seconds
- Tracks changes over time
- Displays real-time results
- Press any key to stop

**Example:**

```bash
> latency monitor 8.8.8.8
Starting continuous latency monitoring...
Press any key to stop

[10:15:30] Avg: 15.2ms, Jitter: 2.1ms, Loss: 0%
[10:15:40] Avg: 16.8ms, Jitter: 3.2ms, Loss: 0%
[10:15:50] Avg: 14.5ms, Jitter: 1.8ms, Loss: 0%
...
```

### Latency Report

**Command:**

```bash
> latency report
```

**Generates:**

- Summary of recent tests
- Historical trends
- Performance statistics
- Network quality assessment

## iPerf Network Testing

### Server Mode

**Start iPerf Server:**

```bash
> iperf start server tcp 5201
```

**Features:**

- Listens for incoming connections
- Measures receive throughput
- Tracks multiple simultaneous clients
- Displays real-time statistics

**Example Output:**

```
iPerf3 server started on port 5201
Listening for connections...
Protocol: TCP
Buffer Size: 128KB

Clients can connect using:
iperf3 -c 192.168.1.100 -t 30

Waiting for connections...
```

### Client Mode

**Start iPerf Client:**

```bash
> iperf start client <host> tcp 5201 30
```

**Parameters:**

- `host`: Server IP or hostname
- `protocol`: tcp or udp
- `port`: Server port (default 5201)
- `duration`: Test duration in seconds

**Example:**

```bash
> iperf start client 192.168.1.1 tcp 5201 30
Running throughput test to 192.168.1.1:5201
Protocol: TCP | Duration: 30s | Parallel: 1

Testing...
[  5] 0.0-10.0 sec  12.5 MB  10.5 Mbps
[ 10] 10.0-20.0 sec  13.2 MB  11.1 Mbps
[ 15] 20.0-30.0 sec  12.8 MB  10.7 Mbps

Results:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Download: 45.2 Mbps
Upload: 23.1 Mbps
Retransmissions: 12
Average RTT: 15ms
Packet Loss: 0.05%
CPU Utilization: 45%
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### TCP vs UDP Testing

**TCP Testing:**

- Reliable delivery
- Flow control
- Measures actual throughput
- Affected by network conditions
- Retransmissions tracked

**UDP Testing:**

- Unreliable delivery
- No flow control
- Measures raw bandwidth
- Packet loss measured
- Useful for streaming apps

**Commands:**

```bash
# TCP test
> iperf start client 192.168.1.1 tcp 5201 30

# UDP test with 50 Mbps target
> iperf start client 192.168.1.1 udp 5201 30
```

### Bidirectional Testing

**Simultaneous Upload/Download:**

```bash
> iperf start client 192.168.1.1 tcp 5201 30
```

**Features:**

- Tests both directions
- Identifies asymmetric links
- Full-duplex capability test
- Realistic usage simulation

### iPerf Status

**Check Test Progress:**

```bash
> iperf status
```

**Shows:**

- Current test state
- Elapsed time
- Real-time throughput
- Connection details

### Stop iPerf Test

**Command:**

```bash
> iperf stop
```

**Actions:**

- Gracefully terminates test
- Displays final results
- Closes connections
- Frees resources

## Performance Metrics

### Throughput

**Typical ESP32 Performance:**

**TCP Throughput:**

- **Station Mode**: 10-20 Mbps
- **AP Mode**: 8-15 Mbps
- **Optimal Conditions**: Up to 25 Mbps
- **Limiting Factors**: CPU, WiFi driver, network

**UDP Throughput:**

- **Station Mode**: 15-25 Mbps
- **AP Mode**: 12-20 Mbps
- **Peak**: Up to 30 Mbps
- **Packet Loss**: <1% typical

### Latency

**Typical Values:**

**Local Network:**

- **Same Subnet**: 1-5ms
- **Through Router**: 5-15ms
- **Heavy Load**: 10-30ms

**Internet:**

- **ISP Gateway**: 10-20ms
- **Regional**: 20-50ms
- **International**: 50-200ms
- **Satellite**: 500-800ms

### Jitter

**Acceptable Ranges:**

- **VoIP**: <10ms ideal, <30ms acceptable
- **Video Streaming**: <20ms ideal, <50ms acceptable
- **Gaming**: <5ms ideal, <20ms acceptable
- **Web Browsing**: <100ms generally fine

### Packet Loss

**Impact Levels:**

- **0-1%**: Excellent, no noticeable impact
- **1-2.5%**: Good, minor quality reduction
- **2.5-5%**: Fair, noticeable degradation
- **5-10%**: Poor, significant problems
- **>10%**: Severe, unusable for real-time

## Web Interface Testing

### Latency Test Page

**Access:** `http://[device-ip]/latency`

**Features:**

- Form-based test configuration
- Target host input
- Start/stop controls
- Real-time results display
- Historical graph (future)

**Usage:**

1. Enter target host
2. Click "Start Test"
3. View real-time results
4. Review statistics

### iPerf Test Page

**Access:** `http://[device-ip]/iperf`

**Features:**

- Server mode toggle
- Client configuration form
- Protocol selection (TCP/UDP)
- Duration setting
- Results display

**Server Mode:**

1. Click "Start Server"
2. Share connection command
3. Monitor incoming connections
4. View throughput statistics

**Client Mode:**

1. Enter server details
2. Select protocol
3. Set test duration
4. Click "Start Test"
5. Monitor progress

### Analysis Dashboard

**Access:** `http://[device-ip]/analysis`

**Unified Testing Hub:**

- Quick access to all tests
- Recent test results
- Performance summary
- Recommendations

## Best Practices

### Latency Testing

**Recommendations:**

1. Test multiple hosts
2. Run tests at different times
3. Test during peak usage
4. Compare with baseline
5. Monitor trends over time

**Good Test Hosts:**

- Your router: 192.168.1.1
- ISP gateway (from traceroute)
- Google DNS: 8.8.8.8
- Cloudflare DNS: 1.1.1.1
- Your application server

### Throughput Testing

**Setup:**

1. Use wired client as iPerf server
2. Test ESP32 as client first
3. Then test ESP32 as server
4. Compare both directions
5. Test under load

**Optimization:**

- Clear area around ESP32
- Minimize distance to AP
- Use optimal channel
- Reduce interference
- Test at different times

### Interpreting Results

**Good Performance:**

- Latency <30ms
- Jitter <10ms
- Packet loss <1%
- Throughput >10 Mbps
- Consistent results

**Problem Indicators:**

- High latency (>100ms)
- High jitter (>30ms)
- Packet loss (>2%)
- Low throughput (<5 Mbps)
- Erratic results

## Troubleshooting

### High Latency

**Possible Causes:**

- Network congestion
- Poor signal strength
- Interference
- Distance to router
- ISP issues

**Solutions:**

- Move closer to AP
- Change WiFi channel
- Reduce interference sources
- Test during off-peak
- Contact ISP if persistent

### Packet Loss

**Causes:**

- Weak signal
- Interference
- Network congestion
- Hardware issues
- Router problems

**Solutions:**

- Check signal strength
- Optimize AP placement
- Update router firmware
- Test different channel
- Check for interference

### Low Throughput

**Causes:**

- WiFi congestion
- Distance/obstacles
- Old router/AP
- Incorrect configuration
- Interference

**Solutions:**

- Use 5GHz if available (requires different hardware)
- Optimize channel selection
- Reduce interference
- Upgrade router if old
- Check AP configuration

### iPerf Connection Fails

**Common Issues:**

- Firewall blocking port
- Incorrect IP address
- Server not running
- Network routing
- Port already in use

**Solutions:**

```bash
# Verify server running
> iperf status

# Check network connectivity
> latency test <server-ip>

# Try different port
> iperf start server tcp 5202
```

## Advanced Usage

### Automated Testing

**Scripted Tests:**

```bash
# Example test sequence
mode station
connect "NetworkName" "Password"
latency test 8.8.8.8
channel scan
channel recommend
```

### Performance Baseline

**Establish Baseline:**

1. Run tests in ideal conditions
2. Document results
3. Use for future comparison
4. Identify degradation early

**Regular Monitoring:**

- Weekly latency tests
- Monthly throughput tests
- After network changes
- When issues reported

---

[← Back to Home](Home) | [Next: API Reference →](API-Reference)
