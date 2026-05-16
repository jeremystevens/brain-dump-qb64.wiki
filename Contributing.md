# Contributing

Thank you for your interest in contributing to the QB64 Retro Idea Management System.

This project is designed as a modular offline-first retro productivity platform focused on:
- maintainability,
- scalability,
- retro immersion,
- and long-term architectural stability.

Before contributing, please read this document carefully.

---

# Project Philosophy

The project follows several important principles:

- Modular architecture
- Offline-first functionality
- Retro-inspired presentation
- Readable code structure
- Separation of concerns
- Long-term maintainability

Contributions should align with these goals.

---

# Development Priorities

The project prioritizes:

1. Stability
2. Modularity
3. Readability
4. Scalability
5. Retro UI consistency
6. Offline functionality

---

# Core Architectural Rules

# Keep Everything Modular

Every major feature should live inside its own dedicated module.

Good:

```text
search_engine.bas
theme_manager.bas
task_manager.bas
```

Bad:

```text
everything.bas
```

---

# Separate Rendering From Logic

Rendering systems should:
- draw UI,
- render ASCII panels,
- and handle layouts.

Rendering systems should NOT:
- parse files,
- manage business logic,
- or process data.

---

# Avoid Circular Dependencies

Bad:

```text
search_engine.bas
↕
theme_manager.bas
```

Good:

```text
search_engine.bas
↓
shared_helpers.bas
```

---

# Keep Systems Independent

Features should remain loosely coupled whenever possible.

This makes:
- debugging easier,
- scaling easier,
- and future refactoring safer.

---

# Naming Conventions

Use consistent module naming.

---

# Manager Modules

```text
feature_manager.bas
```

Examples:

```text
project_manager.bas
theme_manager.bas
sound_manager.bas
```

---

# Renderer Modules

```text
feature_renderer.bas
```

Examples:

```text
window_renderer.bas
graph_renderer.bas
```

---

# Helper Modules

```text
feature_helpers.bas
```

Examples:

```text
date_helpers.bas
string_helpers.bas
```

---

# File Organization

Recommended project structure:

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

# Code Style Guidelines

# Keep Functions Focused

Functions should:
- do one thing,
- remain readable,
- and avoid excessive complexity.

---

# Avoid Massive Procedures

Bad:

```text
SUB HandleEverything()
```

Good:

```text
SUB RenderUI()
SUB LoadTheme()
SUB ExecuteSearch()
```

---

# Comment Important Systems

Document:
- major systems,
- unusual logic,
- and important architecture decisions.

Example:

```basic
' Handles CRT scanline rendering
```

---

# Preserve Readability

Prefer:

```basic
IF isFavorite THEN
```

instead of:

```basic
IF f = 1 THEN
```

unless performance-critical.

---

# Retro UI Guidelines

The retro aesthetic is a major part of the project identity.

Contributions should preserve:
- ASCII styling,
- terminal-inspired layouts,
- CRT-inspired presentation,
- and immersive retro design.

---

# UI Design Goals

The interface should remain:
- readable,
- organized,
- atmospheric,
- and consistent.

Avoid:
- cluttered layouts,
- excessive visual noise,
- or modern UI elements that break immersion.

---

# Theme System Rules

Themes should:
- remain modular,
- avoid hardcoded colors,
- and support persistence.

Bad:

```basic
COLOR 2
```

Good:

```basic
COLOR theme.primaryColor
```

---

# Audio Contribution Guidelines

Retro audio should remain:
- subtle,
- lightweight,
- and atmospheric.

Avoid:
- excessively loud sounds,
- distracting effects,
- or non-retro audio styles.

---

# Search System Guidelines

Search functionality is considered foundational.

Search-related contributions should prioritize:
- speed,
- modularity,
- and scalability.

Avoid:
- tightly coupling search to UI systems,
- or embedding parsing logic directly into rendering systems.

---

# AI System Guidelines

AI systems are optional enhancement layers.

Important:
The application must continue functioning even if:
- AI modules are missing,
- disabled,
- or unsupported.

---

# Offline-First Rule

The project strongly prioritizes:
- local storage,
- offline functionality,
- and user privacy.

Avoid introducing:
- mandatory cloud dependencies,
- online-only systems,
- or features requiring constant internet access.

---

# Git Workflow Recommendations

# Create Feature Branches

Recommended:

```bash
git checkout -b feature/retro-ui-updates
```

---

# Use Clear Commit Messages

Good examples:

```text
Add ASCII panel rendering system

Implement CRT scanline effect

Refactor search parser module
```

Avoid:

```text
stuff fixed

update

changes
```

---

# Recommended Pull Request Structure

Good pull requests should include:
- clear descriptions,
- architectural reasoning,
- screenshots if UI-related,
- and testing information.

---

# Issue Label Recommendations

Recommended issue labels:

```text
bug
enhancement
retro-ui
audio
search
performance
documentation
future-feature
```

---

# Testing Guidelines

Before submitting changes:

- Verify compilation
- Test fullscreen mode
- Test search functionality
- Test theme loading
- Verify no broken module references

---

# Performance Guidelines

The project should remain lightweight.

Avoid:
- unnecessary redraw loops,
- blocking operations,
- excessive memory usage,
- or tightly coupled systems.

---

# Future Plugin Philosophy

The architecture is intentionally designed for future expansion.

Future goals may include:
- plugins,
- downloadable themes,
- optional AI modules,
- and external feature packages.

Contributions should avoid limiting future modular expansion.

---

# Long-Term Vision

The long-term goal is to create:

- a retro productivity environment,
- a second-brain operating system,
- and a cyberdeck-inspired workspace

that remains:
- modular,
- offline-first,
- immersive,
- and highly customizable.

Every contribution should help support that long-term direction.

---

# Final Recommendation

When contributing, always ask:

## Does this improve:
- modularity,
- maintainability,
- readability,
- retro immersion,
- or long-term scalability?

If the answer is yes, the contribution is likely moving in the right direction.