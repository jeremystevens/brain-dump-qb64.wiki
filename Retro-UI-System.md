# Retro UI System

The Retro UI System defines the visual identity and atmosphere of the QB64 Retro Idea Management System.

This system was introduced during the User Experience & Retro Aesthetics development stage and is responsible for transforming the application from a simple utility into an immersive retro-inspired environment.

The Retro UI layer focuses on:
- ASCII-based interface rendering
- Fullscreen terminal aesthetics
- CRT-inspired visual effects
- Theme management
- Retro immersion
- Readability and visual organization

---

# Design Philosophy

The Retro UI System is designed around several core goals:

## Immersion

The application should feel like:
- a retro operating system,
- a cyberdeck interface,
- or a vintage terminal workstation.

The interface is intended to create atmosphere, not just functionality.

---

## Readability

Despite the retro appearance, the interface must remain:
- clean,
- organized,
- scalable,
- and readable.

ASCII panels and structured layouts exist to improve organization rather than create visual clutter.

---

## Modularity

All rendering systems are isolated into dedicated modules.

The UI layer should remain separated from:
- business logic,
- data storage,
- and application management systems.

---

# Core Retro UI Modules

The Retro UI System is primarily built around the following modules:

```text
retro_ui.bas
crt_effects.bas
theme_manager.bas
ascii_panels.bas
window_renderer.bas
```

---

# ASCII UI Panels

## Purpose

ASCII panels provide structured visual organization throughout the application.

This system was one of the first major retro UI upgrades because it significantly improves:
- readability,
- navigation,
- and interface consistency.

---

## Primary Modules

```text
ascii_panels.bas
window_renderer.bas
```

---

## Responsibilities

ASCII panel systems handle:
- borders,
- dividers,
- window framing,
- section layouts,
- text alignment,
- and panel organization.

---

## Visual Goals

The interface should resemble:
- DOS utilities,
- BBS systems,
- terminal dashboards,
- retro command software,
- and cyberdeck interfaces.

---

## Example Layout Style

```text
+--------------------------------------------------+
|                PROJECT DASHBOARD                 |
+--------------------------------------------------+
| ACTIVE PROJECTS                                  |
| ------------------------------------------------ |
| > Retro UI Expansion                             |
| > Knowledge Linking System                       |
| > Audio Engine                                   |
+--------------------------------------------------+
```

---

# Fullscreen Retro UI Mode

## Purpose

Fullscreen Retro UI Mode defines the overall personality and presentation style of the application.

This system transforms the software from:
- a standard desktop utility

into:

- a dedicated retro productivity environment.

---

## Primary Modules

```text
retro_ui.bas
crt_effects.bas
theme_manager.bas
```

---

## Responsibilities

Fullscreen Retro UI handles:
- fullscreen rendering,
- retro visual presentation,
- immersive layouts,
- and theme-driven rendering behavior.

---

## Design Goals

The fullscreen experience should feel:
- immersive,
- focused,
- distraction-free,
- and atmospheric.

The interface should encourage long-form idea capture and productivity sessions.

---

# CRT Effects System

## Purpose

CRT effects simulate the appearance of vintage monitors and terminals.

These effects exist primarily for:
- immersion,
- atmosphere,
- and retro presentation.

---

## Primary Module

```text
crt_effects.bas
```

---

## Planned Visual Effects

Possible CRT-inspired effects include:
- scanlines,
- subtle flicker,
- glow simulation,
- phosphor-style rendering,
- slight screen distortion,
- and visual noise.

Effects should remain subtle enough to avoid harming readability.

---

## Performance Considerations

CRT effects should remain optional or adjustable because:
- fullscreen rendering may become expensive,
- redraw-heavy effects can impact performance,
- and older hardware may struggle with excessive visual processing.

---

# Theme Management System

## Purpose

The theme system allows the application to support multiple retro visual styles.

Themes are intended to define:
- colors,
- border styles,
- UI appearance,
- and potentially future sound profiles.

---

## Primary Module

```text
theme_manager.bas
```

---

## Theme Responsibilities

The theme system manages:
- theme loading,
- theme switching,
- color palettes,
- UI styling,
- and persistent theme settings.

---

## Theme Persistence

Themes should be:
- saveable,
- reloadable,
- and remembered between application launches.

This allows users to maintain a consistent retro environment.

---

# Planned Theme Inspirations

The original design direction included retro-inspired visual identities such as:

- Fallout terminal
- DOS hacker system
- Cyberdeck notebook

Additional future themes may include:
- Amber monochrome terminals
- Green phosphor CRTs
- Blue UNIX terminals
- Minimalist ASCII dashboards

---

# Retro Atmosphere Goals

The Retro UI System is intended to create:
- immersion,
- nostalgia,
- focus,
- and personality.

The interface should feel alive and expressive while still remaining functional.

---

# Relationship To Other Systems

The Retro UI System connects closely with:

## Audio System

Retro audio enhances the visual atmosphere.

Examples:
- terminal beeps,
- UI sounds,
- boot sounds,
- ambient hum effects.

---

## Search System

Search Everything Mode relies heavily on:
- structured layouts,
- ASCII panels,
- and organized rendering.

---

## Productivity Systems

Future systems such as:
- journals,
- projects,
- and thought streams

will all rely on the Retro UI framework.

---

# Architectural Rules

## Keep Rendering Separate

Retro UI systems should only:
- draw,
- render,
- and manage visual presentation.

They should NOT:
- manage business logic,
- parse files,
- or directly control data systems.

---

## Keep Effects Modular

CRT effects and theme systems should remain isolated from:
- search systems,
- project systems,
- and storage systems.

This keeps the application maintainable.

---

# Long-Term Vision

The Retro UI System is one of the defining characteristics of the project.

The long-term goal is to create a retro-inspired productivity environment that feels like:
- a vintage operating system,
- a cyberdeck workstation,
- or a specialized creative terminal.

The UI is not simply cosmetic.

It is a major part of the application's identity.