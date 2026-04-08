# Multi-Dog Mode - Mini PRD

> **Feature:** Multi-Dog Mode
> **Goal:** Extend multi-dog management capabilities to the Home Tab for activity logging and viewing

---

## Feature Overview

Currently, users can add multiple pets in Settings. This feature extends multi-dog mode to the Home Tab, including:
1. Selecting a dog when adding activities
2. Filtering views by dog
3. Displaying and managing multi-dog records

---

## 1. Dog Selection When Adding Activities

### Feature Description
Add a Dog Picker to the Add Activity View, allowing users to select one dog or all dogs.

### UI Layout
```
Add Activity View
+-------------------------------------+
|                                     |
|  Activity Type                      |
|  +-----------------------------+    |
|  | Pee  Poop  Meal  Walk  ... |    |
|  +-----------------------------+    |
|                                     |
|  For                                |
|  +------------------------------+   |
|  | [All] [Sparky] [Bella]       |   |  <-- Chip style, multi-select
|  +------------------------------+   |
|                                     |
|  Time                               |
|  ...                                |
|                                     |
+-------------------------------------+
```

### Interaction Details

| Item | Description |
|------|-------------|
| **Component Style** | Chip (horizontal layout, scrollable) |
| **Options** | "All" + each dog's name |
| **Selection Logic** | Tap "All" = select all; tap individual dog = deselect "All", supports multi-select |
| **Default Value** | Remembers last selection |
| **Single Dog Scenario** | Hides this component when only one dog exists |

### Basic Flow
1. Open Add Activity View
2. Dog Picker defaults to last selection
3. User can tap chips to change selection
4. On save, the system creates associated records for each selected dog

---

## 2. Home Tab Filter

### Feature Description
Add a Dog filter to the [...] filter menu, alongside the existing Activity Type filter. Supports single and multi-select.

### UI Layout
```
Tap [...] to open
+-------------------------------------+
|  Filter by                          |
+-------------------------------------+
|  Activity Type                  >   |
|  Dog                            >   |  <-- New
+-------------------------------------+
|  x Clear Filters                    |
+-------------------------------------+

Dog Submenu
+-------------------------------------+
|  All Dogs                       v   |
|  [x] Sparky                        |  <-- Multi-select
|  [x] Bella                         |
+-------------------------------------+
```

### Interaction Details

| Item | Description |
|------|-------------|
| **Selection Method** | Multi-select (checkboxes) |
| **"All Dogs"** | Selecting it deselects all individual selections; deselecting all individuals auto-selects "All Dogs" |
| **Default Value** | Remembers last filter state |
| **Status Indicator** | [...] button shows a dot when filters are active |
| **Persistence** | Filter state preserved after closing the app |

---

## 3. Multi-Dog Display Logic Across Views

### 3.1 List View

#### Display Rules
- Each activity record corresponds to a single dog
- When a user selects multiple dogs (e.g., Sparky + Bella), records display as **grouped cards** that are visually linked

#### UI Layout
```
Single dog record (standard display)
+-------------------------------------+
|  08:15   Breakfast                  |
|          Sparky                     |
+-------------------------------------+

Multi-dog record (grouped card)
+-------------------------------------+
|  08:30   Walk                       |
|  +-----------------------------+    |
|  |  Sparky                     |    |
|  +-----------------------------+    |
|  |  Bella                      |    |
|  +-----------------------------+    |
|          Morning walk in the park   |  <-- Shared note
+-------------------------------------+
```

#### Filter Behavior
- When filtering by a specific dog, only that dog's records are shown
- In multi-dog grouped cards, only the filtered dog is displayed

---

### 3.2 Three-Day View

#### Time Block Display Rules
- Default display: total activity count for **all dogs** within the time period
- Filtered display: total activity count for **filtered dogs** within the time period

#### Time Block Popup
- Display logic matches List View
- Multi-dog records use grouped cards

---

### 3.3 Week View

#### Stats Card Display Rules
- Default display: activity statistics for **all dogs** for the day
- Filtered display: activity statistics for **filtered dogs** for the day

#### UI Example
```
Default (All Dogs)          Filtered (Sparky only)
+---------+                 +---------+
| Mon 9   |                 | Mon 9   |
|         |                 |         |
| Pee x5  |  <-- Both dogs | Pee x3  |  <-- Sparky only
| Poop x3 |                | Poop x2 |
| Meal x4 |                | Meal x2 |
| Walk x2 |                | Walk x1 |
+---------+                 +---------+
```

---

### 3.4 Month View

#### Heatmap Display Rules
- Default display: activity frequency for **all dogs** for the day
- Filtered display: activity frequency for **filtered dogs** for the day

#### Date Popup
- Display logic matches List View
- Multi-dog records use grouped cards
- Shows per-dog breakdown with activity counts
- Includes total activity count for the day

---

## 4. Editing and Deleting Multi-Dog Records

### Rules
Multi-dog records are treated as a **single activity**:

| Action | Behavior |
|--------|----------|
| **Delete** | Deleting any one record deletes all dog records for that activity |
| **Edit** | Editing any one record edits all dog records for that activity |

### Delete Confirmation Prompt
```
+-------------------------------------+
|                                     |
|  Delete Activity?                   |
|                                     |
|  This will delete the activity      |
|  for all dogs (Sparky, Bella).      |
|                                     |
|  [Cancel]              [Delete]     |
|                                     |
+-------------------------------------+
```

---

## 5. Data Model Changes

### ActivityLog Model Adjustments
```
ActivityLog
|-- id: UUID
|-- groupId: UUID        <-- New: links multi-dog records for the same activity
|-- dogId: UUID          <-- Associates with a single dog
|-- typeId: UUID
|-- timestamp: Date
|-- note: String?
|-- photo: Data?
|-- createdAt: Date
|-- updatedAt: Date
```

- Activities involving multiple dogs share the same `groupId`
- Delete/edit operations use `groupId` for associated operations

---

## 6. Development Checklist

### Add Activity
- [ ] Dog Picker component (Chip style)
- [ ] Support single-select / multi-select / "All"
- [ ] Remember last selection
- [ ] Hide component when only one dog
- [ ] Create multiple linked records on save

### Filter
- [ ] Add Dog filter to [...] menu
- [ ] Support multi-select
- [ ] Persist filter state
- [ ] Filter status indicator

### List View
- [ ] Standard single-dog record display
- [ ] Multi-dog grouped cards
- [ ] Correct filtering behavior

### Three-Day View
- [ ] Time block counts include all dogs / filtered dogs
- [ ] Popup displays grouped cards

### Week View
- [ ] Stats card count logic
- [ ] Recalculate on filter change

### Month View
- [ ] Heatmap count logic
- [ ] Popup displays per-dog grouped statistics

### Edit/Delete
- [ ] groupId linking logic
- [ ] Delete confirmation prompt copy
- [ ] Batch delete/edit logic

---

*End of document*
