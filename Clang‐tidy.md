# Overview
This is a HOW-TO page for clang-tidy. Clang tidy is a static analysis tool that verifies code correctness, and formatting. This is essential to maintaining a clean and consistent project, and is required to develop on this program.

# Installation
On ubuntu, clang-tidy can be installed with: `sudo apt install clang-tidy`. Ensure your version is >= 14.0.0. with `clang-tidy --version`. This is all that is needed to install clang-tidy, but we need to configure VSCode to run it on our project.

Open VSCode, and open the settings tab with `Ctrl + ,`. Follow the instructions in the image below from [this article](https://devblogs.microsoft.com/cppblog/visual-studio-code-c-december-2021-update-clang-tidy/).

![image](https://github.com/wicker-project/wicker/assets/28942777/6051bef6-3dad-4788-ae38-42e1e2740ca5)
