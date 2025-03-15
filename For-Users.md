# For Users

Welcome to the **Plugin Shell User Guide**! This guide will walk you through everything you need to know to get started with Plugin Shell, from installation to managing plugins.

---

## Table of Contents
1. [Installation](#installation)
2. [Running Plugin Shell](#running-plugin-shell)
3. [Installing Plugins](#installing-plugins)
4. [Managing Plugins](#managing-plugins)
   - Enabling/Disabling Plugins
   - Configuring Plugins
5. [Troubleshooting](#troubleshooting)
6. [FAQ](#faq)

---

## Installation

### Step 1: Download Plugin Shell
1. Visit the [Releases Page](https://github.com/penguinsnake/Plugin-Shell/releases/).
2. Download the latest release for your operating system (Windows, macOS, or Linux).

### Step 2: Extract the Files
1. Extract the downloaded ZIP file to a directory of your choice.
2. Open the extracted folder.

---

## Running Plugin Shell

1. Open a terminal or command prompt.
2. Navigate to the Plugin Shell directory:
   cd path/to/PluginShell
3. Run the program:
    python main.py

        On Windows, you can also double-click main.py to run the program.
The Plugin Shell interface will open, ready for you to start managing plugins.

---

## Installing Plugins

Plugin Shell supports two ways to install plugins:

### From the Global Plugin List (recommended):
1. Open the "Add-Ons" tab in the Plugin Shell interface.
2. Browse the list of available plugins.
3. Click the "Install" button next to the plugin you want to install.

### Manually:
1. Download a plugin file (`.py`) from a trusted source.
2. Place the plugin file in the `plugins` directory inside the Plugin Shell folder.
3. Restart Plugin Shell to load the new plugin.

---

## Managing Plugins

### Enabling/Disabling Plugins
1. Open the "Home" tab in the Plugin Shell interface.
2. Locate the plugin you want to enable or disable.
3. Click the "Enable" or "Disable" button to toggle the plugin's state.

### Configuring Plugins
1. Open the "Home" tab in the Plugin Shell interface.
2. Locate the plugin you want to configure.
3. Click the "Configure" button to open the plugin's configuration dialog (if supported).
4. Adjust the settings as needed and click "Save."

---

## Troubleshooting

### Plugin Not Working?
- Ensure the plugin is enabled in the "Home" tab.
- Check the terminal or command prompt for error messages.
- Verify that the plugin is compatible with your version of Plugin Shell.

### Plugin Shell Crashes?
- Disable recently installed plugins to identify the culprit.
- Check the [GitHub Issues Page](https://github.com/your-repo/PluginShell/issues) for known issues or report a new one.

---

## FAQ

### How do I uninstall a plugin?
- Delete the plugin file from the `plugins` directory.
- Restart Plugin Shell.

### Can I update plugins?
- Plugins installed from the Global Plugin List can be updated by reinstalling them.
- Manually installed plugins must be updated by replacing the plugin file.

### Where can I find more plugins?
- Visit the [Global Plugin List](https://github.com/programming-artist-py/global-plugin-list) for a curated list of plugins.

---

## Need Help?

If you have any questions or run into issues, feel free to:
- Open an issue on the [GitHub Issues Page](https://github.com/penguinsnake/Plugin-Shell/issues/).
- Ask the community for help.