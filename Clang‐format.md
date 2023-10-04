# Overview
This is a "how-to" document describing how to install and use clang format during development.

# Installation
Install clang-format on Ubuntu with `sudo apt install clang-format -y`. For any other linux flavor, use your repository manager of choice. 

If using VisualStudio Code, install the Clang-Format extension by Xaver Hellauer.

# Setup
Once both clang-format and the associated VS Code extension are installed, there are a few steps remaining to configure clang-format for the project. First we need to specify where the clang-format executable is for the extension. 
1. Open VSCode and open the extensions tab `Ctrl+Shift+X`. select the installed clang-format extension.
1. Click the little gear icon next to the uninstall option, and select the `Extension Settings` option from the drop down. Now in the top right of this new window, there is a little file icon with an arrow over it - click this to open the user `settings.json` file.
1. At the end of what is already in this file, add the following lines:
* `"editor.formatOnSave": true,`
* `"clang-format.executable": "/usr/bin/clang-format"`

Now VS Code is configured to run clang-format every time a source or header file is saved by the editor.

## Parting notes
If you are using a different version of Linux, there is a chance clang-format installed to a different location. You should be able to determine where it is with a `which clang-format` command. Use the full path given as the value for "clang-format.executable" instead of what is listed above.