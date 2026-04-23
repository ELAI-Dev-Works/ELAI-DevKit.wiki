Welcome to the ELAI-DevKit Developer Guide! ELAI-DevKit is built with a highly modular architecture. You can easily extend its functionality by adding new tabs, backend logic, and UI components without touching the core source code. 

This guide covers the **V2 Extension Architecture**.

## 📂 Directory Structure

Custom extensions live in the `extensions/custom_apps/` directory. To create a new extension, create a folder with your extension's system name (e.g., `my_custom_tool`).

Here is the required structure for a V2 extension:

```text
ELAI-DevKit/
└── extensions/
    └── custom_apps/
        └── my_custom_tool/
            ├── metadata.json          # Extension info & dependencies
            ├── requirements.txt       # (Optional) Python packages (pip)
            ├── app.py                 # Backend logic
            └── gui/
                ├── interface.py       # UI Layout (PySide6)
                └── windows/
                    └── core.py        # Adapter for ELAI-DevKit's main window
```

---

## 🛠️ Step-by-Step Guide: Building "My Custom Tool"

Let's build a simple extension that adds a new tab to the ELAI-DevKit interface.

### 1. The `metadata.json` File
This file tells the `ExtensionManager` how to load your app. 
*Note: The `name` must exactly match your folder name.*

```json
{
    "name": "my_custom_tool",
    "display_name": "My Custom Tool",
    "author": "Your Name",
    "version": "1.0.0",
    "description": "A simple demonstration of ELAI-DevKit extension system.",
    "dependencies": [],
    "structure_version": 2
}
```

### 2. The Backend: `app.py`
This file contains the core logic of your extension. 
**Rule:** The class name must be the CamelCase version of your folder name + `App` (e.g., `my_custom_tool` -> `MyCustomToolApp`).

```python
from PySide6.QtCore import QObject

class MyCustomToolApp(QObject):
    def __init__(self, context):
        super().__init__()
        # The 'context' provides access to ELAI-DevKit's global managers
        self.context = context
        self.lang = context.lang
        self.settings_manager = context.settings_manager
        
        self.widget = None # Will be linked to the GUI later
        self.root_path = None

    def set_widget(self, widget):
        self.widget = widget

    def project_folder_changed(self, root_path):
        """Called automatically when the user changes the @ROOT project folder."""
        self.root_path = root_path
        if self.widget:
            self.widget.update_status(f"Project changed to: {root_path}")

    def do_something(self):
        """Custom logic method."""
        if self.widget:
            self.widget.log_action("Action executed successfully!")
```

### 3. The UI Layout: `gui/interface.py`
This is your actual PySide6 interface.

```python
from PySide6.QtWidgets import QWidget, QVBoxLayout, QPushButton, QLabel, QTextEdit

class MyCustomToolInterface(QWidget):
    def __init__(self, context, app_instance):
        super().__init__()
        self.context = context
        self.app = app_instance
        self.app.set_widget(self) # Link GUI to Backend
        
        self.init_ui()

    def init_ui(self):
        layout = QVBoxLayout(self)
        
        self.status_label = QLabel("Ready.")
        layout.addWidget(self.status_label)
        
        self.action_btn = QPushButton("Execute Action")
        self.action_btn.clicked.connect(self.app.do_something)
        layout.addWidget(self.action_btn)
        
        self.log_box = QTextEdit()
        self.log_box.setReadOnly(True)
        layout.addWidget(self.log_box)

    def update_status(self, text):
        self.status_label.setText(text)

    def log_action(self, text):
        self.log_box.append(text)
```

### 4. The Core Adapter: `gui/windows/core.py`
This file is required for the **V2 Architecture**. It acts as an adapter that embeds your `interface.py` as a tab in the main ELAI-DevKit window.
**Rule:** The class name must be the CamelCase version of your folder name + `CoreWindow`.

```python
from ..interface import MyCustomToolInterface

class MyCustomToolCoreWindow(MyCustomToolInterface):
    """
    Adapter class for integration with the main window of ELAI-DevKit.
    """
    def __init__(self, context):
        # Retrieve the pre-initialized backend instance from the extension manager
        app_instance = context.extension_manager.extensions['my_custom_tool']['instance']
        super().__init__(context, app_instance)

    def project_folder_changed(self, root_path):
        """Called by ELAI-DevKit MainWindow when the global project folder changes."""
        self.app.project_folder_changed(root_path)
```

---

## 📦 Managing Python Dependencies

If your extension requires third-party Python packages (e.g., `requests`, `beautifulsoup4`), simply create a `requirements.txt` file inside your extension's root folder:

```text
# extensions/custom_apps/my_custom_tool/requirements.txt
beautifulsoup4==4.12.2
colorama
```

**Magic feature:** The next time you run ELAI-DevKit (`run.bat` or `run.sh`), the `launch.py` script will automatically detect your extension's requirements, merge them, and use `uv` to install them into the core virtual environment before the app starts!

---

## 🔗 Accessing Core APIs (AppContext)

Your extension's backend and GUI receive the `context` object. This gives you access to ELAI-DevKit's powerful internal managers:

### 1. Localization (`self.context.lang`)
Support multiple languages out of the box.
```python
# Fetches a string from lang/en.json (or whichever language is active)
button_text = self.context.lang.get('my_button_key')
```
*Note: You can add your own `.tslang` files inside `extensions/custom_apps/my_custom_tool/assets/translation/`. They will be auto-compiled into the main JSON dictionaries!*

### 2. Settings (`self.context.settings_manager`)
Read and write to the global `config/settings.toml` easily.
```python
# Read settings
my_settings = self.context.settings_manager.get_setting(['extensions', 'my_custom_tool'], default={})

# Save settings
self.context.settings_manager.update_setting(['extensions', 'my_custom_tool'], {'my_key': 'value'})
self.context.settings_manager.save_settings_file()
```

### 3. Themes (`self.context.theme_manager`)
Make your custom widgets respect the user's Dark/Light/Ocean theme.
```python
palette = self.context.theme_manager.current_palette
bg_color = palette.get("background", "#000000")
text_color = palette.get("text", "#ffffff")
```

---

## ⚙️ Advanced: Adding Quick Settings

Want your extension to appear in the **Quick Settings** panel on the right side of the screen? 

Create `gui/settings/quick.py`:

```python
from PySide6.QtWidgets import QWidget, QVBoxLayout, QCheckBox

class MyCustomToolQuickSettings(QWidget):
    def __init__(self, context):
        super().__init__()
        self.layout = QVBoxLayout(self)
        self.checkbox = QCheckBox("Enable Magic Feature")
        self.layout.addWidget(self.checkbox)

def get_quick_settings():
    return [
        {
            'id': 'my_custom_tool_panel',
            'qs_type': 'panel',
            'title_lang_key': 'my_custom_tool_qs_title', # Define this in your .tslang
            'widget_class': MyCustomToolQuickSettings
        }
    ]
```

ELAI-DevKit's `ComponentLoader` will automatically find this file and inject your settings into the UI!

---