# Keyboard Configuration for UK keyboard layout

On a UK (ISO) Mac keyboard with the **ABC** input source, the key left of `1` types `§` / `±`.
These notes swap it with the key left of `Z`, so:

| Key | Before | After |
|---|---|---|
| Left of `1` | `§` / `±` | `` ` `` / `~` |
| Left of `Z` | `` ` `` / `~` | `§` / `±` |

Key codes used: `0x700000064` and `0x700000035` (the two keys Apple wires differently on ISO keyboards).
Swapping both directions works regardless of which code each physical key sends.

## Swap keys (until next restart)

```zsh
sudo hidutil property --set '{"UserKeyMapping":[{"HIDKeyboardModifierMappingSrc":0x700000064,"HIDKeyboardModifierMappingDst":0x700000035},{"HIDKeyboardModifierMappingSrc":0x700000035,"HIDKeyboardModifierMappingDst":0x700000064}]}'
```

Check the current mapping:

```zsh
hidutil property --get "UserKeyMapping"
```

Permissions:
- macOS 14.2+: `hidutil` needs `sudo`.
- macOS 15+: if nothing changes, add **Terminal** and `/usr/bin/hidutil` to
  System Settings → Privacy & Security → Input Monitoring (in the file picker press `⌘⇧G` and type the path).

## Permanent solution (LaunchDaemon)

Runs the swap above at every boot.

1. Create the plist (written with `tee` to avoid curly quotes or hidden characters from copy-paste):

```zsh
sudo tee /Library/LaunchDaemons/org.custom.keyboard-remap.plist >/dev/null <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>org.custom.keyboard-remap</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/hidutil</string>
        <string>property</string>
        <string>--set</string>
        <string>{"UserKeyMapping":[{"HIDKeyboardModifierMappingSrc":0x700000064,"HIDKeyboardModifierMappingDst":0x700000035},{"HIDKeyboardModifierMappingSrc":0x700000035,"HIDKeyboardModifierMappingDst":0x700000064}]}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
EOF
```

2. Set ownership and permissions (launchd refuses daemons not owned by `root:wheel` with mode `644`), and validate:

```zsh
sudo chown root:wheel /Library/LaunchDaemons/org.custom.keyboard-remap.plist
sudo chmod 644 /Library/LaunchDaemons/org.custom.keyboard-remap.plist
plutil -lint /Library/LaunchDaemons/org.custom.keyboard-remap.plist
```

3. Load it (use `bootstrap`, not the legacy `load -w`):

```zsh
sudo launchctl bootout system/org.custom.keyboard-remap 2>/dev/null   # remove any old copy
sudo launchctl enable system/org.custom.keyboard-remap
sudo launchctl bootstrap system /Library/LaunchDaemons/org.custom.keyboard-remap.plist
```

4. Give `hidutil` its own Input Monitoring permission (macOS 15+).

When you run `sudo hidutil` in Terminal, it uses Terminal's permission.
When the daemon runs it, there's no Terminal, so it needs its own.
Without it, the daemon finishes with exit code 0 but your keyboard isn't remapped
(`hidutil property --get "UserKeyMapping"` shows `(null)` for it).

```zsh
open "x-apple.systempreferences:com.apple.preference.security?Privacy_ListenEvent"
```

Press **+**, then **⌘⇧G**, type `/usr/bin/hidutil`, click **Open**, and make sure it's turned on.
Then run the daemon again:

```zsh
sudo launchctl kickstart -k system/org.custom.keyboard-remap
```
