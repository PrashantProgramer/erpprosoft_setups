# ERP Pro Soft — Software Setups

Direct downloads for Windows and macOS setups. Click any link below to start downloading immediately.

## Downloads

| Product | Windows | macOS (Apple Silicon — M1/M2/M3/M4) | macOS (Intel) |
| --- | --- | --- | --- |
| [**Shopiling**](./Shopiling/) | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Shopiling/Shopiling_setup_windows.exe"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download Shopiling for Windows"></a> | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Shopiling/Shopiling-Pro-2.0-macOS-AppleSilicon-arm64.app.zip"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download Shopiling for Mac Apple Silicon"></a> | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Shopiling/Shopiling-Pro-2.0-macOS-Intel-x64.app.zip"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download Shopiling for Mac Intel"></a> |
| [**Pathocare**](./Pathocare/) | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare_setup_windows.exe"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download Pathocare for Windows"></a> | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare-Pro-2.0.0-macOS-AppleSilicon-arm64.app.zip"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download Pathocare for Mac Apple Silicon"></a> | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare-Pro-2.0.0-macOS-Intel-x64.app.zip"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download Pathocare for Mac Intel"></a> |
| [**easySETU**](./easySETU/) | <a href="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/easySETU/EasySetu_Setup_windows.exe"><img src="https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/assets/download-button.svg" width="140" alt="Download easySETU for Windows"></a> | _Coming soon_ | _Coming soon_ |

## Windows Installation
1. Click **Download (.exe)** for your product above.
2. Run the downloaded setup file and follow the on-screen wizard.

## macOS Installation
1. Click **Download (.app.zip)** matching your Mac chip (Apple Silicon or Intel).
2. Double-click the `.zip` file to extract the `.app` bundle.
3. Move the `.app` into your `Applications` folder and open it.

## Quick Install via Command Line

### Shopiling
**macOS (Terminal — auto-detects Apple Silicon or Intel):**
```bash
ARCH=$([ "$(uname -m)" = "arm64" ] && echo "AppleSilicon-arm64" || echo "Intel-x64") && curl -fL "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Shopiling/Shopiling-Pro-2.0-macOS-${ARCH}.app.zip" -o /tmp/Shopiling.app.zip && ditto -x -k /tmp/Shopiling.app.zip /Applications && xattr -cr /Applications/Shopiling.app && rm -f /tmp/Shopiling.app.zip && open /Applications/Shopiling.app
```
**Windows (PowerShell):**
```powershell
$f="$env:TEMP\Shopiling_setup_windows.exe"; iwr "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Shopiling/Shopiling_setup_windows.exe" -OutFile $f; Start-Process $f
```

### Pathocare
**macOS (Terminal — auto-detects Apple Silicon or Intel):**
```bash
ARCH=$([ "$(uname -m)" = "arm64" ] && echo "AppleSilicon-arm64" || echo "Intel-x64") && curl -fL "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare-Pro-2.0.0-macOS-${ARCH}.app.zip" -o /tmp/Pathocare.app.zip && ditto -x -k /tmp/Pathocare.app.zip /Applications && xattr -cr "/Applications/Pathocare Pro.app" && rm -f /tmp/Pathocare.app.zip && open "/Applications/Pathocare Pro.app"
```
**Windows (PowerShell):**
```powershell
$f="$env:TEMP\Pathocare_setup_windows.exe"; iwr "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/Pathocare/Pathocare_setup_windows.exe" -OutFile $f; Start-Process $f
```

### easySETU
**Windows (PowerShell):**
```powershell
$f="$env:TEMP\EasySetu_Setup_windows.exe"; iwr "https://raw.githubusercontent.com/PrashantProgramer/erpprosoft_setups/main/easySETU/EasySetu_Setup_windows.exe" -OutFile $f; Start-Process $f
```


