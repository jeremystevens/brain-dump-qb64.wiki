# Module Documentation

This page documents the major modules used throughout the QB64 Retro Idea Management System.

The project follows a modular architecture where each major feature is separated into its own `.bas` file or subsystem.

---

# Module Documentation Format

Each module should document:

- Purpose
- Responsibilities
- Dependencies
- Related Systems
- Future Expansion Plans

Recommended format:

```text
Module Name
Purpose
Responsibilities
Dependencies
Related Systems
Future Plans
```

---

# Core Modules

# app_main.bas

## Purpose
Primary application entry point.

## Responsibilities
- Application startup
- Main loop
- Event routing
- Initial system loading

## Dependencies
- config.bas
- ui_manager.bas
- file_manager.bas

## Related Systems
- Entire application

## Future Plans
- Plugin loading
- Boot sequence integration
- Startup diagnostics

---

# config.bas

## Purpose
Global application configuration management.

## Responsibilities
- Load configuration
- Save configuration
- Store runtime settings

## Dependencies
- file_manager.bas

## Related Systems
- All major systems

## Future Plans
- Multiple configuration profiles
- Portable mode support

---

# file_manager.bas

## Purpose
Centralized file handling system.

## Responsibilities
- File reading
- File writing
- Data persistence
- Export management

## Dependencies
- None

## Related Systems
- Export systems
- Save systems
- Journals
- Projects

## Future Plans
- Backup systems
- Auto-save support
- Data recovery

---

# ui_manager.bas

## Purpose
Centralized UI coordination.

## Responsibilities
- Window management
- UI state tracking
- Screen updates
- Input routing

## Dependencies
- retro_ui.bas
- window_renderer.bas

## Related Systems
- Entire UI layer

## Future Plans
- Dynamic layouts
- Dockable windows
- Multi-panel views

---

# Search Modules

# search_engine.bas

## Purpose
Core search system.

## Responsibilities
- Search indexing
- Query matching
- Result ranking
- Search execution

## Dependencies
- search_parser.bas
- search_filters.bas

## Related Systems
- Idea database
- Knowledge systems

## Future Plans
- Fuzzy searching
- Weighted ranking
- Search caching

---

# search_parser.bas

## Purpose
Handles parsing of search queries.

## Responsibilities
- Token parsing
- Query cleanup
- Keyword extraction
- Search syntax handling

## Dependencies
- string_helpers.bas

## Related Systems
- search_engine.bas

## Future Plans
- Advanced operators
- Boolean logic
- Context-aware parsing

---

# search_filters.bas

## Purpose
Search filtering system.

## Responsibilities
- Priority filtering
- Favorites filtering
- Date filtering
- Tag filtering

## Dependencies
- search_engine.bas

## Related Systems
- Favorites system
- Priority system

## Future Plans
- Dynamic filter presets
- Smart filters

---

# Retro UI Modules

# retro_ui.bas

## Purpose
Main retro interface system.

## Responsibilities
- Terminal rendering
- Retro styling
- Fullscreen UI control

## Dependencies
- ascii_panels.bas
- crt_effects.bas

## Related Systems
- Entire visual layer

## Future Plans
- Animated transitions
- Theme-specific rendering
- Terminal boot screens

---

# ascii_panels.bas

## Purpose
ASCII window and panel renderer.

## Responsibilities
- Border rendering
- Panel drawing
- ASCII layout systems

## Dependencies
- window_renderer.bas

## Related Systems
- retro_ui.bas

## Future Plans
- Dynamic resizing
- Custom border themes
- Animated ASCII frames

---

# crt_effects.bas

## Purpose
CRT simulation system.

## Responsibilities
- Scanline effects
- Flicker simulation
- Glow rendering
- Visual distortion

## Dependencies
- retro_ui.bas

## Related Systems
- Theme system
- Rendering systems

## Future Plans
- Adjustable CRT intensity
- Curved screen simulation
- VHS-style effects

---

# window_renderer.bas

## Purpose
Low-level UI rendering system.

## Responsibilities
- Draw windows
- Manage coordinates
- Render layouts

## Dependencies
- None

## Related Systems
- ascii_panels.bas
- retro_ui.bas

## Future Plans
- Layered rendering
- Z-index support
- UI animations

---

# theme_manager.bas

## Purpose
Theme loading and management system.

## Responsibilities
- Theme loading
- Theme switching
- Color management
- Theme persistence

## Dependencies
- file_manager.bas

## Related Systems
- CRT effects
- Retro UI
- Audio systems

## Future Plans
- Theme packages
- Theme editor
- User-created themes

---

# Audio Modules

# sound_manager.bas

## Purpose
Centralized sound playback system.

## Responsibilities
- UI sounds
- Event sounds
- Playback management

## Dependencies
- retro_audio.bas

## Related Systems
- Retro UI
- Notifications
- Theme system

## Future Plans
- Positional sound simulation
- Dynamic ambience
- Audio profiles

---

# retro_audio.bas

## Purpose
Retro-inspired audio system.

