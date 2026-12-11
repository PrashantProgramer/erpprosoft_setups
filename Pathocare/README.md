<p align="center">
  <img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/pathocare-icon.png" width="72" height="72" alt="Pathocare">
</p>
<h1 align="center">Pathocare</h1>

| Windows PC | Mac — Apple Silicon (M1–M4) | Mac — Intel |
| :---: | :---: | :---: |
| <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare_setup_windows.exe"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="160" alt="Download Pathocare for Windows"></a> | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare-Pro-2.0.0-macOS-AppleSilicon-arm64.app.zip"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="160" alt="Download Pathocare for Mac Apple Silicon"></a> | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare-Pro-2.0.0-macOS-Intel-x64.app.zip"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="160" alt="Download Pathocare for Mac Intel"></a> |

---

## Quick Install via Command Line

**macOS (Terminal — auto-detects Apple Silicon or Intel):**
```bash
ARCH=$([ "$(uname -m)" = "arm64" ] && echo "AppleSilicon-arm64" || echo "Intel-x64") && curl -fL "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare-Pro-2.0.0-macOS-${ARCH}.app.zip" -o /tmp/Pathocare.app.zip && ditto -x -k /tmp/Pathocare.app.zip /Applications && xattr -cr "/Applications/Pathocare Pro.app" && rm -f /tmp/Pathocare.app.zip && open "/Applications/Pathocare Pro.app"
```

**Windows (PowerShell):**
```powershell
$f="$env:TEMP\Pathocare_setup_windows.exe"; iwr "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare_setup_windows.exe" -OutFile $f; Start-Process $f
```

---

## Not sure which Mac you have?
Click the **Apple logo ()** in the top-left corner of your screen → **About This Mac**:
- If it says **Chip: Apple M1 / M2 / M3 / M4** → download **Mac — Apple Silicon (M1–M4)**.
- If it says **Processor: Intel** → download **Mac — Intel**.

## How to Install

### On Windows
1. Click **Download** under **Windows PC** above.
2. Double-click `Pathocare_setup_windows.exe` in your **Downloads** folder.
3. Follow the on-screen setup wizard.

### On Mac
1. Click **Download** matching your Mac chip above.
2. Open your **Downloads** folder and double-click the `.app.zip` file to extract `Pathocare Pro.app`.
3. Drag `Pathocare Pro.app` into your **Applications** folder and open it.

---

[← Back to all ERP Pro Soft setups](https://github.com/PrashantProgramer/erpprosoft_setups)
