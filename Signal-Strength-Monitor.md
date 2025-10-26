# Signal Strength Monitor

Real-time WiFi signal strength monitoring and analysis.

## Overview

The Signal Strength Monitor provides comprehensive real-time monitoring of WiFi signal strength (RSSI - Received Signal Strength Indicator) for both your connected network and nearby networks. Access via serial commands or web interface.

**Key Features:**
- Real-time signal monitoring in dBm
- Quality percentage and ratings
- Visual signal strength meters
- Nearby network scanning
- Continuous monitoring mode
- Web interface with auto-refresh

---

## Understanding Signal Strength

### RSSI Reference Guide

| RSSI (dBm) | Quality | Percentage | Performance |
|------------|---------|------------|-------------|
| -30 to -50 | **Excellent** | 100% | Optimal - Maximum speed and reliability |
| -50 to -60 | **Good** | 80-100% | Very good - Reliable connection |
| -60 to -70 | **Fair** | 60-80% | Adequate - May experience slowdowns |
| -70 to -80 | **Weak** | 40-60% | Marginal - Connection issues likely |
| -80 to -90 | **Very Weak** | 20-40% | Poor - Frequent disconnections |
| Below -90 | **Unusable** | <20% | Not reliable for use |

### What is RSSI?

**RSSI (Received Signal Strength Indicator)** measures the power of the WiFi signal your device receives, expressed in **dBm (decibels-milliwatts)**.

- **Logarithmic Scale**: Each 3 dBm change represents ~2x power difference
- **Negative Values**: More negative = weaker signal
- **Typical Range**: -30 dBm (excellent) to -90 dBm (unusable)

---

## Serial Commands

### View Current Signal

Display signal strength of your connected network:

```bash
> signal show
# or
> signal status
```

**Example Output:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Signal Strength Information
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Network:  HomeWiFi [CONNECTED]
RSSI:     -65 dBm
Quality:  70% (Fair)
Signal:   [████████████████████████████░░░░░░░░░░░░]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Information Displayed:**
- Network SSID with connection status
- RSSI value in dBm
- Quality percentage and rating
- Visual ASCII signal meter (40 characters)

### Scan Nearby Networks

Scan and display signal strength of all nearby WiFi networks:

```bash
> signal scan
```

**Example Output:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Nearby Networks Signal Strength
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 1. HomeWiFi                      -65 dBm   70%  Fair [CONNECTED]
    [████████████████████████████░░░░░░░░░░░░]
 2. NeighborNetwork               -72 dBm   56%  Weak
    [██████████████████████░░░░░░░░░░░░░░░░░░]
 3. CoffeeShop_Guest              -80 dBm   40%  Very Weak
    [████████████████░░░░░░░░░░░░░░░░░░░░░░░░]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Features:**
- Up to 20 networks displayed (strongest first)
- Shows SSID, RSSI, quality percentage, and rating
- Indicates which network you're connected to
- Visual signal meter for each network

### Continuous Monitoring

Start real-time signal monitoring with updates every 5 seconds:

```bash
> signal monitor
# or
> signal monitor start
```

**Example Output:**
```
Signal monitoring active. Press any key to stop.

[00:01:25] HomeWiFi: -65 dBm | 70% | Fair
          Signal: [███████░░░]
[00:01:30] HomeWiFi: -64 dBm | 72% | Fair
          Signal: [███████░░░]
[00:01:35] HomeWiFi: -66 dBm | 68% | Fair
          Signal: [███████░░░]
```

**Features:**
- Updates every 5 seconds
- Shows timestamp, SSID, RSSI, quality
- Compact visual meter (10 bars)
- Press any key to stop

**Stop Monitoring:**
```bash
> signal monitor stop
```

### Command Help

Display comprehensive help about signal commands:

```bash
> signal
```

Shows:
- Available commands and syntax
- Signal strength reference guide
- Usage tips and best practices
- RSSI interpretation guide

---

## Web Interface

### Access Signal Monitor

Navigate to: **`http://[device-ip]/signal`**

The web interface provides a graphical, auto-updating view of signal strength.

### Current Connection Panel

**Features:**
- Large, prominent RSSI display
- Network name and connection status
- Quality percentage and rating
- Color-coded signal strength
- Graphical 10-bar signal meter
- **Auto-refreshes every 3 seconds**

**Color Coding:**
- 🟢 **Green**: Excellent/Good (-30 to -60 dBm)
- 🟡 **Amber**: Fair/Weak (-60 to -80 dBm)
- 🔴 **Red**: Very Weak/Unusable (below -80 dBm)

### Nearby Networks Panel

**Features:**
- "Scan Networks" button
- Table view with sortable columns
- Shows all nearby networks
- Real-time signal data
- Connection indicators

