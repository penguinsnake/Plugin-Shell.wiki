# Table of contents
1. [core improvements](#guidelines-for-core-improvement-contributions)
2. [plugin development](#guidelines-for-submitting-to-the-global-plugin-list)
3. [github issue reports](#how-to-submit-a-proper-bug-report-on-an-issue-with-plugin-shell)

# Guidelines for core improvement contributions


## Understand the Codebase
1. Familiarize yourself with the existing codebase, architecture, and coding standards.
2. Read the documentation and comments in the code to understand how the system works.
3. If unsure, ask for clarification by opening a discussion or reaching out to the maintainers.
## Follow Coding Standards
1. Adhere to the project's coding style (e.g., naming conventions, indentation, and commenting).
2. Write clean, modular, and maintainable code.
3. Include meaningful comments and docstrings to explain complex logic or functionality.
## Submit a Pull Request (PR)
1. Fork the repository and create a new branch for your changes.
2. Ensure your changes are well-tested and do not introduce new bugs.
3. Provide a clear description of your changes in the PR, including the problem it solves and how it was tested.
4. Reference any related issues or discussions in the PR description.

# Guidelines for submitting to the global plugin list


## Plugin Requirements
1. Ensure your plugin is fully functional and adheres to the plugin system's API.
2. Include a ```PLUGIN_METADATA``` dictionary in your plugin with the following fields:

    name: The name of your plugin.

    version: The current version of your plugin.

    description: A brief description of what your plugin does.

like so:
```python
PLUGIN_METADATA = {
"name": "EXAMPLEPLUGIN",
"version": "1.0",
"description": "just here, chilling."
}
```

3. Your plugin must include enable and disable functions to manage its state.
## Testing and Compatibility
3. Test your plugin thoroughly to ensure it works as expected and does not conflict with other plugins.
2. Verify compatibility with the latest version of Plugin Shell.
1. Include a README.md file with installation instructions, usage examples, and any dependencies.
## Submission Process
1.Create a JSON entry for your plugin in the global plugin list repository.
2. Include the following fields in your JSON entry:

    name: The name of your plugin.

    version: The version of your plugin.

    description: A brief description of your plugin.

    download_url: A direct link to the plugin file.

3. Submit a pull request to the global plugin list repository with your JSON entry.

# How to submit a proper bug report on an issue with plugin shell


## Describe the Problem
1. Provide a clear and concise description of the issue.
2. Include steps to reproduce the problem.
3. Specify the expected behavior and the actual behavior.
## Provide Context
1. Include the version of Plugin Shell you are using.
2. Mention any plugins that might be related to the issue.
3. Attach relevant logs, screenshots, or error messages.
## Follow Up
1. Be responsive to any follow-up questions from the maintainers.
2. If the issue is resolved, confirm the fix and close the issue.
3. If you find a workaround, share it in the issue thread to help others.