# WiFi Fix Tool

Simple tool to fix and monitor WiFi connectivity issues on your Lenovo V15 G4 with MediaTek MT7921.

## Quick Start

### First Time Setup

```bash
# 1. Apply the fix (one-time)
sudo ./wifi fix
sudo reboot

# 2. After reboot, verify it's working
./wifi verify

# 3. Setup automatic monitoring (optional)
sudo ./wifi setup
```

### Daily Use

```bash
./wifi status    # Quick check - see status at a glance
./wifi verify    # Full check - when you have issues
./wifi analyze   # View patterns - after collecting logs
```

## All Commands

| Command | Description | Requires sudo? |
|---------|-------------|----------------|
| `./wifi status` | Quick WiFi status check | No |
| `./wifi verify` | Full verification with logging | No |
| `./wifi fix` | Apply WiFi fixes | **Yes** |
| `./wifi monitor` | Start monitoring (foreground) | No |
| `./wifi setup` | Setup automatic monitoring | **Yes** |
| `./wifi remove` | Remove monitoring service | **Yes** |
| `./wifi analyze` | Analyze logs for patterns | No |
| `./wifi diagnostics` | Collect detailed system diagnostics | No |
| `./wifi logs <type>` | View logs (alerts/monitor/latest/list) | No |
| `./wifi help` | Show detailed help | No |

## What It Fixes

- WiFi power management issues (adapter going to sleep)
- MediaTek MT7921 driver problems
- Docker network conflicts with home network
- Unstable WiFi connections

## Documentation

- **Technical Guide**: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) - Complete technical documentation, troubleshooting, and analysis examples

## File Structure

```
wifi error/
├── wifi                    # All-in-one script - everything you need!
├── README.md               # This file (quick start)
├── .gitignore              # Git ignore file (excludes logs)
├── config/
│   └── wifi-monitor.service
├── docs/
│   └── TROUBLESHOOTING.md  # Technical documentation
└── wifi_logs/              # All logs stored here (git-ignored)
    ├── wifi_alerts.log
    ├── wifi_monitor.log
    └── wifi_verification_*.log
```

**Just 1 script to remember:**
- `wifi` - Does everything (status, verify, fix, monitor, analyze, setup, remove, diagnostics)

## Troubleshooting

### WiFi not working after reboot?

```bash
./wifi status                              # Check current state
sudo systemctl restart NetworkManager      # Restart WiFi
./wifi verify                              # Verify again
```

### Want to see what's happening?

```bash
./wifi logs alerts     # See failure alerts
./wifi logs monitor    # See monitoring log
./wifi logs latest     # See latest verification
./wifi analyze         # Analyze all patterns
```

### Monitor not working?

```bash
sudo systemctl status wifi-monitor         # Check service status
sudo journalctl -u wifi-monitor -f         # View live logs
```

### Want to remove monitoring?

```bash
sudo ./wifi remove                         # Completely uninstall service
```

This will:
- Stop the monitoring service
- Disable it from starting on boot
- Remove the systemd service file
- Clean up completely

You can reinstall anytime with `sudo ./wifi setup`

## Need Help?

Run `./wifi help` for detailed command information.