**Table Columns:**
1. **Network** - SSID with [CONNECTED] badge
2. **Signal** - Graphical bar indicator (10 bars)
3. **RSSI (dBm)** - Numeric value, color-coded
4. **Quality** - Percentage and rating

**Usage:**
1. Click "Scan Networks" button
2. Wait 1-3 seconds for scan
3. Review table of nearby networks
4. Compare signal strengths

### Mobile Support

Fully responsive design works on:
- Desktop browsers
- Tablets
- Mobile phones
- Small screens

---

## Use Cases

### 1. Troubleshooting Connection Issues

**Problem:** Frequent disconnections or slow speeds

**Solution:**
```bash
> signal show
```

**Check:**
- RSSI below -70 dBm? Signal too weak
- Quality below 60%? Connection unstable
- Fluctuating values? Interference present

**Actions:**
- Move router closer
- Reposition device
- Change channel (see [Channel Analysis](Channel-Analysis))

### 2. Finding Optimal Location

**Problem:** Need best placement for device or router

**Solution:**
```bash
> signal monitor start
```

**Process:**
1. Start continuous monitoring
2. Move device to different locations
3. Watch RSSI changes in real-time
4. Find location with best signal
5. Stop monitoring

**Goal:** RSSI above -60 dBm, stable readings

### 3. Site Survey

**Problem:** Planning WiFi coverage for building

**Solution:**
```bash
> signal scan
```

**Process:**
1. Walk through different areas
2. Scan at each location
3. Record signal strengths
4. Identify dead zones
5. Map coverage areas

**Use Data:**
- Plan AP placement
- Identify coverage gaps
- Optimize network layout

### 4. Comparing Networks

**Problem:** Multiple networks available, which to use?

**Solution:**
```bash
> signal scan
```

**Process:**
1. Scan all nearby networks
2. Compare RSSI values
3. Consider quality ratings
4. Connect to strongest signal

**Tip:** Strongest signal ≠ always best (consider congestion)

### 5. Monitoring Stability

**Problem:** Intermittent connection issues

**Solution:**
1. Open web interface at `/signal`
2. Watch real-time updates
3. Monitor for drops or fluctuations
4. Document patterns

**Look For:**
- Sudden signal drops
- Regular fluctuations
- Time-based patterns
- Interference sources

---

## API Integration

### JSON API Endpoints

#### Get Current Signal

**Request:**
```
GET /signal/api?current=1
```

**Response:**
```json
{
  "connected": true,
  "ssid": "HomeWiFi",
  "rssi": -65,
  "quality": 70,
  "qualityText": "Fair",
  "timestamp": 12345678
}
```

#### Scan Networks

**Request:**
```
GET /signal/api?scan=1
```

**Response:**
```json
{
  "count": 3,
  "networks": [
    {
      "ssid": "HomeWiFi",
      "rssi": -65,
      "quality": 70,
      "qualityText": "Fair",
      "connected": true
    },
    {
      "ssid": "NeighborNetwork",
      "rssi": -72,
      "quality": 56,
      "qualityText": "Weak",
      "connected": false
    }
  ]
}
```

### Integration Example

**JavaScript:**
```javascript
// Get current signal
fetch('/signal/api?current=1')
  .then(response => response.json())
  .then(data => {
    console.log(`Connected to ${data.ssid}`);
    console.log(`Signal: ${data.rssi} dBm (${data.quality}%)`);
  });

// Scan networks
fetch('/signal/api?scan=1')
  .then(response => response.json())
  .then(data => {
    console.log(`Found ${data.count} networks`);
    data.networks.forEach(net => {
      console.log(`${net.ssid}: ${net.rssi} dBm`);
    });
  });
```

---

## Best Practices

### For Accurate Measurements

✅ **Do:**
- Take multiple readings
- Monitor over time for trends
- Test at different times of day
- Compare different locations
- Consider environmental factors

❌ **Don't:**
- Rely on single measurement
- Test during unusual conditions
- Ignore interference sources
- Compare different devices directly

### Signal Optimization Tips

**1. Device Placement**
- Avoid metal enclosures
- Keep away from walls
- Elevate off ground
- Clear line of sight to router

**2. Antenna Optimization**
- Use external antenna if available
- Orient properly (usually vertical)
- Avoid covering antenna
- Consider antenna upgrade

**3. Environmental Factors**
- Minimize obstructions
- Avoid interference sources
- Consider building materials
- Account for other devices

**4. Network Configuration**
- Choose optimal channel
- Reduce channel congestion
- Update router firmware
- Adjust transmission power

---

## Interpreting Results

### Excellent Signal (-30 to -50 dBm)

**Characteristics:**
- 100% quality
- Maximum throughput
- Stable connection
- No packet loss

**Typical In:**
- Same room as router
- Direct line of sight
- Minimal obstructions

**Performance:**
- Full WiFi speed capability
- Real-time applications perfect
- VoIP/streaming flawless

### Good Signal (-50 to -60 dBm)

