---
name: adb-screenshot
description: Take a screenshot from a connected Android device via adb and attach it to the conversation. Use this skill whenever the user wants to capture, see, or check what's on their Android device screen — even if they just say "show me the screen", "what's on the device", or "take a screenshot".
allowed-tools:
  - Bash
  - Read
---

# Android Device Screenshot

Capture a screenshot from a connected Android device and load it into the conversation so you can see what's on screen.

## Steps

### 1. Capture and pull

Run these two commands separately.

**Capture:**
```bash
MSYS_NO_PATHCONV=1 adb shell 'screencap /sdcard/screenshot_tmp.png'
```

**Pull and clean up:**

Determine the user's Downloads folder and pull with a timestamped filename:

```bash
MSYS_NO_PATHCONV=1 TIMESTAMP=$(date +%Y%m%d_%H%M%S) && FILENAME="screenshot_${TIMESTAMP}.png" && MSYS_NO_PATHCONV=1 adb pull /sdcard/screenshot_tmp.png "${USERPROFILE}\Downloads\${FILENAME}" && MSYS_NO_PATHCONV=1 adb shell 'rm /sdcard/screenshot_tmp.png'
```

> **Windows note**: Use `${USERPROFILE}\Downloads\` with backslashes. Forward-slash paths with spaces (like `$HOME/Downloads/`) can fail with `adb pull` on Windows.
>
> **macOS/Linux alternative**: Use `"$HOME/Downloads/${FILENAME}"` instead.

The saved path will be `<Downloads>/screenshot_YYYYMMDD_HHMMSS.png`.

### 2. Attach to conversation

Use the Read tool to open the saved PNG file. Claude Code is multimodal and can view images directly.

### 3. Respond

Briefly describe what you see on screen. If the user asked a specific question, answer it. Otherwise just confirm the screenshot was taken and where it was saved.

## Troubleshooting

- **`screencap` usage error**: Do NOT use the `-p` flag — some devices don't support it. The `.png` extension is enough.
- **`adb: command not found`**: Try common full paths:
  - Windows: `"$LOCALAPPDATA/Android/Sdk/platform-tools/adb"`
  - macOS: `~/Library/Android/sdk/platform-tools/adb`
- **`no devices/emulators found`**: No device connected or USB debugging not enabled.
- **Path conversion errors** (e.g., `/sdcard/` becomes `C:/Program Files/Git/sdcard/`): This happens in Git Bash on Windows. Prefix each `adb` call with `MSYS_NO_PATHCONV=1`.
