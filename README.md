CCE
--
CCE (`Compiled Code Extractor`) is a straightforward tool that creates a minimal, yet complete, snapshot of the source code actually involved in a build.
--
- **How it works**: It uses strace to monitor the compilation command you provide, meticulously logging every file access that occurs during the build process.
- **What it does**: It analyzes the file access log and selectively copies only the essential files from your specified source directory \<src\> into a new, self-contained output directory named \<src\>.cce.
- **What you get**: A refined, minimal subset of your codebase that is guaranteed to be recompilable. This is perfect for code auditing, debugging, archival, or sharing a verified compilable snapshot.

# ✨ Features
- **Precise Code Extraction**: Traces compilation processes and captures all files that are accessed within the specified directory.
- **Recompilable Output**: Generates a self-contained directory that can be directly recompiled with the same build commands.
- **Zero Installation**: Download, unzip, and run immediately.
- **Free Trial**: 3-day free trial for non-commercial evaluation.

# ✳️ System Requirements
- **OS**: Linux (Ubuntu, CentOS, Fedora, Red Hat)
- **Architecture**: x86_64
- **Build Systems**: Make, Autotools, CMake, and most common build processes
- **Dependencies**: None (statically linked)
  
# 🚀Quick Start

- **Download and Exact**
```
git clone git@github.com:zfxwasaboy/cce.git
```
`or`
```
https://github.com/zfxwasaboy/cce > Code > Download ZIP > cce_master.zip
unzip cce_master.zip
```

- **Basic Usage**
```
cd cce
./cce_run <src_dir> "<cmd_compile>"
```

- **Example for extracting inotify-tools**

`run command`:
```
./cce_run ../inotify-tools/ "./autogen.sh;./configure --enable-all-static;make -j4"
```
`inotify-tools Outputs`:
```
================================= CCE STAT ======================================
[Type]               [Directory Path]    [Files]     [Dirs]    [Links]     [Size]
SRC               ../inotify-tools        106         29          0       2.1M
OUT           ../inotify-tools.cce         47          9          0       1.2M

[CCE Time Detail] Sync:0s  Trace:1m53s  Parse:0s  Output:1s  Total:1m54s
==============================================================================
```
# ⚠️ Important Notes
## Directory Separation:
- CCE working directory MUST be different from the source code directory.
- Output will be created as \<src\>.cce located right alongside the original \<src\>.
## Source Preparation:
- Ensure source code is in a clean state, otherwise make it clean manually firstly.
- Verify that the compilation commands work correctly before running CCE.
## Build Completeness:
For full extraction including distclean support, include make distclean in your command sequence.
Example: "./autogen.sh;./configure;make -j4;make distclean".
## Verification:
After extraction, Recompilation with commands not included in the original compilation sequence to verify the output may fail.

# 💰 License and Pricing
## Free Trial
- 3-day free trial for non-commercial use and evaluation
- Trial period begins at first run
- Continue using after trial requires a license
## License Pricing
|Duration|Price|(Equivalent Daily Cost)|
|  ----    | ---- | ----|
| 10 days  | $30  | 3.0/day |
| 1 months | $60  | 2.0/day |
| 3 months | $135 | 1.5/day |
| 6 months | $216 | 1.2/day |
| 1 year   | $360 | 1.0/day |
 
## How to Obtain License
1. Contact zfxwasaboy@outlook.com with your requirements
2. Receive license file via email
3. Rename to license.cce and place in the cce directory
4. Restart CCE, the license will be automatically detected

# 📜 License Information
## CCE Tool License
- The CCE tool itself is proprietary software
- Requires purchase of a license for use beyond the 3-day trial period
- License terms are specified in the license file
## Strace Modifications
- Modifications based on strace are licensed under LGPL-2.1-or-later
- Source code for modifications available at branch use2trackfiles of https://github.com/zfxwasaboy/strace

# ✌️ Support
For technical support, license inquiries, or feature requests:
- **Email**: zfxwasaboy@outlook.com
- **Response Time**: Typically within 24-48 hours

Please include:
- Your system information (OS version, architecture)
- The project you're trying to extract
- Any error messages or logs
- For license issues: your purchase information
