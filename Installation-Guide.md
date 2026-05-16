# Installation Guide

This guide explains how to set up and run the QB64 Retro Idea Management System.

---

# Requirements

## Operating System

Recommended:
- Windows 10
- Windows 11

The project may also work on:
- Linux
- macOS

However, Windows is currently the primary development environment.

---

# Required Software

## QB64 PE

This project uses:

- QB64 Phoenix Edition (QB64 PE)

Official Website:
https://qb64phoenix.com/

GitHub:
https://github.com/QB64-Phoenix-Edition/QB64pe

---

# Recommended Folder Structure

Create a workspace folder somewhere easy to access.

Example:

```text
D:\QB64Projects\
```

Inside that folder:

```text
D:\QB64Projects\
    qb64pe\
    retro_idea_system\
```

---

# Installing QB64 PE

## Step 1 — Download QB64 PE

Download the latest release from:

https://github.com/QB64-Phoenix-Edition/QB64pe/releases

---

## Step 2 — Extract QB64 PE

Extract the archive into:

```text
D:\QB64Projects\qb64pe\
```

Example final path:

```text
D:\QB64Projects\qb64pe\qb64pe.exe
```

---

# Installing The Project

## Step 1 — Clone Repository

Using Git:

```bash
git clone https://github.com/jeremystevens/brain-dump-qb64
```

Or download the ZIP manually from GitHub.

---

## Step 2 — Place Project Folder

Move the project into:

```text
D:\QB64Projects\retro_idea_system\
```

---

# Opening The Project

## Launch QB64 PE

Run:

```text
qb64pe.exe
```

---

## Open Main File

Open:

```text
main.bas
```

Or whichever file acts as the primary entry point.

---

# Recommended Project Structure

```text
/core
/search
/projects
/retro_ui
/knowledge
/ai
/data
/themes
/audio
```

---

# Compiling The Project

Inside QB64 PE:

## Compile & Run

Press:

```text
F5
```

---

## Create Executable

Use:

```text
Run -> Make EXE Only
```

Or:

```text
Run -> Make EXE and Run
```

---

# Recommended QB64 Settings

## Enable Modern Compiler

Use the latest QB64 PE release whenever possible.

---

## Keep Modules Organized

Avoid placing all code in a single `.bas` file.

Recommended:
- One major feature per module
- Separate UI from logic
- Separate rendering from storage systems

---

# Required Data Folders

Some systems may require dedicated folders.

Example:

```text
/data
/themes
/audio
/exports
/journals
/projects
```

These can either:
- Be created automatically
- Or manually created before first launch

---

# Recommended Git Setup

Initialize Git inside the project folder:

```bash
git init
```

---

## Recommended `.gitignore`

```gitignore
*.exe
*.obj
*.o
*.log
/exports/
/temp/
/build/
```

---

# Troubleshooting

# QB64 PE Will Not Launch

Possible causes:
- Missing extracted files
- Antivirus blocking execution
- Incorrect extraction location

Solution:
- Re-extract QB64 PE
- Whitelist QB64 PE in antivirus
- Avoid running from protected folders

---

# Compile Errors

Possible causes:
- Missing modules
- Incorrect include paths
- Unsupported QB64 version

Solution:
- Verify all `.bas` files exist
- Update QB64 PE
- Check project structure

---

# Audio Not Working

Possible causes:
- Missing sound files
- Unsupported audio formats
- Incorrect file paths

Solution:
- Verify `/audio` folder exists
- Use supported audio formats
- Check relative paths

---

# CRT Effects Running Slowly

Possible causes:
- Heavy rendering loops
- Fullscreen rendering overhead
- Excessive redraw frequency

Solution:
- Reduce redraw frequency
- Optimize render loops
- Disable advanced effects temporarily

---

# Recommended Development Practices

## Keep Systems Modular

Good:
```text
search_engine.bas
theme_manager.bas
sound_manager.bas
```

Bad:
```text
everything.bas
```

---

## Separate Rendering From Logic

Recommended:
- Rendering systems only draw UI
- Logic systems manage data
- File systems handle storage

---

## Use Consistent Naming

Recommended naming style:

```text
feature_manager.bas
feature_renderer.bas
feature_helpers.bas
```

---

# Future Setup Plans

Planned future systems may include:

- Plugin support
- Theme packages
- Portable builds
- Custom configuration files
- External module loading
- AI model integration

---

# Final Recommendation

The project is designed to scale over time into a large retro-inspired productivity platform.

Keeping:
- folders organized,
- systems modular,
- and dependencies clean

will dramatically improve long-term maintainability.