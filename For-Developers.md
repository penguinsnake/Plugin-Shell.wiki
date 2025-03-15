# For Developers

Welcome to the **Plugin Shell Developer Guide**! This guide will walk you through everything you need to know to create, test, and share plugins for Plugin Shell.

---

## Table of Contents
1. [Creating a Plugin](#creating-a-plugin)
2. [Plugin Structure](#plugin-structure)
3. [Testing Your Plugin](#testing-your-plugin)
4. [Sharing Your Plugin](#sharing-your-plugin)
5. [Best Practices](#best-practices)
6. [FAQ](#faq)

---

## Creating a Plugin

### Step 1: Set Up Your Environment
1. Install Python (3.7 or higher) and PySide6.
2. Find the releases tab and download Plugin Shell
3. Navigate to the plugins directory:
   cd PluginShell/plugins

## Step 2: Create a Plugin File
1. Create a new Python file in the `plugins` directory (e.g., `my_plugin.py`).
2. Define your plugin's metadata and functionality using the following template:
   ```python
   PLUGIN_METADATA = {
       "name": "My Awesome Plugin",
       "version": "1.0",
       "description": "This plugin does something amazing!"
   }

   def enable(app):
       print("Plugin enabled!")

   def disable(app):
       print("Plugin disabled!")
   ```
## Plugin Structure

### Required Components
- **Metadata**: A dictionary named `PLUGIN_METADATA` containing:
  - `name`: The name of your plugin.
  - `version`: The version of your plugin.
  - `description`: A short description of your plugin.
- **Enable/Disable Functions**:
  - `enable(app)`: Called when the plugin is enabled.
  - `disable(app)`: Called when the plugin is disabled.

### Optional Components
- **Configuration UI**:
  - Add a `configure(app)` function to provide a configuration interface.
  - Example:
    ```python
    def configure(app):
        from PySide6.QtWidgets import QDialog, QVBoxLayout, QLabel

        dialog = QDialog()
        dialog.setWindowTitle("Configure My Plugin")
        layout = QVBoxLayout()
        layout.addWidget(QLabel("This is a configuration dialog."))
        dialog.setLayout(layout)
        return dialog
    ```
- **Additional Functions**:
  - Add any additional functions your plugin requires.

---

## Testing Your Plugin

1. Run Plugin Shell:
   ```bash
   python main.py
   ```
2. Open the "Home" tab and ensure your plugin appears in the list.
3. Use the "Enable/Disable" and "Configure" buttons to test your plugin's functionality (or any other usages).
4. Check the terminal or command prompt for any error messages.

---

## Sharing Your Plugin

### Step 1: Add Your Plugin to the Global Plugin List
1. Fork the [Global Plugin List](https://github.com/programming-artist-py/global-plugin-list) repository.
2. Add your plugin's metadata to the `plugin-list.json` file:
   ```json
   {
       "name": "My Awesome Plugin",
       "description": "This plugin does something amazing!",
       "version": "v1.0.0",
       "download_url": "https://raw.githubusercontent.com/your-repo/your-plugin-repo/main/my_plugin.py"
   }
   ```
3. Make sure the repo is public (or even hosted on a site where it the content can be provided in a read-access raw style).
4. Submit a pull request to the Global Plugin List repository.

## Step 2: Share Your Plugin File

1. Host your plugin file on a platform like GitHub or GitLab.
2. Provide a direct download link for users to install your plugin.

---

## Best Practices

- **Keep It Simple**: Write clean, modular code that is easy to understand and maintain.
- **Handle Errors Gracefully**: Use try-except blocks to catch and handle errors.
- **Document Your Plugin**: Include a README file with instructions for using your plugin.
- **Test Thoroughly**: Test your plugin on multiple platforms and environments.

---

## FAQ

### How do I update my plugin?
- Update the plugin file and increment the version number in `PLUGIN_METADATA`.
- Submit a new pull request to the Global Plugin List with the updated metadata.

### Can I use external libraries in my plugin?
- Yes, but ensure users are aware of any dependencies. Include installation instructions in your plugin's documentation.

### What if my plugin crashes Plugin Shell?
- Use try-except blocks to catch errors and log them.
- Test your plugin thoroughly before sharing it.

---

## Need Help?

If you have any questions or run into issues, feel free to:
- Open an issue on the [GitHub Issues Page](https://github.com/penguinsnake/PluginShell/issues).
- Ask the community for help.