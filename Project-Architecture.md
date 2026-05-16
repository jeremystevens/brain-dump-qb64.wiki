# Project Architecture

This document explains the overall architecture, modular design philosophy, and organizational structure of the QB64 Retro Idea Management System.

The application is intentionally designed as a modular offline-first retro productivity platform that can scale over time without becoming difficult to maintain.

---

# Core Design Philosophy

The architecture is built around several core principles:

- Modular systems
- Separation of concerns
- Offline-first functionality
- Scalability
- Maintainability
- Retro-inspired presentation
- Expandability for future AI systems

---

# Architecture Goals

The primary architectural goals are:

## Keep Systems Isolated

Each major feature should exist in its own module.

Good:
```text
search_engine.bas
theme_manager.bas
sound_manager.bas
```

Bad:
```text
main.bas containing everything
```

---

## Separate UI From Logic

Rendering code should never directly contain business logic.

Recommended separation:

```text
UI Layer
↓
Manager Layer
↓
Data Layer
```

---

## Keep The Main Loop Clean

The main application loop should remain lightweight.

The main loop should:
- Handle application flow
- Route events
- Call managers
- Update rendering

It should NOT:
- Contain huge feature implementations
- Manage raw file parsing
- Contain duplicated logic

---

# High-Level Architecture

```text
+--------------------------------------------------+
|                  APPLICATION CORE                |
+--------------------------------------------------+
                ↓
+--------------------------------------------------+
|                 MANAGER SYSTEMS                  |
+--------------------------------------------------+
| Search | Themes | Audio | Projects | Knowledge  |
+--------------------------------------------------+
                ↓
+--------------------------------------------------+
|                  DATA SYSTEMS                    |
+--------------------------------------------------+
| File IO | Persistence | Config | Export Systems |
+--------------------------------------------------+
                ↓
+--------------------------------------------------+
|                  RENDERING LAYER                 |
+--------------------------------------------------+
| ASCII UI | CRT Effects | Windows | Themes        |
+--------------------------------------------------+
```

---

# Recommended Directory Structure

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
/exports
```

---

# Core Directory Breakdown

# /core

Contains the foundation of the application.

Example files:

```text
app_main.bas
config.bas
file_manager.bas
ui_manager.bas
event_router.bas
```

Responsibilities:
- Application startup
- Main loop
- Global configuration
- Event routing
- Shared systems

---

# /search

Contains all search-related systems.

Example files:

```text
search_engine.bas
search_parser.bas
search_filters.bas
search_history.bas
```

Responsibilities:
- Search indexing
- Query parsing
- Filtering
- Result ranking

---

# /projects

Contains productivity and organizational systems.

Example files:

```text
project_manager.bas
task_manager.bas
milestone_tracker.bas
journal_manager.bas
```

Responsibilities:
- Projects
- Tasks
- Journals
- Productivity systems

---

# /retro_ui

Contains all rendering and retro visual systems.

Example files:

```text
retro_ui.bas
ascii_panels.bas
crt_effects.bas
window_renderer.bas
theme_manager.bas
```

Responsibilities:
- ASCII rendering
- CRT simulation
- Theme management
- UI windows
- Fullscreen rendering

---

# /knowledge

Contains advanced idea relationship systems.

Example files:

```text
idea_links.bas
relationship_engine.bas
brain_map.bas
graph_renderer.bas
```

Responsibilities:
- Knowledge relationships
- Idea linking
- Graph systems
- Brain maps

---

# /ai

Contains optional future AI systems.

Example files:

```text
ai_assistant.bas
ai_tagging.bas
idea_summarizer.bas
duplicate_detector.bas
```

Responsibilities:
- Smart tagging
- Summarization
- Duplicate detection
- Local AI assistance

Important:
The application should still function fully even if the AI layer is disabled.

---

# Data Layer Architecture

The data layer should remain completely independent from rendering systems.

Responsibilities include:
- Reading files
- Writing files
- Saving settings
- Exporting data
- Managing persistence

Recommended files:

```text
file_manager.bas
export_manager.bas
config_manager.bas
```

---

# Rendering Architecture

The rendering layer should ONLY handle:
- Drawing UI
- ASCII rendering
- Effects
- Layout calculations

The renderer should never:
- Parse business logic
- Manage projects
- Perform heavy data operations

---

# Manager-Based Architecture

Most major systems should use manager-style modules.

Example:

```text
theme_manager.bas
project_manager.bas
sound_manager.bas
```

Benefits:
- Centralized control
- Easier debugging
- Better scalability
- Cleaner dependencies

---

# Naming Conventions

Recommended naming style:

## Managers

```text
feature_manager.bas
```

Examples:

```text
theme_manager.bas
project_manager.bas
sound_manager.bas
```

---

## Rendering Systems

```text
feature_renderer.bas
```

Examples:

```text
window_renderer.bas
graph_renderer.bas
```

---

## Utility Systems

```text
feature_helpers.bas
```

Examples:

```text
date_helpers.bas
string_helpers.bas
```

---

# Dependency Rules

# Avoid Circular Dependencies

Bad:

```text
search_engine → theme_manager
theme_manager → search_engine
```

Good:

```text
search_engine → shared_helpers
theme_manager → shared_helpers
```

---

# Shared Utilities

Shared helper systems should remain lightweight.

Recommended examples:

```text
string_helpers.bas
date_helpers.bas
math_helpers.bas
```

---

# Configuration Architecture

Feature-specific settings should remain isolated.

Example:

```text
/themes/theme_config.ini
/audio/audio_config.ini
/config/app_config.ini
```

Benefits:
- Easier debugging
- Better portability
- Cleaner persistence

---

# Future Scalability

The architecture is intentionally designed for future expansion.

Planned future systems include:
- Plugin architecture
- Theme packages
- External modules
- AI integrations
- Knowledge graph systems
- Advanced analytics
- Encryption systems

---

# Offline-First Design

A major architectural requirement is that the project remains functional offline.

The application should:
- Never require internet access
- Avoid cloud dependencies
- Store all core data locally
- Keep AI systems optional

---

# Long-Term Vision

The long-term vision is to evolve the application into:

- A retro productivity environment
- A second-brain system
- A knowledge operating system
- A cyberdeck-inspired workspace
- A modular offline platform

while still remaining:
- lightweight,
- maintainable,
- and highly customizable.

---

# Final Recommendation

The most important architectural rule:

## Keep Everything Modular

As the application grows, modularity becomes the difference between:

- a scalable platform

and

- an unmaintainable codebase.

Every major feature should be designed as if it may eventually become its own standalone subsystem.