## Responsibilities
- Retro sound effects
- Terminal ambience
- Theme-aware audio

## Dependencies
- sound_manager.bas

## Related Systems
- Theme system
- UI system

## Future Plans
- Tape hiss simulation
- CRT hum ambience
- BBS modem sounds

---

# Productivity Modules

# project_manager.bas

## Purpose
Project organization system.

## Responsibilities
- Project creation
- Project storage
- Project tracking

## Dependencies
- file_manager.bas

## Related Systems
- Task system
- Milestone system

## Future Plans
- Nested projects
- Project templates
- Timeline views

---

# task_manager.bas

## Purpose
Task tracking system.

## Responsibilities
- Task creation
- Task completion
- Priority tracking

## Dependencies
- project_manager.bas

## Related Systems
- Milestone system

## Future Plans
- Recurring tasks
- Smart reminders
- Progress tracking

---

# milestone_tracker.bas

## Purpose
Milestone tracking system.

## Responsibilities
- Milestone management
- Progress tracking
- Completion statistics

## Dependencies
- project_manager.bas

## Related Systems
- Task system

## Future Plans
- Progress visualization
- Milestone analytics

---

# journal_manager.bas

## Purpose
Daily journaling system.

## Responsibilities
- Journal entry creation
- Date management
- Journal browsing

## Dependencies
- date_helpers.bas

## Related Systems
- Search system
- Thought stream system

## Future Plans
- Mood tracking
- Timeline navigation
- Journal analytics

---

# Knowledge Modules

# idea_links.bas

## Purpose
Idea relationship management.

## Responsibilities
- Link creation
- Relationship storage
- Idea references

## Dependencies
- relationship_engine.bas

## Related Systems
- Brain map
- Search system

## Future Plans
- Bidirectional links
- Semantic linking
- Link scoring

---

# relationship_engine.bas

## Purpose
Processes knowledge relationships.

## Responsibilities
- Relationship analysis
- Link validation
- Graph logic

## Dependencies
- idea_links.bas

## Related Systems
- Brain map systems

## Future Plans
- Weighted relationships
- Context clustering

---

# brain_map.bas

## Purpose
Visual knowledge graph system.

## Responsibilities
- Node generation
- Link visualization
- Graph navigation

## Dependencies
- graph_renderer.bas

## Related Systems
- Idea linking system

## Future Plans
- Interactive navigation
- Zoomable maps
- Dynamic layouts

---

# graph_renderer.bas

## Purpose
Knowledge graph renderer.

## Responsibilities
- Draw nodes
- Draw connections
- Graph layout rendering

## Dependencies
- brain_map.bas

## Related Systems
- Knowledge systems

## Future Plans
- Animated graph transitions
- Real-time graph updates

---

# AI Modules

# ai_assistant.bas

## Purpose
Future local AI assistant.

## Responsibilities
- Offline assistance
- Context suggestions
- Idea support

## Dependencies
- AI systems

## Related Systems
- Knowledge systems
- Search systems

## Future Plans
- Local LLM integration
- Semantic analysis
- Conversational workflows

---

# ai_tagging.bas

## Purpose
Automatic tagging system.

## Responsibilities
- Smart tag generation
- Keyword extraction
- Content classification

## Dependencies
- keyword_engine.bas

## Related Systems
- Search systems
- Knowledge systems

## Future Plans
- Semantic categorization
- Learning tag patterns

---

# idea_summarizer.bas

## Purpose
Idea summarization engine.

## Responsibilities
- Summary generation
- Key point extraction
- Compression of long entries

## Dependencies
- AI systems

## Related Systems
- Journals
- Projects
- Knowledge systems

## Future Plans
- Multi-summary modes
- Context summaries

---

# duplicate_detector.bas

## Purpose
Detect duplicate or similar ideas.

## Responsibilities
- Similarity comparison
- Duplicate detection
- Idea merging suggestions

## Dependencies
- Search systems

## Related Systems
- AI systems
- Knowledge systems

## Future Plans
- Semantic similarity scoring
- Auto merge suggestions

---

# Shared Helper Modules

# string_helpers.bas

## Purpose
Shared string utility functions.

## Responsibilities
- Text cleanup
- Parsing helpers
- Formatting helpers

## Dependencies
- None

## Related Systems
- Entire application

---

# date_helpers.bas

## Purpose
Date utility functions.

## Responsibilities
- Date formatting
- Timestamp generation
- Time calculations

## Dependencies
- None

## Related Systems
- Journals
- Tasks
- Milestones

---

# math_helpers.bas

## Purpose
General mathematical utilities.

## Responsibilities
- Coordinate math
- Graph calculations
- Utility calculations

## Dependencies
- None

## Related Systems
- Brain maps
- Rendering systems

---

# Final Recommendation

Every major feature added to the application should:
- receive its own module,
- document its purpose,
- define its responsibilities,
- and avoid tightly coupling itself to unrelated systems.

Keeping modules isolated and clearly documented is one of the most important long-term architectural decisions in the entire project.