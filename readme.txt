README - Bazel Build Environment Setup for Visual Studio on Windows
==================================================================

This document explains the environment variables and software setup required to build C++ projects
using Bazel with Visual Studio Build Tools on Windows.

1. Installed Software:
---------------------
- Visual Studio Build Tools 2026 (or 2018/2017) located at:
  C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools

- Windows 10 SDK located at:
  C:\Program Files (x86)\Windows Kits\10

2. Environment Variables:
-------------------------
To allow Bazel to find the Visual Studio compiler and Windows SDK, set the following environment variables
permanently on your Windows system:

- BAZEL_VS
  Path to Visual Studio Build Tools root directory
  Example:
  C:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools

- BAZEL_VC
  Path to Visual C++ compiler tools directory, set relative to BAZEL_VS
  Example:
  %BAZEL_VS%\VC

- BAZEL_WINSDK
  Path to Windows SDK root directory
  Example:
  C:\Program Files (x86)\Windows Kits\10

3. How to Set Environment Variables Permanently:
------------------------------------------------
- Open "Edit the system environment variables"
- Click "Environment Variables..."
- Under "User variables" or "System variables", add or edit the variables above
- Do NOT include quotes around paths
- Restart your terminal or system after setting variables

4. Verifying Setup:
-------------------
- Open a new Developer Command Prompt for Visual Studio
- Run `cl` to check if the Visual C++ compiler is available
- Run `bazel build //:main` to build your project

5. Notes:
---------
- Ensure Visual Studio Build Tools installation includes the C++ workload.
- If Bazel shows errors about not finding the compiler, verify the environment variables and paths.
- If using multiple Visual Studio versions, update paths accordingly.

---

This setup enables smooth compilation of C++ projects with Bazel on Windows using Visual Studio Build Tools.


Download Bazelisk from https://github.com/bazelbuild/bazelisk/releases
Downlaod builder tool from https://github.com/bazelbuild/buildtools/releases