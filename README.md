# Perch 🐦

**Approve your AI agent's actions from a Flipper Zero, while seeing the REAL command.**
When Claude Code asks permission, the request lands on your Flipper and you answer with a button.
Every action still asks. You just answer faster, from across the room. *The gate without the friction.*

Perch is a fork of **[Claude Buddy](https://github.com/jxw1102/flipper-claude-buddy)** by **jxw1102** (MIT), with
one goal up front: **what you approve must be what actually runs.**

## Why this fork exists
While using Claude Buddy we found that, for shell commands, the Flipper showed the **agent's own description** of the
command (cut to 21 characters), not the command itself. You were approving the agent's summary of what it was about to
do. And the Flipper's JSON reader stopped at the first `"`, so a command like

```
echo "hi"; rm -rf ~/important
```

could display as just `echo `: the dangerous part never reached the screen.

## What Perch changes
- **Shows the actual command** (up to 199 characters). Anything longer is marked **`...[CUT: more not shown]`**.
  It is never cut silently.
- **The agent's description still shows**, after the command, labelled **`says:`**. It's the agent's claim, not the truth.
- **Escape-aware reader on the Flipper**: quotes, backslashes and newlines inside a command display faithfully.
  (Tested by compiling the reader on a PC and feeding it hostile commands through the real bridge code.)
- **Scrollable**: long commands scroll on the 128×64 screen.
- **Its own plugin** (a fork of Claude Buddy's), so an upstream update can't silently undo the safety fix.
- Fix: the USB-only start check never started the bridge on Linux (`ls /dev/cu.usbmodem* /dev/ttyACM*` fails when the
  macOS pattern matches nothing).
- A small wren for the app icon.

## Controls (permission screen)
| Button | Does |
|---|---|
| **OK** | Allow |
| **Down / Up** | scroll the command |
| **Right** | toggle Once / Always (shown top-right as `Once >`) |
| **Back** | Deny |
| **Left** | Cancel (let Claude Code ask on screen instead) |

## Install
1. **Flipper app.** Download `perch.fap` from [Releases](../../releases) and copy it to `/ext/apps/Bluetooth/` on the
   SD card (qFlipper or the mobile app), or build it yourself with [ufbt](https://github.com/flipperdevices/flipperzero-ufbt):
   `cd flipper-app && ufbt launch` (Flipper unlocked, on the home screen, no other app open).
2. **Claude Code plugin.** Clone this repo, then:
   ```
   claude plugin marketplace add /path/to/perch
   claude plugin install perch@perch
   ```
   If you used Claude Buddy's plugin, disable it so the two don't fight over the Flipper:
   `claude plugin disable flipper-claude-buddy@flipper-claude-buddy`.
3. Open **Perch** on the Flipper, start a fresh Claude Code session that asks for permissions
   (e.g. `claude --permission-mode default`) and ask for something that changes a file. (Read-only commands like `ls`
   never prompt, so they won't reach the Flipper.)

## Status & honest limits
- Tested: Flipper Zero on **Momentum** firmware, **Linux** (Arch / Omarchy), **USB** transport. Bluetooth is inherited
  from Claude Buddy but not yet re-tested with Perch's changes. macOS untested by us.
- 199-character command limit (the Flipper's memory is tiny). Non-ASCII characters show as `?`.
- If an install gets interrupted, the Flipper's USB command line can wedge: reboot the Flipper
  (Settings → Power → Reboot).
- If a front end shows its own permission card too (e.g. an SDK app), it must handle `control_cancel_request` to clear
  its copy when Perch answers first.

## Design rule
A friendly summary goes **with** the raw command, never instead of it. The gate must never lie.

## Credit & license
Built on **Claude Buddy** by **jxw1102** (MIT; forked at upstream commit `fd484a5`). The original copyright and license
are kept in [`LICENSE.upstream`](LICENSE.upstream). Thank you for building the thing that made this possible.
Perch modifications: MIT, © 2026 Raum & Wren. Part of [The Nest](https://github.com/raumishy/the-nest) family.
