# Internet Monitor for AllStarLink ASL3+

[![CI](https://github.com/hardenedpenguin/internet_monitor_rb/actions/workflows/ci.yml/badge.svg)](https://github.com/hardenedpenguin/internet_monitor_rb/actions/workflows/ci.yml)

A robust internet connectivity monitoring service for AllStarLink mobile nodes that automatically detects internet connection status and provides local audio announcements.

## Features

- Automatic connectivity monitoring with configurable check intervals
- Comprehensive connectivity testing (ping and DNS)
- Local audio announcements via AllStarLink
- Automatic log rotation
- Network recovery attempts
- Systemd service integration

Announcements are spoken with `asl-tts` (Piper) from the AllStarLink `asl3-tts` package, which is installed automatically as a dependency. Rendering takes a few seconds (longer on a Raspberry Pi), so expect a short pause between a connectivity change being logged and the node speaking.

## Installation

Download and install the latest release:

```bash
cd /tmp
wget https://github.com/hardenedpenguin/internet_monitor_rb/releases/download/v1.0.9/internet-monitor_1.0.9-1_all.deb
sudo dpkg -i internet-monitor_1.0.9-1_all.deb
sudo apt-get install -f  # Fix any dependency issues
```

Prebuilt `.deb` files are attached to [GitHub Releases](https://github.com/hardenedpenguin/internet_monitor_rb/releases). Pushing a git tag named `v*` (for example `v1.0.9`) builds the package from `debian/changelog` and publishes that tag as a release with the binary attached.

## Configuration

On install, `apt` prompts for your **AllStarLink node number** (required). You can change it later with:

```bash
sudo dpkg-reconfigure internet-monitor
```

For noninteractive installs, pass the node number in the environment:

```bash
sudo DEBIAN_FRONTEND=noninteractive NODE_NUMBER=YOUR_NODE apt-get install -y internet-monitor
```

Preseeding works too:

```bash
echo "internet-monitor internet-monitor/node-number string YOUR_NODE" | sudo debconf-set-selections
sudo apt-get install -y internet-monitor
```

The config file is `/etc/internet-monitor.conf`. After a successful install the service is enabled and started automatically. To manage it manually:

```bash
sudo systemctl status internet-monitor
sudo systemctl restart internet-monitor
```

## Configuration Options

- `NODE_NUMBER`: Your AllStarLink node number (required; set during `apt install` or `dpkg-reconfigure`)
- `CHECK_INTERVAL`: How often to check connectivity in seconds (default: 180, minimum: 30)
- `PING_HOSTS`: Space-separated list of servers to ping (default: "1.1.1.1 8.8.8.8 208.67.222.222"). Each target must be a hostname or address using only letters, digits, `.`, `:`, `_`, `%`, `+`, or `-`, and must not begin with `-`.
- `DNS_TEST_HOST`: Hostname used for DNS resolution checks (default: "google.com"). Uses the same character rules as `PING_HOSTS`.
- `TTS_VOICE`: Piper voice for `asl-tts -v` (a model in `/var/lib/piper-tts` or an asl3-tts 3.x preset such as `male`/`female`); empty uses the default voice
- `TTS_SPEED`: Piper length scale for `asl-tts -l` (asl3-tts 3.0+); above `1.0` is slower, e.g. `1.3`; empty uses the voice's speed
- `LOG_FILE`: Path to log file (default: "/var/log/internet-monitor.log")
- `ASTERISK_CLI`: Path to Asterisk CLI executable (default: "/usr/sbin/asterisk")
- `MAX_LOG_SIZE`: Maximum log file size in bytes before rotation (default: 10485760 = 10MB)
- `LOG_RETENTION`: Number of rotated log files to keep (default: 5)

Upgrades keep your existing `/etc/internet-monitor.conf`. To set a voice or speed after upgrading from a release that shipped sound files, add `TTS_VOICE=` and/or `TTS_SPEED=` lines yourself; a leftover `SOUND_DIR` line is ignored.

## Service Management

```bash
sudo systemctl start internet-monitor    # Start the service
sudo systemctl stop internet-monitor     # Stop the service
sudo systemctl enable internet-monitor   # Enable auto-start on boot
sudo systemctl status internet-monitor   # Check service status
```

## Security

This application has been hardened against command injection vulnerabilities. All system commands use safe argument arrays instead of string interpolation. Configuration values are validated before use. Connectivity checks invoke `ping` with a `--` separator so targets cannot be parsed as extra flags.

## Troubleshooting

### Service won't start
- Check that `/etc/internet-monitor.conf` exists and has a valid `NODE_NUMBER`
- Verify required commands are available: `ping`, `systemctl`, `ip`
- Check systemd logs: `journalctl -u internet-monitor -n 50`

### Audio not playing
- Verify Asterisk is running: `systemctl status asterisk`
- Check that `asl3-tts` is installed and `/usr/bin/asl-tts` exists
- Look for `asl-tts failed` warnings in `/var/log/internet-monitor.log`
- Verify node number is correct in configuration

### Network reconnection not working
- Ensure NetworkManager is installed and active
- Check that the service has necessary permissions
- Review logs for specific error messages

## License

This project is licensed under the GNU General Public License v3.0.

## Development

```bash
make syntax   # Ruby syntax check
make build    # Build the .deb (output in parent directory)
make lint     # Build and run lintian
make clean    # Remove build artifacts
```
