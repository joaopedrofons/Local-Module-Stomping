# Windows Internals & Red Team Research: Local Module Stomping

> **Disclaimer:** This project is created strictly for educational purposes, security research, and authorized penetration testing laboratories.

## 🛠️ Overview
This repository demonstrates a local implementation of the **Module Stomping** (aka DLL Stomping) technique, an advanced defense evasion and code execution method frequently studied in *Windows Internals* research.

## 🚀 Payload Design (PIC with WinExec)
The implementation leverages a custom, position-independent shellcode (PIC) layout targeting x64 architectures. It utilizes the **Call-Pop** technique for runtime string resolution and clean invocation of the `WinExec` API to launch calculator safely for demonstration purposes.

## ⚙️ Compilation and Execution
1. Open the **Visual Studio Developer Command Prompt**.
2. Compile the source file as a console application targeting **Release x64**:
   ```cmd
   cl.exe /W4 /O2 ModuleStomping/main.cpp /link /OUT:ModuleStomping.exe
