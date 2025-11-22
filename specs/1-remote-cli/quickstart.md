# Quick Start Guide: CodeSwipe Remote CLI Control

**Version**: 1.0.0
**Date**: 2025-11-21
**Prerequisites**: Python 3.11+, Flutter 3.x, Claude Code CLI

---

## Installation

### Host Agent (Python)

**Option 1: Install from PyPI (Recommended)**
```bash
pip install codeswipe
```

**Option 2: Install from source**
```bash
git clone https://github.com/yourusername/codeswipe.git
cd codeswipe/host-agent
pip install -r requirements.txt
python setup.py install
```

**Verify installation**:
```bash
codeswipe --version
# Output: CodeSwipe 1.0.0
```

### Mobile Client (Flutter)

**Install Flutter**:
Follow official guide: https://docs.flutter.dev/get-started/install

**Clone and build**:
```bash
git clone https://github.com/yourusername/codeswipe.git
cd codeswipe/mobile-client

# Get dependencies
flutter pub get

# Build for device
flutter build apk  # Android
flutter build ios  # iOS (requires macOS)

# Or run directly on connected device
flutter run
```

**Install on device**:
- Android: `build/app/outputs/flutter-apk/app-release.apk`
- iOS: Use Xcode to build and install

---

## Configuration

### Host Config File

Location: `~/.codeswipe/config.json`

Create if doesn't exist:

```json
{
  "websocket_port": 8765,
  "port_auto_increment": true,
  "qr_display_mode": "terminal",
  "session_timeout_hours": 24,
  "prompt_detection": {
    "pattern_timeout_seconds": 15,
    "silence_fallback": true
  }
}
```

**Configuration Options**:
- `websocket_port`: Default WebSocket port (8765)
- `port_auto_increment`: If true, increments port if occupied
- `qr_display_mode`: "terminal" (ASCII) or "gui" (if supported)
- `session_timeout_hours`: How long to keep offline sessions
- `prompt_detection.pattern_timeout_seconds`: Wait time before fallback
- `prompt_detection.silence_fallback`: Use silence as prompt indicator

### Mobile App Setup

1. Open CodeSwipe app
2. Grant camera permission (for QR code scanning)
3. Ensure phone and PC are on same network (or VPN)

---

## Usage

### Starting a Session

**On PC** (Host):

```bash
# Navigate to your project
cd /path/to/your/project

# Run CodeSwipe with Claude Code
codeswipe run claude

# Output:
# ✓ Starting CodeSwipe Agent...
# ✓ Session created: 12345678-1234-1234-1234-123456789012
# ✓ WebSocket server listening on ws://localhost:8765
#
# ╔══════════════════════════════════════════════════════════════╗
# ║                    CodeSwipe Connection                      ║
# ║                                                              ║
# ║  Scan this QR code with the CodeSwipe mobile app:          ║
# ║                                                              ║
# ║  ████████████████████████████████████████████████████████  ║
# ║  ████████████████████████████████████████████████████████  ║
# ║  ████ ▄▄▄▄▄ █▀█▀▄█▀▀█▀█ ▄ █ ▄█▀▀▄▀▄▀▀▀█▀▀█▀█▀▀▀▀█▀▀█▀████  ║
# ║  ████ █   █ █▀▀▀ ▀█▄ ▀▀ █▀▀ █ ▀ ▀█▀█▄▄ ▀▀█▀▀▀▀█▀▀█▀████  ║
# ║  ████████████████████████████████████████████████████████  ║
# ║                                                              ║
# ║  URL: ws://192.168.1.100:8765/ws?token=abc123def456...    ║
# ║                                                              ║
# ║  Waiting for mobile connection...                           ║
# ╚══════════════════════════════════════════════════════════════╝
```

**On Mobile**:

1. Open CodeSwipe app
2. Tap "Scan QR Code"
3. Point camera at QR code in terminal
4. App shows: "Connected to session at 192.168.1.100"
5. Status bar appears: "Online • Development • Active: 0, Total: 0"

### Running Claude Code

Execute any command that triggers Claude Code prompts:

```bash
# Example: Run a deployment script
cd my-project
codeswipe run claude -- deploy.sh

# Or: Use Claude Code directly
codeswipe run claude
# Then inside Claude Code:
# > Deploy to production?
# > 1. Deploy now (optimal)
# > 2. Always deploy to prod
# > 3. Skip deployment
```

### Responding to Prompts

When Claude Code shows options 1/2/3, you'll receive a mobile notification:

**Notification**:
> CodeSwipe: New decision waiting
> "Deploy to production?"

