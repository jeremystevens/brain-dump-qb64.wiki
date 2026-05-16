# Theme Development Guide

The Theme System controls the visual identity of the QB64 Retro Idea Management System.

Themes allow the application to support multiple retro-inspired appearances while maintaining a consistent architecture and user experience.

The goal of the theme system is to make the application feel like:
- different retro operating systems,
- terminal environments,
- cyberdeck interfaces,
- or vintage workstation setups.

---

# Theme System Goals

The theme system is designed to support:

- Persistent visual customization
- Retro terminal aesthetics
- Modular theme loading
- User-created themes
- Consistent UI styling
- Future theme expansion

---

# Core Theme Module

Primary module:

```text
theme_manager.bas
```

Related systems:

```text
retro_ui.bas
crt_effects.bas
ascii_panels.bas
sound_manager.bas
```

---

# Theme Responsibilities

The theme system is responsible for:

- Loading themes
- Saving active themes
- Applying colors
- Applying border styles
- Managing UI appearance
- Maintaining persistent theme settings

---

# Theme Philosophy

Themes should do more than simply change colors.

A theme should define:
- atmosphere,
- personality,
- visual identity,
- and immersion.

The application should feel noticeably different when changing themes.

---

# Planned Theme Inspirations

The original design direction included several retro-inspired visual styles.

## Fallout Terminal

Inspired by:
- green monochrome terminals,
- military-style interfaces,
- rugged CRT displays.

Visual characteristics:
- green phosphor glow,
- dark backgrounds,
- terminal-style borders,
- military aesthetic.

---

## DOS Hacker System

Inspired by:
- classic DOS applications,
- old programming environments,
- hacker movie terminals.

Visual characteristics:
- black backgrounds,
- bright text,
- minimal UI,
- sharp ASCII borders.

---

## Cyberdeck Notebook

Inspired by:
- cyberpunk terminals,
- portable retro workstations,
- futuristic command interfaces.

Visual characteristics:
- neon highlights,
- layered panels,
- dark interface themes,
- glowing UI accents.

---

# Theme Architecture

Themes should remain modular and independent from application logic.

The theme layer should ONLY manage:
- appearance,
- colors,
- visual styles,
- and atmosphere.

Themes should never:
- modify business logic,
- alter application data,
- or affect core functionality.

---

# Recommended Theme Folder Structure

```text
/themes
    /fallout
    /dos_green
    /cyberdeck
```

Example:

```text
/themes/fallout/theme.ini
/themes/fallout/colors.ini
```

---

# Recommended Theme Files

Each theme may eventually contain:

```text
theme.ini
colors.ini
borders.ini
audio.ini
```

---

# Example Theme Structure

```text
/themes/fallout
    theme.ini
    colors.ini
    borders.ini
```

---

# Suggested Theme Configuration Format

Example:

```ini
[Theme]
Name=Fallout Terminal
Author=Developer

[Colors]
Background=0
Primary=2
Secondary=10
Border=2

[CRT]
Scanlines=1
Glow=1
Flicker=1
```

---

# Color Management

Themes should define:
- background colors,
- primary text colors,
- secondary accent colors,
- border colors,
- and highlight colors.

---

# Recommended Retro Color Palettes

## Green Phosphor

```text
Black Background
Bright Green Text
Dark Green Borders
```

---

## Amber CRT

```text
Black Background
Amber Text
Orange Highlights
```

---

## DOS Blue

```text
Blue Background
White Text
Cyan Highlights
```

---

## Cyberpunk

```text
Dark Background
Neon Cyan
Magenta Highlights
Purple Borders
```

---

# ASCII Border Styles

Themes may eventually support custom border styles.

Examples:

## Standard DOS

```text
+------------------+
|                  |
+------------------+
```

---

## Double-Line Borders

```text
╔══════════════════╗
║                  ║
╚══════════════════╝
```

---

## Cyberdeck Style

```text
[==================]
||                ||
[==================]
```

---

# Theme Persistence

The active theme should:
- automatically save,
- reload on startup,
- and remain consistent between sessions.

This allows users to maintain a personalized retro environment.

---

# Theme Switching

The application should eventually support:
- real-time theme switching,
- theme previews,
- and fast loading of theme profiles.

---

# CRT Integration

Themes are closely connected to CRT rendering systems.

Different themes may use:
- stronger scanlines,
- softer glow,
- reduced flicker,
- or cleaner rendering.

---

# Audio Integration

Future themes may include dedicated sound profiles.

Examples:
- terminal beeps,
- keyboard sounds,
- startup sounds,
- ambient hum,
- retro machine noise.

Example:

```text
/themes/fallout/audio.ini
```

---

# Performance Considerations

Themes should remain lightweight.

Avoid:
- excessive redraw logic,
- heavy animation loops,
- or theme systems tightly coupled to rendering internals.

---

# Future Theme Features

Planned future expansion may include:

- Theme editor
- Downloadable themes
- Theme packages
- User-created themes
- Animated themes
- Dynamic glow systems
- Wallpaper support
- Theme scripting
- Sound theme packs

---

# Recommended Theme Rules

## Keep Themes Self-Contained

A theme should include all of its own:
- colors,
- borders,
- settings,
- and future assets.

---

## Keep Themes Replaceable

The application should be able to:
- unload one theme,
- and load another

without affecting application stability.

---

## Avoid Hardcoded Colors

UI systems should pull colors from:
- theme configuration,
- not hardcoded constants.

Bad:

```text
COLOR 2
```

Good:

```text
COLOR theme.primaryColor
```

---

# Relationship To Other Systems

The theme system works closely with:

- Retro UI System
- CRT Effects
- ASCII Panels
- Audio System
- Window Renderer

---

# Long-Term Vision

The theme system is intended to become one of the defining features of the project.

The long-term goal is to allow users to transform the application into entirely different retro environments while preserving the same underlying functionality.

The application should eventually feel like:
- multiple retro operating systems,
- customizable cyberdeck workstations,
- or specialized retro productivity terminals.

Themes are intended to be a major part of the application's identity and immersion.