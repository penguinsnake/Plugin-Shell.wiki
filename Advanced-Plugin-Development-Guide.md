# Advanced Plugin Development Guide

Welcome to the **Advanced Plugin Development Guide** for Plugin Shell! This guide will walk you through advanced techniques for creating plugins, such as adding custom tabs, using threading, and more.

---

## Table of Contents
1. [Adding a Custom Tab](#adding-a-custom-tab)
2. [Using Threading for Background Tasks](#using-threading-for-background-tasks)
3. [Creating Custom Widgets](#creating-custom-widgets)
4. [Handling Tab Changes](#handling-tab-changes)
5. [Handling Plugin Dependencies](#handling-plugin-dependencies)
6. [Advanced Error Handling](#advanced-error-handling)
7. [Best Practices for Advanced Plugins](#best-practices-for-advanced-plugins)

---

## Adding a Custom Tab

You can add a custom tab to the Plugin Shell interface to provide a dedicated space for your plugin's functionality.

### Example: Adding a Custom Tab
```python
from PySide6.QtWidgets import QWidget, QVBoxLayout, QLabel

def enable(app):
    # Create a custom tab
    custom_tab = QWidget()
    custom_tab_layout = QVBoxLayout()
    custom_tab_layout.addWidget(QLabel("This is a custom tab for my plugin!"))
    custom_tab.setLayout(custom_tab_layout)

    # Add the tab to the main window
    app.tab_widget.addTab(custom_tab, "My Plugin Tab")

def disable(app):
    # Remove the custom tab when the plugin is disabled
    for index in range(app.tab_widget.count()):
        if app.tab_widget.tabText(index) == "My Plugin Tab":
            app.tab_widget.removeTab(index)
            break
```

---

## Using Threading for Background Tasks

If your plugin performs long-running tasks, use threading to avoid freezing the Plugin Shell interface.

### Example: Using Threading
```python
from PySide6.QtCore import QThread, Signal

class WorkerThread(QThread):
    finished = Signal(str)

    def run(self):
        # Simulate a long-running task
        import time
        time.sleep(5)
        self.finished.emit("Task completed!")

def enable(app):
    # Create a button to start the thread
    from PySide6.QtWidgets import QPushButton

    start_button = QPushButton("Start Task")
    start_button.clicked.connect(lambda: start_thread(app))
    app.home_layout.addWidget(start_button)

def start_thread(app):
    # Create and start the worker thread
    worker = WorkerThread()
    worker.finished.connect(lambda result: QMessageBox.information(app, "Task Finished", result))
    worker.start()
```

---

## Creating Custom Widgets

You can create custom widgets to enhance your plugin's user interface.

### Example: Custom Widget
```python
from PySide6.QtWidgets import QWidget, QVBoxLayout, QLabel, QLineEdit, QPushButton

def enable(app):
    # Create a custom widget
    custom_widget = QWidget()
    layout = QVBoxLayout()

    # Add a label and input field
    layout.addWidget(QLabel("Enter something:"))
    input_field = QLineEdit()
    layout.addWidget(input_field)

    # Add a button to process input
    process_button = QPushButton("Process")
    process_button.clicked.connect(lambda: process_input(input_field.text()))
    layout.addWidget(process_button)

    custom_widget.setLayout(layout)
    app.home_layout.addWidget(custom_widget)

def process_input(text):
    print(f"User entered: {text}")
```

---

## Handling tab changes

There is a function called (if applicable) to all plugins called `on_tab` which you can add to your plugin to know which "tab" is currently selected. 

### Example: The following code (assuming a tab has been added prior) checks if the currently selected tab is the tab added by the plugin:

```python
def on_tab(current_tab_name):
    """Called whenever the user switches tabs."""
    global tab_index, tab_name

    if tab_index != -1:  # Ensure the tab has been added
        if current_tab_name == tab_name:
            # If the current tab is this plugin's tab, change the name to "ON"
            tab_widget.setTabText(tab_index, "ON")
        else:
            # Otherwise, revert the name back to the original
            tab_widget.setTabText(tab_index, tab_name)
```

This function is called to all applicable plugins, use if needed.
Watch out for:
1. editing/modifying the currently selected tab if not your plugin's tab
2. try to not have conflicts with other plugins

### When to use:
This function could be very usefull for different reasons such as:
1. Changing the theme of plugin shell when specifically on your tab
##### Useful when you want to apply something like a Christmas or other holiday special to your plugin on your tab.
2. Dynamic Tab Name Changes
##### Useful when you want to change the name of a tab when it is selected (e.g., to indicate that the tab is active).
3. Tab-Specific Functionality
##### You want to enable or disable specific functionality based on the currently selected tab.

## Handling Plugin Dependencies

If your plugin depends on external libraries, you can check for and install them dynamically.

### Example: Handling Dependencies
```python
import importlib

def enable(app):
    try:
        # Try to import an external library
        importlib.import_module("requests")
    except ImportError:
        # Prompt the user to install the library
        from PySide6.QtWidgets import QMessageBox
        QMessageBox.warning(app, "Missing Dependency", "The 'requests' library is required. Please install it using 'pip install requests'.")
```

---

## Advanced Error Handling

Use advanced error handling to ensure your plugin doesn't crash Plugin Shell.

### Example: Advanced Error Handling
```python
def enable(app):
    try:
        # Risky code
        risky_function()
    except Exception as e:
        # Log the error and notify the user
        print(f"Plugin error: {e}")
        from PySide6.QtWidgets import QMessageBox
        QMessageBox.critical(app, "Plugin Error", f"An error occurred: {e}")
```

---

## Best Practices for Advanced Plugins

- **Modular Code**: Break your plugin into smaller, reusable functions or classes.
- **Threading**: Use threading for long-running tasks to keep the UI responsive.
- **Error Handling**: Catch and handle errors gracefully to prevent crashes.
- **Documentation**: Provide clear documentation for your plugin, including setup instructions and usage examples.
- **Testing**: Test your plugin on multiple platforms and environments to ensure compatibility.

---

## Need Help?

If you have any questions or run into issues, feel free to:
- Open an issue on the [GitHub Issues Page](https://github.com/penguinsnake/Plugin-Shell/issues/).
- Ask the community for help.

---