# WiFi Fix - Technical Documentation & Troubleshooting

> 💡 **Quick commands:** Use `../wifi <command>` for all operations.
>
> 📖 **New user?** See [../README.md](../README.md) for quick start guide.

## Problem Summary

Your laptop (Lenovo V15 G4 with MediaTek MT7921 WiFi adapter) loses internet connection when connected to your home TP-Link router, but works fine with mobile hotspot and office WiFi.

## Root Causes Identified

1. **WiFi Power Management** - Your WiFi adapter enters power-saving mode and disconnects
2. **Driver Issues** - MT7921 driver has known power management resume failures
3. **Docker Network Conflict** - Docker bridge network overlaps with home network (192.168.0.0/24)
4. **Signal Fluctuation** - WiFi signal drops significantly over time

## Evidence from Diagnostics

- ✓ Gateway ping successful (192.168.0.1)
- ✗ Internet ping failed (8.8.8.8) - 100% packet loss
- ✗ Power Management: ON (should be OFF)
- ✗ WiFi signal drops from -46 dBm to -66 dBm
- ✗ Kernel errors: `mt7921e PM: failed to resume async: error -110`

## Solution

### Quick Fix (Immediate)

```bash
cd "/home/atul/Downloads/wifi error"
sudo ./wifi fix
sudo systemctl restart NetworkManager
# Reconnect to WiFi
./wifi verify
```

### Complete Fix (Recommended)

```bash
cd "/home/atul/Downloads/wifi error"
sudo ./wifi fix
sudo reboot
# After reboot
./wifi verify
```

## What the Fix Does

1. **Disables WiFi Power Management** - Prevents adapter from sleeping
2. **Creates Persistent Configuration** - Fix survives reboots
3. **Optimizes WiFi Driver** - Disables problematic ASPM and power saving
4. **Fixes Docker Network Conflict** - Moves Docker to non-conflicting IP range
5. **Configures NetworkManager** - Sets power save to disabled

## Available Commands

The `wifi` script provides all functionality:

| Command | Description |
|---------|-------------|
| `./wifi status` | Quick WiFi status at a glance |
| `./wifi verify` | Full verification (creates timestamped logs) |
| `./wifi fix` | Applies all fixes (requires sudo) |
| `./wifi monitor` | Continuous monitoring with alerts |
| `./wifi setup` | Install monitoring as systemd service (requires sudo) |
| `./wifi remove` | Uninstall monitoring service (requires sudo) |
| `./wifi analyze` | Analyze logs to identify patterns and trends |
| `./wifi diagnostics` | Collect detailed system information |
| `./wifi logs <type>` | View logs (alerts/monitor/latest/list) |
| `./wifi help` | Show detailed help |

## After Applying the Fix

Your home WiFi should work properly without dropping. The fix addresses:
- Internet connectivity issues
- Random disconnections
- Slow/unstable connections
- Power management problems

## Monitoring WiFi Connectivity

Since you're experiencing intermittent connectivity issues, use the monitoring tools to track when failures occur:

### Manual Verification (Run Anytime)

```bash
./wifi verify
```

Each verification:
- Starts with a **quick status snapshot** (🟢/🟡/🔴 overall status, signal, power mgmt)
- Runs detailed checks for all connectivity aspects
- Creates timestamped logs in `wifi_logs/` directory

This two-part format means you can quickly scan logs to see the state when each was created, then dive into details if needed.

### Automatic Monitoring (Recommended)

The monitoring service checks connectivity every 5 minutes and:
- ✓ Logs all connectivity checks
- ✓ Sends desktop alerts when WiFi fails
- ✓ Runs full verification on failures
- ✓ Tracks consecutive failures

**Setup Automatic Monitoring:**

```bash
sudo ./wifi setup
```

**Monitor Commands:**

```bash
# View live monitoring logs
sudo journalctl -u wifi-monitor -f

# View alert log (failures only)
./wifi logs alerts

# View full monitor log
./wifi logs monitor

# Check monitor status
sudo systemctl status wifi-monitor

# Stop monitoring
sudo systemctl stop wifi-monitor

# Disable automatic monitoring
sudo systemctl disable wifi-monitor

# Completely remove service
sudo ./wifi remove
```

