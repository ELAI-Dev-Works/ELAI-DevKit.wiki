## 📥 Installation

Welcome to the **ELAI-DevKit** installation guide. The toolkit provides automated scripts to make the setup process as smooth as possible on both Windows and Unix-based systems (Linux/macOS).

### 1. Clone the Repository

First, clone the repository to your local machine:
```bash
git clone https://github.com/ELAI-Dev-Works/ELAI-DevKit.git
cd ELAI-DevKit
```

### 2. Install Prerequisites (Optional but Recommended)

ELAI-DevKit requires **Python 3.11+** and the **uv** package manager as its core dependencies. **Node.js** and **Git** are also highly recommended for full functionality (especially for the Project Launcher and Web/NodeJS project modes).

If you don't have these installed, you can use the helper scripts located in the `install/` directory.

**For Windows:**
Navigate to the `install\win\` folder and run the desired `.bat` files. They utilize Windows Package Manager (`winget`) or provide direct download links:
- `uv.bat` - Installs the `uv` package manager (Crucial for fast dependency resolving).
- `python.bat` - Installs Python.
- `nodejs.bat` - Installs Node.js.
- `git.bat` - Installs Git.

**For Linux/macOS:**
Navigate to the `install/linux_mac/` folder and run the `.sh` scripts:
```bash
chmod +x install/linux_mac/*.sh
./install/linux_mac/uv.sh
./install/linux_mac/python.sh
./install/linux_mac/nodejs.sh
./install/linux_mac/git.sh
```

### 3. Check Environment and Setup

Once the prerequisites are installed, use the environment checking script. This script will automatically create a virtual environment (`.venv`), synchronize all required Python dependencies via `uv`, and run initial diagnostics to ensure everything is working correctly.

**For Windows:**
```cmd
check_environment.bat
```

**For Linux/macOS:**
```bash
chmod +x check_environment.sh
./check_environment.sh
```
*Note: This script will verify that `uv` is in your PATH, check for `node`/`npm`, create the `.venv`, run `uv pip sync requirements.txt`, and execute the built-in diagnostic tool.*

### 4. Launch the Application

After a successful environment check, you are ready to start ELAI-DevKit!

**For Windows:**
```cmd
run.bat
```

**For Linux/macOS:**
```bash
chmod +x run.sh
./run.sh
```
This will initialize the toolkit and open the launch window.
