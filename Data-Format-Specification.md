# Data Format Specification

This document defines the planned data structures and storage formats used throughout the QB64 Retro Idea Management System.

The goal of this specification is to ensure:
- consistency,
- maintainability,
- scalability,
- and future compatibility.

As the project grows, standardized data formatting becomes increasingly important for:
- search systems,
- productivity systems,
- knowledge systems,
- export systems,
- and future AI integrations.

---

# Design Goals

The data layer is designed around several key principles:

- Human-readable formats
- Offline-first storage
- Lightweight parsing
- Future scalability
- Easy debugging
- Modular organization
- Long-term compatibility

---

# Core Philosophy

The project prioritizes:
- simple storage formats,
- readable structures,
- and modular persistence systems.

Data should remain:
- understandable,
- editable,
- and recoverable

even outside the application itself.

---

# Planned Data Systems

The application may eventually store:

- Ideas
- Projects
- Tasks
- Journals
- Milestones
- Tags
- Relationships
- Settings
- Themes
- AI metadata

---

# Recommended Data Directory Structure

```text
/data
    ideas/
    journals/
    projects/
    tasks/
    settings/
    cache/
```

---

# Core Data Files

Examples:

```text
ideas.txt
projects.txt
journal.txt
settings.ini
favorites.txt
```

---

# Idea Storage Format

## Purpose

The idea storage format is the foundation of the entire application.

The format should remain:
- readable,
- easy to parse,
- and expandable.

---

# Recommended Idea Structure

Example:

```text
[ID]
0001

[TITLE]
Retro CRT UI Ideas

[DATE]
2026-05-15

[TAGS]
retro,ui,crt

[PRIORITY]
HIGH

[FAVORITE]
TRUE

[CONTENT]
Create a retro fullscreen CRT interface with ASCII panels.
```

---

# Recommended Idea Fields

| Field | Purpose |
|---|---|
| ID | Unique identifier |
| TITLE | Idea title |
| DATE | Creation date |
| TAGS | Organizational tags |
| PRIORITY | Priority level |
| FAVORITE | Starred state |
| CONTENT | Main idea text |

---

# Journal Entry Format

## Purpose

Journal systems require chronological organization and readable storage.

---

# Example Journal Structure

```text
[DATE]
2026-05-15

[MOOD]
FOCUSED

[ENTRY]
Worked on the retro UI theme system and ASCII panel layouts today.
```

---

# Planned Journal Fields

| Field | Purpose |
|---|---|
| DATE | Entry date |
| MOOD | Optional mood tracking |
| ENTRY | Main journal content |

---

# Project Data Format

## Purpose

Projects require structured organization for:
- tasks,
- milestones,
- and progress tracking.

---

# Example Project Structure

```text
[PROJECT]
Retro UI Expansion

[STATUS]
ACTIVE

[PRIORITY]
HIGH

[TASKS]
- CRT Effects
- Theme System
- ASCII Borders

[MILESTONES]
- UI Prototype Complete
- Theme Persistence Added
```

---

# Planned Project Fields

| Field | Purpose |
|---|---|
| PROJECT | Project name |
| STATUS | Active/completed state |
| PRIORITY | Importance level |
| TASKS | Task list |
| MILESTONES | Progress tracking |

---

# Task Storage Format

## Example Task Structure

```text
[TASK]
Implement CRT scanlines

[STATUS]
IN_PROGRESS

[PRIORITY]
MEDIUM

[DATE_CREATED]
2026-05-15
```

---

# Milestone Storage Format

## Example Milestone Structure

```text
[MILESTONE]
Retro UI System Complete

[STATUS]
COMPLETED

[DATE_COMPLETED]
2026-05-20
```

---

# Theme Configuration Format

## Purpose

Themes should remain modular and configurable.

---

# Example Theme File

```ini
[Theme]
Name=Fallout Terminal

[Colors]
Background=0
Primary=2
Border=10

[CRT]
Scanlines=1
Glow=1
Flicker=1
```

---

# Audio Configuration Format

## Example Audio Config

```ini
[Audio]
MasterVolume=80
UIVolume=70
AmbientVolume=40

[Theme]
StartupSound=boot.wav
ConfirmSound=confirm.wav
```

---

# Relationship Data Format

## Purpose

The Knowledge Web System requires relationship tracking between ideas.

---

# Example Relationship Structure

```text
[SOURCE]
0001

[TARGET]
0007

[TYPE]
RELATED_TO
```

---

# Planned Relationship Types

Examples:

```text
RELATED_TO
DEPENDS_ON
EXPANDS_UPON
INSPIRED_BY
CONFLICTS_WITH
```

---

# AI Metadata Format

## Purpose

Future AI systems may eventually generate:
- tags,
- summaries,
- similarity scores,
- and relationship metadata.

AI data should remain separate from core user data.

---

# Example AI Metadata Structure

```text
[IDEA_ID]
0001

[AI_TAGS]
retro
crt
cyberdeck

[SUMMARY]
Retro-inspired fullscreen CRT interface ideas.
```

---

# Export Formats

The export system may eventually support:

- TXT
- HTML
- JSON
- Markdown

Primary export modules:

```text
export_txt.bas
export_html.bas
export_json.bas
export_markdown.bas
```

---

# Save System Goals

The save system should prioritize:
- reliability,
- readability,
- and recoverability.

Users should ideally be able to:
- manually inspect files,
- repair damaged data,
- and understand stored structures.

---

# Versioning Considerations

Future versions of the application may eventually require:
- migration tools,
- backward compatibility,
- and version tracking.

Possible future format:

```text
[DATA_VERSION]
1.0
```

---

# Performance Considerations

As collections grow larger, future optimization may include:
- indexing,
- lightweight databases,
- caching systems,
- and optimized search structures.

However, readability and modularity remain higher priorities during early development.

---

# Architectural Rules

## Keep Data Human Readable

Preferred:

```text
Simple text formats
INI files
Readable structures
```

Avoid:
- overly complex binary systems,
- opaque storage formats,
- or unreadable serialization.

---

## Keep Data Modular

Separate:
- ideas,
- journals,
- projects,
- and settings

into dedicated storage systems.

---

## Keep AI Metadata Separate

AI-generated content should never overwrite original user content.

Good:

```text
Original content stored separately
AI metadata stored independently
```

---

## Keep Parsing Centralized

Data parsing should remain isolated inside:
- file systems,
- managers,
- or dedicated parsers.

Avoid:
- scattered parsing logic throughout the application.

---

# Long-Term Vision

The Data Layer is intended to become the foundation for:
- productivity systems,
- knowledge systems,
- AI systems,
- search systems,
- and future analytics.

The long-term goal is to create a storage architecture that remains:
- scalable,
- readable,
- modular,
- and future-proof

while still preserving the retro offline-first philosophy of the application.