### Manual Monitoring (Alternative)

Run the monitor in your terminal:

```bash
./wifi monitor
```

Press `Ctrl+C` to stop. All logs are saved to `wifi_logs/`.

### Log Analysis

After collecting some monitoring data, analyze the logs to identify patterns:

```bash
./wifi analyze
```

**The analysis shows:**

- **Failure Statistics**: Total alerts, time between failures, monitoring period
- **Failure Breakdown**: What's failing (gateway, internet, DNS, signal)
- **Time Patterns**: When failures occur (hour of day)
- **Signal Strength Trends**: Average, best, worst signal levels
- **Power Management Status**: Whether PM is properly disabled
- **Smart Recommendations**: Specific actions based on your failure patterns

**Example Output:**

```
=== FAILURE ANALYSIS ===
Total Alerts: 12
First Failure: 2025-12-18 01:30:00
Last Failure: 2025-12-18 08:15:00
Monitoring Period: 6h 45m
Average Time Between Failures: 37 minutes

--- Failure Breakdown ---
Gateway Unreachable: 10
Internet Failures: 8
DNS Failures: 2
Weak Signal Warnings: 5

--- Failures by Hour of Day ---
08:00 - 08:59: 4 failures
01:00 - 01:59: 3 failures
```

This helps identify if failures are:
- **Time-based** (specific hours of day)
- **Frequency-based** (every X minutes)
- **Signal-related** (weak signal correlates with failures)
- **Router-related** (gateway failures vs internet failures)

## Understanding Log Format

Verification logs include both quick status and detailed checks:

### Example: Failure State

```
=======================================
WiFi Fix Verification
Started at: 2025-12-18 14:30:45
=======================================

=== Current WiFi Status ===

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 OFFLINE - 2025-12-18 14:30:45
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SSID:          TP-Link_382A
Signal:        -66 dBm (Fair)
Power Mgmt:    ⚠ ON
Gateway:       ✗ 192.168.0.1
Internet:      ✗ 8.8.8.8
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

=== Detailed Verification ===

[1/5] Checking WiFi Power Management...
✗ FAIL: Power management is still ON

[2/5] Checking Network Connectivity...
✗ FAIL: Cannot reach gateway (192.168.0.1)
...
```

### Example: Good State

```
=== Current WiFi Status ===

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟢 ONLINE - 2025-12-18 15:00:00
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SSID:          TP-Link_382A
Signal:        -52 dBm (Good)
Power Mgmt:    ✓ OFF
Gateway:       ✓ 192.168.0.1
Internet:      ✓ 8.8.8.8
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**Quick triage tip:** Scan multiple logs at once:
```bash
grep -A 8 "Current WiFi Status" wifi_logs/wifi_verification_*.log
```

## Troubleshooting

If the issue persists after applying the fix:

1. **Check Fix Status**
   ```bash
   ./wifi verify
   ```

2. **Manually Disable Power Management**
   ```bash
   sudo iwconfig wlp2s0 power off
   ```

3. **Check Logs**
   ```bash
   journalctl -u NetworkManager -n 50 --no-pager
   dmesg | grep -i mt7921
   ```

4. **Router Settings** - Check if your router has:
   - Power saving features (disable them)
   - Client isolation (disable for this device)
   - Firmware updates available

## Why Office WiFi and Mobile Hotspot Work

- **Office WiFi** - Likely has stronger signal and different power management policies
- **Mobile Hotspot** - Operates at higher power, closer proximity, fewer clients

Your home router may have weaker signal at your laptop's location, triggering aggressive power management.

## Prevention

After applying the fix, your laptop will:
- Keep WiFi adapter always active (slight battery impact)
- Maintain stable connection to home router
- Work consistently across all WiFi networks

## Technical Details

- **WiFi Chip**: MediaTek MT7921 802.11ax
- **Driver**: mt7921e
- **Interface**: wlp2s0
- **OS**: Ubuntu 24.04.3 LTS (Kernel 6.14.0-37)
- **Home Router**: TP-Link (SSID: TP-Link_382A)

---

**Need Help?** If the issue continues after applying fixes, the problem may be:
1. Router firmware issue (update router)
2. WiFi interference (change router channel)
3. Hardware problem (test with Live USB)