**Characteristics:**
- 80-100% quality
- Very reliable
- Minimal issues

**Typical In:**
- Adjacent rooms
- Light walls between
- Within 30 feet

**Performance:**
- Near-maximum speed
- All applications work well
- Occasional minor fluctuations

### Fair Signal (-60 to -70 dBm)

**Characteristics:**
- 60-80% quality
- Adequate performance
- May experience slowdowns

**Typical In:**
- Multiple rooms away
- Heavier walls
- 30-50 feet distance

**Performance:**
- Reduced throughput
- Streaming may buffer
- VoIP acceptable

### Weak Signal (-70 to -80 dBm)

**Characteristics:**
- 40-60% quality
- Marginal performance
- Connection issues likely

**Typical In:**
- Far from router
- Multiple walls
- 50+ feet

**Performance:**
- Slow speeds
- Frequent buffering
- Unreliable for real-time apps

### Very Weak/Unusable (Below -80 dBm)

**Characteristics:**
- <40% quality
- Poor/no connection
- Frequent disconnects

**Typical In:**
- Edge of coverage
- Heavy obstructions
- Excessive distance

**Performance:**
- Not usable
- Constant disconnections
- Need signal improvement

---

## Troubleshooting

### Signal Fluctuates Rapidly

**Causes:**
- Normal WiFi behavior
- Environmental interference
- Moving objects
- Competing devices

**Solutions:**
- Monitor over longer period
- Look for patterns
- Check for interference sources
- Use continuous monitoring

### Cannot See Networks

**Causes:**
- Out of range
- 5GHz networks (ESP32 is 2.4GHz only)
- Hidden SSIDs
- Network disabled

**Solutions:**
- Move closer to networks
- Verify networks are active
- Check for hidden SSIDs
- Ensure proper antenna connection

### Signal Weaker Than Expected

**Causes:**
- Distance from router
- Obstructions (walls, furniture)
- Antenna issues
- Interference

**Solutions:**
- Move device closer
- Reposition for line of sight
- Check antenna connection
- Change channel to reduce interference

### Monitoring Stops Unexpectedly

**Causes:**
- Key pressed (normal behavior)
- Connection lost
- Device restarted

**Solutions:**
- Don't press keys during monitoring
- Check WiFi connection
- Restart monitoring if needed

---

## Technical Details

### Measurement Specifications

**RSSI Source:** ESP32 WiFi radio hardware  
**Update Rate:** 
- Serial monitoring: 5 seconds
- Web auto-refresh: 3 seconds
- On-demand: <100ms

**Accuracy:** ±2-3 dBm typical  
**Range:** -10 dBm to -100 dBm  
**Resolution:** 1 dBm

### Performance Impact

**Memory Usage:**
- SignalInfo structure: ~100 bytes per network
- Scan results: ~2KB for 20 networks
- Web page: ~8KB HTML/JavaScript

**CPU Usage:**
- Monitoring: <1%
- Network scan: 5-10% during scan
- Web updates: <2%

**Network Impact:**
- Scan time: 1-3 seconds
- Minimal traffic (<1KB per request)
- No impact on existing connections

---

## Related Features

### Complementary Tools

**[WiFi Scanning & Analysis](WiFi-Scanning-Analysis)**
- Discover available networks
- View detailed network information
- Encryption and channel details

**[Channel Analysis](Channel-Analysis)**
- Spectrum analysis
- Congestion detection
- Optimal channel recommendations

**[Performance Testing](Performance-Testing)**
- Latency measurements
- Throughput testing
- Network quality assessment

### Workflow Integration

**Typical Troubleshooting Flow:**
1. **Check Signal**: Use `signal show` to verify strength
2. **Scan Area**: Use `signal scan` to see alternatives
3. **Analyze Channels**: Use [Channel Analysis](Channel-Analysis)
4. **Test Performance**: Use [Performance Testing](Performance-Testing)
5. **Optimize**: Adjust based on findings

---

## Quick Reference

### Common Commands

```bash
# View current signal
> signal show

# Scan all networks
> signal scan

# Start monitoring
> signal monitor

# Stop monitoring
> signal monitor stop

# Get help
> signal
```

### Quick RSSI Guide

- **-50 dBm**: Excellent ✅
- **-60 dBm**: Good ✅
- **-70 dBm**: Fair ⚠️
- **-80 dBm**: Weak ❌
- **-90 dBm**: Unusable ❌

### Web Interface

- **Signal Monitor Page**: `http://[device-ip]/signal`
- **API - Current**: `http://[device-ip]/signal/api?current=1`
- **API - Scan**: `http://[device-ip]/signal/api?scan=1`

---

**Feature Version:** v4.2.1  
**Status:** Stable  
**Dependencies:** WiFi.h (ESP32 core)

---

[← Back to Home](Home) | [Next: Channel Analysis →](Channel-Analysis)