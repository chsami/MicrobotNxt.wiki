# How Ghidra Works: A Practical Guide to Decompiling Executables

Ghidra is a free, open-source reverse engineering tool developed by the NSA. It lets you analyze executable files (binaries), look under the hood, and understand what compiled code does. If you've ever wanted to see how an EXE or DLL works—or if you need to audit code for security vulnerabilities—Ghidra is your go-to toolkit.

## What Does Ghidra Actually Do?

Ghidra takes a binary file and tries to reconstruct the original code logic. Here's what's actually going on:

* **Disassembly:** Converts machine code (the raw bytes that the CPU executes) back into human-readable assembly instructions.
* **Decompilation:** Attempts to reverse that assembly into a higher-level language like C. It's not perfect, but it's readable and a hell of a lot more useful than hex dumps.
* **Analysis:** Offers tools to find functions, variables, strings, cross-references, and more.

## The Basics: Decompiling an Executable with Ghidra

Let's walk through the basics. I'll assume you're running Windows or Linux, you have Java installed (required for Ghidra), and you've downloaded the latest Ghidra release from the official site.

### 1. Download and Launch Ghidra

* Extract the downloaded ZIP somewhere on your system.
* Run `ghidraRun` (Linux/Mac) or `ghidraRun.bat` (Windows).
* It'll start up and prompt you to create or open a project.

### 2. Create a Project

* Select "File" > "New Project".
* Choose "Non-Shared Project" unless you're collaborating.
* Name your project and pick a location.

### 3. Import Your Executable

* Drag and drop your `.exe`, `.dll`, `.so`, or whatever into the project window.
* Or right-click in the left pane, choose "Import File", and pick your binary.

### 4. Analyze the File

* Ghidra will ask if you want to analyze the file. Say **yes**.
* The default analysis options are usually fine. Hit "OK" and let it work.

### 5. Explore and Investigate

* Look through functions, follow cross-references, check out global variables and strings.
* Right-click code to rename functions/variables for clarity.
* Use the "Search" feature to find interesting strings, function names, or references.

### 6. (Optional) Export Decompiled Code

* Right-click in the decompiler window.
* Choose "Export Function" or "Export Program" to save the C-like code.

## What to Expect

* **The decompiled code won't be perfect.** Variable names are gone, comments are lost, and sometimes code is cryptic or wrong. That's normal—no decompiler is magic.
* **You'll need to rename and comment things yourself** as you figure out what they do.