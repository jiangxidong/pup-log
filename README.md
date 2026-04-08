# PupLog

**Comprehensive health and activity tracking for every dog in the household.**

PupLog is an iOS app that helps dog owners log walks, meals, bathroom breaks, vet visits, and milestones -- with full multi-dog support. Whether you have one puppy or a house full of dogs, PupLog keeps all their records organized in a single, intuitive timeline.

> Built with Swift and SwiftUI. Designed for iOS.

---

## Problem Statement

Dog owners -- especially those with multiple dogs -- struggle to maintain consistent records of their pets' daily activities and health events. Existing solutions fall short in several ways:

- **No multi-dog awareness.** Most pet tracking apps are designed for a single pet. Owners with 2+ dogs must maintain separate logs or resort to spreadsheets, leading to fragmented and incomplete records.
- **Activity logging is too slow.** When you're juggling leashes, treats, and two excited dogs at the park, you need one-tap logging -- not a multi-step form.
- **No timeline perspective.** Isolated data points (a walk here, a meal there) lack context. Owners need to see patterns across days and weeks to spot health changes or schedule inconsistencies.
- **Vet visit preparation is stressful.** When the vet asks "when did the symptoms start?" or "how has their appetite been?", owners scramble through memory instead of reviewing a clear activity history.

### Product Evolution

PupLog began as an MVP focused on single-dog activity logging -- solving the core problem of quick, low-friction daily tracking. As real users adopted the app, two patterns emerged: owners wanted richer timeline views to spot patterns, and multi-dog households needed a way to manage all their pets in one place. This led to a feature expansion phase adding multiple view modes (list, 3-day, week, and month views), followed by the v3 Multi-Dog Mode -- a fundamental architecture update that extended dog selection, filtering, and grouped records across every view in the app.

---

## User Personas

### Primary: The Single-Dog Owner
- **Profile:** First-time or experienced dog owner with one dog, wants to build consistent care habits
- **Goals:** Log daily walks, meals, and bathroom breaks quickly; review weekly patterns; prepare for vet visits with activity history
- **Frustrations:** Forgets whether the dog was fed or walked; no easy way to share care responsibilities with family members
- **Needs:** One-tap activity logging, daily summary view, simple and fast interface

### Secondary: The Multi-Dog Household
- **Profile:** Family or individual with 2-4 dogs, managing different schedules, dietary needs, and health conditions
- **Goals:** Track each dog's activities independently while logging shared activities (group walks, feeding time) efficiently
- **Frustrations:** Existing apps force separate logins or profiles per pet; logging the same walk for three dogs requires three separate entries
- **Needs:** Dog picker for shared activities, per-dog filtering, grouped records that link related activities

---

## User Journey

| Step | Action | Experience |
|------|--------|------------|
| 1. Setup | Add dogs in Settings with name and details | Simple profile creation for each pet |
| 2. First Log | Tap "+" to log an activity, select type and dog | Activity type icons for quick selection; Dog Picker chips for multi-dog households |
| 3. Daily Use | Log walks, meals, bathroom breaks throughout the day | One-tap logging with remembered preferences; single-dog owners see a streamlined view |
| 4. Review Timeline | Switch between List, 3-Day, Week, and Month views | List view shows chronological entries; Week view shows activity counts per day; Month view shows heatmap patterns |
| 5. Filter by Dog | Use the filter menu to view one dog's records | Multi-dog grouped cards collapse to show only the selected dog; all views respect the filter |
| 6. Vet Preparation | Review activity history before appointments | Month heatmap reveals frequency changes; List view provides detailed chronological records |
| 7. Shared Activities | Log a group walk for all dogs at once | Select multiple dogs in Dog Picker; system creates linked records sharing the same note and timestamp |

---

## User Stories

1. **As a** dog owner, **I want** to log a walk or meal with a single tap, **so that** I can track my dog's daily activities without interrupting my routine.

2. **As a** multi-dog owner, **I want** to select which dogs participated in an activity, **so that** a single group walk creates linked records for each dog automatically.

