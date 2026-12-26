<div align="center">

<img width="2048" height="768" alt="HyenaCracker_ Noir Password Recovery" src="https://github.com/user-attachments/assets/fa62cabd-72a8-4611-b10c-debfe8557716" />

 
# 🐾 HyenaCracker v1.0.0

</div>

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D4?logo=windows&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.0.0-8A2BE2)
![Setup](https://img.shields.io/badge/Setup-Portable%20%7C%20Zero--Setup-2ea44f)
![GPU](https://img.shields.io/badge/GPU-hashcat%208.1.0-orange)
![RAR](https://img.shields.io/badge/RAR-UnRAR%207.30.0-blue)
![Status](https://img.shields.io/badge/Status-Stable-success)

### 🔐 Portable Windows Password Recovery for ZIP, RAR & PDF

**HyenaCracker** is a Windows desktop tool for recovering forgotten or lost passwords on encrypted **ZIP**, **RAR**, and **PDF** files.

It combines a simple graphical interface with wordlist attacks, hashcat GPU acceleration, and CPU recovery. The portable release contains everything needed to run it — **no installation, Python, WinRAR, or separate hashcat setup required**.

> 🧩 **Software-only release:** This download contains compiled software and bundled third-party tools. Source code is not included.
>
> ⚠️ **Use responsibly:** Only recover passwords for files you own or are explicitly authorized to access. You are responsible for complying with applicable laws.

---

# 📥 Download

**Release asset:** [HyenaCracker-Portable-win64.zip](https://github.com/MiSFiT-SeCuRiTY/HyenaCracker/releases/)

| | |
|---|---|
| 📦 **Download size** | 110,493,843 bytes (~105 MB) |
| 💽 **Extracted size** | ~165 MB |
| 🔑 **SHA-256** | `37CB304ADC115D31A5EA3EDD4E30F548C2A722DF25E67A7AEEA2EB24B42B108C` |

---

# 📦 What's Included

```text
HyenaCracker-Portable\
├─ HyenaCracker.exe      The application
├─ README.txt            Quick-start guide
├─ UnRAR.exe             UnRAR 7.30.0 (CPU RAR recovery)
├─ UnRAR-License.txt     UnRAR license
└─ hashcat\              hashcat 8.1.0 (GPU recovery)
   ├─ hashcat.exe
   ├─ modules\
   ├─ OpenCL\
   └─ rules\             Bundled hashcat rule files
```

> 💡 Keep `hashcat\` and `UnRAR.exe` in the same folder as `HyenaCracker.exe` so the app can find them automatically.

---

# 🚀 Quick Start

1. 📥 Download `HyenaCracker-Portable-win64.zip`.
2. 📂 Extract the **entire archive** to a normal writable folder such as Desktop or Documents.
3. 📁 Open the extracted `HyenaCracker-Portable` folder.
4. 🖱️ Double-click **`HyenaCracker.exe`**.
5. 🛡️ If Windows SmartScreen appears, click **More info → Run anyway**.
6. 🎯 In the app:
   - Click **Browse** under **Target File** and choose your encrypted file.
   - Click **Browse** under **Password List** and choose your wordlist.
   - Leave **GPU (hashcat)** checked for GPU recovery, or uncheck it for CPU recovery.
   - Click **START**.

📊 Progress, candidate passwords, speed, attempts, ETA, and hardware usage appear live in the **Live Monitor**.

---

# 🖥️ Using the Main Window

### 🎯 Target File

- Click **Browse** to select an encrypted **ZIP**, **RAR**, or **PDF**.
- Or drag and drop the target file anywhere onto the app window.
- HyenaCracker automatically detects the format and encryption type.
- The **Format** row displays the detected archive format and encryption method.

### 🔑 Password List

- Click **Browse** to select a `.txt` wordlist.
- Or drag and drop a `.txt` file onto the app window.
- Wordlists can be large; size, entry count, duplicate count, and detected encoding are shown automatically.
- Use one password candidate per line. Blank lines are skipped.

### ⚔️ Recovery Modes

HyenaCracker offers three recovery modes:

| Mode | What it does |
|---|---|
| 📖 **Dictionary** | Checks every wordlist entry against the target. Works in both GPU and CPU mode. |
| 🧬 **Rule-Based** | Applies a hashcat rule file to each wordlist entry to generate variations. **Requires GPU/hashcat mode.** |
| 🎭 **Pattern (Mask)** | Tries passwords matching a hashcat mask pattern. **Requires GPU/hashcat mode.** |

#### 🧬 Using Rule-Based Mode

1. Select **Rule-Based** from the **Mode** list.
2. A rule-file field appears.
3. Paste the full path to a hashcat `.rule` file.
4. Rule examples are included in `hashcat\rules\` (for example `hashcat\rules\best66.rule`).
5. Keep **GPU (hashcat)** checked and click **START**.

#### 🎭 Using Pattern (Mask) Mode

1. Select **Pattern (Mask)** from the **Mode** list.
2. A mask field appears.
3. Enter a hashcat mask, for example:
   - `?l?l?l?l?d?d` → four lowercase letters followed by two digits
   - `?u?l?l?l?l?d?d?d` → uppercase, lowercase letters, and digits
   - `?a?a?a?a?a?a` → six characters from the full character set
4. Keep **GPU (hashcat)** checked and click **START**.
5. If the mask is left blank, the app uses `?a?a?a?a?a?a` by default.

> 💡 Rule-Based and Pattern (Mask) modes rely on hashcat. If hashcat is unavailable or **GPU (hashcat)** is unchecked, use **Dictionary** mode for CPU recovery.

### ⚡ GPU (hashcat)

- **Checked** → uses the bundled hashcat with a compatible GPU.
- **Unchecked** → uses CPU recovery.
- If hashcat is missing or no compatible GPU is available, HyenaCracker falls back to CPU behavior.

### 🎮 Recovery Controls

| Button | Function |
|---|---|
| ▶️ **START** | Begins recovery using the selected target, wordlist, mode, and device option. |
| ⏸️ **PAUSE** | Pauses CPU recovery temporarily. |
| ▶️ **RESUME** | Continues a paused CPU recovery. |
| ⏹️ **STOP** | Stops the current recovery attempt. Stopping or cancelling a CPU run saves progress as a session. |

> ℹ️ GPU recovery runs inside hashcat. Pause/Resume are intended for CPU recovery; use **STOP** to cancel a GPU run.

### 📊 Live Monitor

The Live Monitor updates while recovery runs and shows:

- 🟢 **Status** — Idle, Running, Paused, Stopping, etc.
- 📈 **Progress bar**
- 🔢 **Attempts** — tested candidates out of total wordlist entries
- 🚀 **Speed** — candidates tested per second
- ⏱️ **Elapsed time**
- ⏳ **ETA** — estimated time remaining
- 🖥️ **CPU usage**
- 🎮 **GPU device** detected by hashcat
- 👁️ **Current candidate password** — masked by default

### 🙈 Password Masking

By default, the current candidate shown in the Live Monitor is partially masked (for example `p******d`) to make shoulder-surfing and screenshots safer. This can be disabled in **Settings**.

---

# 🎉 Results & Reports

When recovery finishes, the **Result** section shows the status:

- ✅ **RECOVERED** — password found
- ❌ **Password list exhausted — not found**
- ⏹️ **Cancelled**
- ⚠️ **Unsupported**, **Corrupted**, or **Error** with details

If a password is recovered:

- 🔑 The recovered password appears in the Result field.
- 📋 Click **Copy** to copy it to the clipboard.
- 📄 Click **Export Report** to save a `.txt` or `.csv` report.

Reports include the target name, detected format and encryption, recovery mode, wordlist name, attempts, elapsed time, speed, status, and password field.

> 🔒 For privacy, the password is written as `<hidden>` unless you explicitly enable password storage in **Settings**.

---

# 💾 Recovery Sessions

Open **Sessions** from the top bar to view saved recovery sessions.

Each session stores:

- 🎯 Target file path
- 🔑 Wordlist path
- 📌 Status
- 🔢 Attempts completed
- 📅 Date and time saved
- 🆔 Session ID

### ▶️ Resume a Session

1. Click **Sessions** in the main window.
2. Select a session row.
3. Click **Resume Selected**.
4. HyenaCracker loads the target and wordlist and resumes from the saved wordlist position.
5. Click **START** to continue recovery.

### 🗑️ Delete a Session

1. Select the session row.
2. Click **Delete Selected**.

> 💡 Keep the original target and wordlist files at their original paths so sessions can resume without missing-file errors.

---

# 📚 Batch Processing

Recover passwords from multiple files using one shared wordlist.

1. Select your wordlist in the main window first.
2. Click **Batch** in the top bar.
3. Click **Add Files** and select multiple ZIP, RAR, or PDF files.
4. Optionally select a row and click **Remove Selected**.
5. Click **Start Batch**.

The table shows each file's **Name**, **Format**, **Status**, and recovered **Password**. Files are processed one at a time in **Dictionary** mode, automatically using GPU when hashcat is available and CPU otherwise.

- ⏹️ **Stop** stops the current batch.
- ❌ **Close** exits the batch window.

> ℹ️ Batch mode always uses Dictionary recovery. Use the main window for Rule-Based or Pattern (Mask) recovery.

---

# ⚙️ Settings

Open **Settings** from the top bar to adjust recovery behavior.

| Setting | Description |
|---|---|
| 🧵 **CPU threads** | Number of worker threads used during CPU recovery. Defaults to about half of available logical processors. |
| ⚡ **hashcat dir** | Folder containing `hashcat.exe`. Auto-filled from the bundled hashcat folder; change only for a custom install. |
| 🗜️ **unrar path** | Path to `UnRAR.exe`. Auto-filled from the bundled UnRAR; change only for a custom install. |
| 🙈 **Mask current candidate password in monitor** | Hides the middle of candidate passwords in the Live Monitor. Enabled by default. |
| 💾 **Store recovered passwords in session history** | Off by default. When off, exported reports show the password as `<hidden>`. Enable only if you want recovered passwords included in exported reports. |

Click **Save** to apply and persist settings.

---

# 📁 Supported Formats

| Format | Encryption Support | Recommended Mode |
|---|---|---|
| 🗜️ **ZIP** | WinZip AES (128/192/256-bit), ZipCrypto | GPU or CPU; use CPU for ZipCrypto if GPU reports unsupported |
| 📦 **RAR** | RAR5 AES-256 and RAR4 encrypted archives | GPU or CPU; CPU uses bundled UnRAR |
| 📄 **PDF** | Password-protected PDF files | GPU or CPU |

> 💡 If a particular file reports **Unsupported** in GPU mode, try unchecking **GPU (hashcat)** to use the CPU engine.

---

# 💻 System Requirements

- 🪟 **OS:** 64-bit Windows 10 or Windows 11
- 🔲 **CPU:** 64-bit processor
- 💽 **Disk space:** ~165 MB after extraction
- 🔓 **Permissions:** No administrator rights required
- 🐍 **Dependencies:** No Python, WinRAR, or external hashcat installation needed

### 🎮 GPU Mode Requirements

GPU mode requires:

- A compatible NVIDIA, AMD, or Intel GPU
- Current graphics drivers installed from the GPU manufacturer
- OpenCL support provided by those drivers

Graphics drivers are not included in the zip. If GPU mode fails or no device is found, update your graphics drivers or uncheck **GPU (hashcat)** to use CPU recovery.

---

# 🔐 Privacy & Your Data

- 🖥️ All recovery is performed locally on your PC.
- 👤 No account or online service is required.
- 📡 No archives, wordlists, or passwords are uploaded by HyenaCracker.
- 💾 Settings and sessions are saved in:

```text
%APPDATA%\HyenaCracker\settings.json
%APPDATA%\HyenaCracker\sessions\
```

- 🧳 The portable folder does not contain your settings or recovery history.
- 🗑️ To uninstall, close the app and delete the extracted folder. To erase saved settings and session history, also delete `%APPDATA%\HyenaCracker`.

---

# 🛠️ Troubleshooting

### 🛡️ Windows SmartScreen blocked the app

The executable is not code-signed. If you downloaded it from this release page, click **More info → Run anyway**.

### 🚨 Antivirus warning

Password-recovery software may trigger heuristic warnings. Only download from the official release page.

### ⚡ GPU mode fails or no GPU is found

- Install or update NVIDIA, AMD, or Intel graphics drivers.
- Restart the app after updating drivers.
- Uncheck **GPU (hashcat)** to continue on CPU.

### 🔍 hashcat or UnRAR not found

- Extract the complete zip again.
- Keep `hashcat\` and `UnRAR.exe` next to `HyenaCracker.exe`.
- Or set custom paths in **Settings**.

### 🧬 Rule-Based or Mask mode does nothing useful

- Make sure **GPU (hashcat)** is checked.
- Confirm `hashcat\hashcat.exe` exists in the portable folder.
- For Rule-Based mode, paste the full path to a valid `.rule` file.

### 📚 Batch says wordlist is missing

Select a wordlist in the main window before opening **Batch**.

### ⚠️ Unsupported or corrupted file

The file may use an unsupported encryption type, be damaged, or not be a valid ZIP/RAR/PDF. Check **Format** row for details.

---

# ✅ Verify Your Download

- 📁 **File:** `HyenaCracker-Portable-win64.zip`
- 📦 **Size:** 110,493,843 bytes (~105 MB)
- 🔑 **SHA-256:** `37CB304ADC115D31A5EA3EDD4E30F548C2A722DF25E67A7AEEA2EB24B42B108C`

---

# 📜 Third-Party Components

- ⚡ **hashcat 8.1.0** — GPU recovery engine; MIT license. License included in `hashcat\docs\license.txt`.
- 🗜️ **UnRAR 7.30.0** — CPU RAR verification tool; included unmodified. License terms in `UnRAR-License.txt`.

Other bundled libraries remain the property of their respective owners.

---

<div align="center">

🐾 **HyenaCracker v1.0.0**  
🔐 Recover your own archives. 🗜️📦📄  
💻 Windows x64 • 📦 Portable • ⚡ GPU-ready

</div>
