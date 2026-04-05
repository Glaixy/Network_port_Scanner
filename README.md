# Port Scanner GUI

A simple, fast, and lightweight **multi-threaded network port scanner** with a clean Tkinter GUI.

Scan any target (IP address or hostname) for open ports in a custom range and view real-time results.

---

## ✨ Features

- Multi-threaded scanning (100 concurrent threads for speed)
- Real-time progress bar
- Automatically detects common services (FTP, SSH, HTTP, HTTPS, MySQL, RDP, etc.)
- Clean and minimal Tkinter interface
- Start / Stop scan support
- Works with both IP addresses and hostnames
- No external dependencies

---

## 🛠 Requirements

- Python 3.6 or higher
- Only built-in Python modules:
  - `socket`
  - `threading`
  - `queue`
  - `tkinter` (with `ttk`)

---

## 🚀 How to Run

### 1. Save the Code
Save the provided code as **`portscanergui.py`**

### 2. Run in VS Code Terminal (Recommended)

```bash
# Open VS Code terminal (Ctrl + `)
cd path\to\your\folder

# Run the program
python portscanergui.py

On Linux or macOS, use:
python3 portscanergui.py
The GUI window will open immediately.

📖 Usage

Enter the Target (example: 192.168.1.1 or example.com)
Set Start Port (default: 1)
Set End Port (default: 1024)
Click Start to begin scanning
Watch the progress bar and open ports appearing in real-time
Click Stop to cancel the scan anytime


📁 Project Structure

port-scanner-gui/
├── portscanergui.py     ← Main Python file (Scanner + GUI)
└── README.md            ← This file

📝 License

This project is released under the [MIT License](https://opensource.org/licenses/MIT).
