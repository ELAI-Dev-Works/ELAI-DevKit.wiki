## 📥 Installation

### Quick Install

#### Windows

1. **Download the Repository**
   ```powershell
   git clone https://github.com/ELAI-DevWorks/ELAI-DevKit.git
   cd ELAI-DevKit
   ```

   Or download as ZIP and extract.

2. **Run Installation Script**
   ```powershell
   .\install\win\uv.bat
   .\install\win\python.bat
   ```

3. **Launch the Application**
   ```powershell
   .\run.bat
   ```

#### Linux/macOS

1. **Clone the Repository**
   ```bash
   git clone https://github.com/ELAI-DevWorks/ELAI-DevKit.git
   cd ELAI-DevKit
   ```

2. **Install Prerequisites**
   ```bash
   chmod +x install/linux_mac/*.sh
   ./install/linux_mac/uv.sh
   ./install/linux_mac/python.sh
   ```

3. **Run the Application**
   ```bash
   ./run.sh
   ```

### Manual Installation

If you prefer manual setup:

1. **Install Python 3.11+**
   - Windows: Download from [python.org](https://python.org)
   - Linux: `sudo apt install python3.11` or `sudo dnf install python3.11`
   - macOS: `brew install python@3.11`

2. **Install uv (Fast Python Package Installer)**
   ```bash
   # Windows
   powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

   # Linux/macOS
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

3. **Create Virtual Environment**
   ```bash
   uv venv
   ```

4. **Activate Virtual Environment**
   ```bash
   # Windows
   .venv\Scripts\activate

   # Linux/macOS
   source .venv/bin/activate
   ```

5. **Install Dependencies**
   ```bash
   uv pip install -r requirements.txt
   ```

6. **Launch**
   ```bash
   python launch.py
   ```

### Verification

After installation, verify everything works:

```bash
python diagnostic/check_tools.py
```

You should see output like:
```
[PASS] Python 3.11+ detected
[PASS] Found uv: uv 0.6.11
[PASS] Found node: v22.17.0
[PASS] Found npm: 10.9.2
```