3. **As a** user reviewing my dog's week, **I want** to see activity counts and patterns across different time views, **so that** I can identify changes in routine or health indicators.

4. **As a** multi-dog household member, **I want** to filter all views by a specific dog, **so that** I can focus on one pet's records without noise from other dogs.

5. **As a** dog owner preparing for a vet visit, **I want** to review my dog's activity history over the past month, **so that** I can provide accurate information about their routine and any changes.

---

## Features

### Activity Logging
| Feature | Description |
|---------|-------------|
| Quick Activity Logging | Icon-based activity type selection (walk, meal, bathroom, sleep, medication, custom) with one-tap entry |
| Dog Picker | Chip-style multi-select for choosing which dogs an activity applies to; remembers last selection |
| Grouped Records | Activities logged for multiple dogs share a groupId, displayed as visually linked cards |
| Smart Defaults | Remembers last selected dog and activity preferences to minimize repeated input |

### Timeline Views
| Feature | Description |
|---------|-------------|
| List View | Chronological activity feed with single-dog and multi-dog grouped card display |
| Three-Day View | Time-block overview showing activity density; tap to expand details in popup |
| Week View | Daily stats cards with per-activity-type counts; filterable by dog |
| Month View | Heatmap visualization of activity frequency; date popup shows per-dog breakdown |

### Multi-Dog Management
| Feature | Description |
|---------|-------------|
| Per-Dog Filtering | Filter across all views by one or more dogs; filter state persists across sessions |
| Linked Edit/Delete | Editing or deleting any record in a multi-dog group affects all linked records |
| Single-Dog Optimization | Dog Picker automatically hidden when only one dog exists for a cleaner interface |
| Filter Status Indicator | Visual dot on filter button when filters are active |

### Data and Privacy
| Feature | Description |
|---------|-------------|
| Local Data Storage | All data stored on-device; no accounts, no cloud sync required |
| Activity Notes | Optional text notes and photo attachments for any activity record |
| Persistent Preferences | Filter states, dog selections, and view preferences saved across app sessions |

---

## Architecture

```mermaid
graph TD
    subgraph Presentation Layer
        A[Home Tab] --> B[List View]
        A --> C[3-Day View]
        A --> D[Week View]
        A --> E[Month View]
        F[Add Activity View] --> G[Dog Picker]
        F --> H[Activity Type Selector]
        I[Settings] --> J[Dog Profile Manager]
    end

    subgraph Business Logic
        K[Activity Logger] --> L[Group Record Manager]
        M[Filter Engine] --> N[Per-Dog Filter]
        M --> O[Activity Type Filter]
        P[Stats Calculator] --> Q[Per-Dog Aggregation]
    end

    subgraph Data Layer
        R[ActivityLog Model]
        S[Dog Model]
        T[Filter State]
    end

    B --> M
    C --> M
    D --> P
    E --> P
    F --> K
    K --> R
    L --> R
    M --> R
    J --> S
```

### Tech Stack
| Layer | Technology |
|-------|-----------|
| UI Framework | SwiftUI |
| Language | Swift |
| Platform | iOS |
| Architecture | Local-only, on-device storage |
| Navigation | Tab-based with modal activity entry |

### Key Technical Decisions
- **groupId for multi-dog records:** A shared UUID links activity records created for multiple dogs in the same event, enabling batch edit/delete operations and grouped display.
- **Filter persistence:** Filter state (selected dogs, activity types) persists across app sessions and applies consistently across all four timeline views.
- **Single-dog optimization:** The Dog Picker component auto-hides when only one dog profile exists, keeping the interface clean for single-dog owners while scaling naturally for multi-dog households.

---

## Documentation

Explore the [`docs/`](docs/) folder for detailed product documentation:

- **[Multi-Dog Mode PRD (v3)](docs/prd-v3-multi-dog-mode.md)** -- Complete product requirements for the multi-dog architecture, including UI specifications, interaction details, data model changes, and development checklist