**Open app**, you'll see card:

```
╔════════════════════════════════════════╗
║  Deploy to production?                ║
║  Environment: production              ║
║  Impact: 12 files, staging server     ║
║  Waiting: 23 seconds                  ║
║  Events: 5 processed                  ║
╚════════════════════════════════════════╝
```

**Swipe Gestures**:
- **Swipe Right (→)**: Choose option 1 (execute)
- **Long-press + Swipe Right (→→)**: Choose option 2 (remember)
- **Swipe Left (←)**: Choose option 3 (skip)
- **Swipe Up (↑)**: Archive for later
- **Tap card**: View details (full command, option descriptions)

**Example**: Swipe right to deploy
- Animation shows card moving right
- Terminal shows: `y` (sent to Claude Code)
- Deployment proceeds
- App shows: "Card processed" and updates counts

### Managing Multiple Cards

If you have multiple pending decisions:

```
[Status Bar]
Online  Development  Active: 3, Total: 8  •  01:23:45

[Card Stack - 3D View]
╔═══════════════════╗    ╔═══════════════════╗
║  Card 1 (top)    ║    ║  Card 2           ║
║  Run tests?      ║    ║  Build docs?      ║
╚═══════════════════╝    ╚═══════════════════╝

   ╔═══════════════════╗
   ║  Card 3 (bottom) ║
   ║  Deploy to prod?  ║
   ╚═══════════════════╝
```

- New cards appear on top
- Processed cards move to bottom
- Tap status bar to see counts
- Swipe up to archive lower-priority cards

### Viewing Archived Cards

**To see archived cards**:
1. Tap menu icon (top right)
2. Select "Archived Cards"
3. Shows 2x2 grid of scaled-down cards
4. Tap any card to unarchive (returns to active stack)

### Session States

**Online** (Green badge):
- WebSocket connected
- Remote control active
- Can send swipe actions

**Offline** (Gray badge):
- Disconnected (network issue, app closed)
- WebSocket will auto-reconnect
- Status: "Reconnecting in 3s..."

**Fallback** (Orange badge):
- PTY fallback to manual mode
- Physical keyboard input only
- Manual terminal input required

### Disconnecting

**Normal disconnect**:
```bash
# Press Ctrl+C in terminal
codeswipe run claude
# ^C
# ✓ Session saved as offline
# ✓ Use `codeswipe reconnect` to resume
```

**Mobile disconnect**:
- Close app (session stays offline)
- Reopen app → automatically reconnects if session still online

### Troubleshooting

**Problem**: "Connection refused"
- **Cause**: Port 8765 occupied, auto-increment might have failed
- **Fix**: Edit `~/.codeswipe/config.json`, set different port

**Problem**: QR code not scanning
- **Cause**: Terminal too small, QR code truncated
- **Fix**: Maximize terminal window or increase font size
- **Alternative**: Copy URL manually from terminal output

**Problem**: Cards not appearing on mobile
- **Cause**: Firewall blocking WebSocket
- **Fix**: Allow port 8765 (or configured port) through firewall
- **Debug**: Check if `ws://localhost:8765` is accessible from phone

**Problem**: Swipe gestures not recognized
- **Cause**: Flutter gesture detector conflict
- **Fix**: Ensure app has gesture permissions
- **Debug**: Check logs for gesture detection errors

### Cleanup

**Remove old sessions**:
```bash
# List all sessions
codeswipe sessions list

# Delete specific session
codeswipe sessions delete 12345678-1234-1234-1234-123456789012

# Delete all offline sessions older than 30 days
codeswipe sessions cleanup --older-than 30d
```

### Example Workflow

**Full Example**:

```bash
# 1. Start session
$ cd my-python-project
$ codeswipe run claude
# QR code appears

# 2. Mobile: Scan QR
# App shows "Connected"

# 3. Inside Claude Code:
# > Run syntax check?
# > 1. Run check
# > 2. Always run check
# > 3. Skip

# 4. Mobile: Swipe right on card
# Terminal: "1" sent

# 5. Claude Code continues...

# 6. Mobile (hours later): App crashed
# 7. Reopen app
# 8. Auto-reconnects
# 9. Continue where you left off
```

---

## Next Steps

- Explore advanced features: Search archived cards, custom gestures
- Configure notifications: Sound, vibration, banner style
- Adjust session colors: Personalize light color schemes
- Set up multiple sessions: Manage different projects

## Support

- **GitHub Issues**: https://github.com/yourusername/codeswipe/issues
- **Documentation**: https://codeswipe.readthedocs.io
- **Discord**: https://discord.gg/codeswipe