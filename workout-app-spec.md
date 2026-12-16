# Workout Tracker App - Project Specification

## 1. App Overview

**Project Name:** Ton  
**Type:** iOS Workout Tracking App  
**Core Functionality:** A simple, local-only workout logging app similar to Strong Pro. Track workouts, create templates, log sets/reps/weight - no cloud required.  
**Target Users:** Personal fitness enthusiasts who want a simple, reliable workout logger without cloud subscriptions.

---

## 2. Core Features (MVP)

### 2.1 Exercise Library
- Pre-loaded exercise database (100+ common exercises)
- Exercise fields: name, muscle group, equipment type
- Add custom exercises
- Search/filter exercises by name or muscle group

### 2.2 Workout Logging
- Start empty workout OR use template
- Add exercises to workout
- For each exercise, log multiple sets:
  - Weight (kg/lbs)
  - Reps
  - RPE (optional)
  - Mark set as complete
- Rest timer between sets (built-in countdown)
- Add notes to workout
- Delete/reorder exercises via drag-and-drop

### 2.3 Templates
- Create unlimited workout templates
- Name template (e.g., "Push Day", "Leg Day", "Full Body")
- Add exercises with default sets/reps/weight
- Edit template anytime
- Delete templates
- Use template to start workout

### 2.4 Workout History
- View past workouts by date
- See exercises performed, sets, weights, reps
- Workout details view
- Delete past workouts

### 2.5 Progress Tracking (Basic)
- Personal records (PR) per exercise (max weight)
- Total volume per workout
- Workout count/streak

### 2.6 Settings
- Weight unit toggle (kg/lbs)
- Default rest timer duration

---

## 3. Data Model

### Exercise
```
- id: UUID
- name: string
- muscleGroup: string (chest, back, legs, shoulders, arms, core)
- equipment: string (barbell, dumbbell, machine, bodyweight, cable)
- isCustom: boolean
```

### Template
```
- id: UUID
- name: string
- exercises: TemplateExercise[]
- createdAt: timestamp
- updatedAt: timestamp
```

### TemplateExercise
```
- exerciseId: UUID
- targetSets: number
- targetReps: number
- targetWeight: number (optional)
- order: number
```

### Workout
```
- id: UUID
- date: timestamp
- exercises: WorkoutExercise[]
- notes: string
- duration: number (seconds)
- templateId: UUID? (if started from template)
```

### WorkoutExercise
```
- exerciseId: UUID
- sets: WorkoutSet[]
- order: number
```

### WorkoutSet
```
- weight: number
- reps: number
- rpe: number? (1-10)
- isCompleted: boolean
- timestamp: timestamp
```

---

## 4. Design Requirements

- **Dark Mode Only** - Primary UI optimized for gym environments (often dim lighting)
- **Minimalist UI** - Clean, distraction-free interface
- **Large Touch Targets** - Easy to tap with sweaty hands
- **Fast Data Entry** - Large number inputs, minimal taps per set
- **One-Handed Operation** - Designed for phone-in-hand gym use

## 5. Technology Stack

### Recommended: React Native + Expo + Tamagui

| Layer | Technology |
|-------|------------|
| Framework | React Native (Expo) |
| UI Library | Tamagui (shadcn-like, fast) |
| Navigation | Expo Router |
| Storage | AsyncStorage (simple) or expo-sqlite (robust) |
| State | React Context or Zustand |
| Icons | @expo/vector-icons |

### Alternative: SwiftUI (Native iOS)
- Use SwiftData or Core Data for storage
- Native iOS components
- No cross-platform capability

---

## 6. Screen Structure

```
App
├── Home (Dashboard)
│   ├── Quick Start Workout
│   ├── Recent Workouts
│   └── Stats Summary
├── Exercises
│   ├── Exercise List (searchable)
│   └── Exercise Detail (optional)
├── Templates
│   ├── Template List
│   ├── Create/Edit Template
│   └── Template Detail
├── History
│   ├── Workout History List
│   └── Workout Detail
└── Settings
    ├── Weight Unit
    ├── Rest Timer Default
    └── About
```

---

## 7. Development Phases

### Phase 1: Foundation (Week 1)
- [ ] Set up Expo + Tamagui project
- [ ] Implement data layer (storage + models)
- [ ] Build Exercise Library screen + CRUD
- [ ] Build basic workout logging flow

### Phase 2: Templates (Week 1-2)
- [ ] Template list screen
- [ ] Create/Edit template flow
- [ ] Start workout from template

### Phase 3: History & Stats (Week 2)
- [ ] Workout history list
- [ ] Workout detail view
- [ ] Basic PR tracking

### Phase 4: Polish (Week 2-3)
- [ ] Settings screen
- [ ] Rest timer
- [ ] Dark mode styling
- [ ] Testing & refinements

---

## 7. UI/UX Best Practices (from research)

- **Fast onboarding** - Get to first workout in under 60 seconds
- **Minimal friction** - Smart defaults, pre-filled values from last workout
- **Large inputs** - Weight/reps fields big and easy to tap
- **Visual hierarchy** - Current set highlighted, completed sets subtle
- **Quick rest timer** - One tap to start, visible countdown
- **PR celebration** - Visual indicator when user beats previous record
- **No clutter** - Focus on logging, hide advanced features

**Strong App for reference:**
- Clean, minimal interface
- Large tap targets for gym use
- Quick data entry (large number inputs)
- Prominent rest timer
- Clear exercise names with muscle group indicators

**Design Principles:**
- Dark mode only (gym lighting)
- Fast one-handed operation
- Minimal taps to log a set
- No clutter - focus on logging

---

## 9. Local Storage Strategy

### Option A: AsyncStorage (Simple)
- Store JSON strings
- Good for MVP
- Load all data on app start

### Option B: expo-sqlite (Recommended)
- SQLite database
- Better performance for larger datasets
- Full CRUD queries
- Recommended for workout history growth

---

## 10. Out of Scope (v1)

- Cloud sync
- Social features
- Apple Watch app
- Video demonstrations
- Nutrition tracking
- AI-generated programs
- Sharing workouts

---

## 11. UI Color Palette (Dark Mode)

| Element | Color |
|---------|-------|
| Background | #121212 (deep black) |
| Surface/Cards | #1E1E1E |
| Primary Accent | #00D4AA (teal/green - gym energy) |
| Secondary | #3B82F6 (blue) |
| Text Primary | #FFFFFF |
| Text Secondary | #A0A0A0 |
| Success/PR | #FFD700 (gold) |
| Error | #EF4444 (red) |
| Border | #2D2D2D |

## 12. Success Criteria

- [ ] Dark mode only - no light mode toggle
- [ ] Can create custom exercises
- [ ] Can create unlimited templates
- [ ] Can log workouts with sets/reps/weight
- [ ] Can view workout history
- [ ] Data persists locally (no data loss)
- [ ] Works offline 100%
- [ ] Fast UI (no lag when logging sets)
- [ ] Simple, minimalist design
