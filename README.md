# DojoFlow

Offline-first Android workout planner and exercise tracker (`com.dojoflow.app`) built with Kotlin, Jetpack Compose, and Room.

## Features

- **Weekly Planner** (`ui/planner`): Organizes daily training routines and links directly into the active day's workout.
- **Exercise Library & Editor** (`ui/library`, `ui/editor`): Pre-seeded catalog covering core, squats/lunges, pushups, dumbbell movements, and martial arts drills (`data/seed`), plus custom exercise creation and local photo attachment (`PhotoStorageHelper`).
- **Workout Player** (`ui/player`): Step-by-step execution view for a day's planned exercises.
- **Progress & Streaks** (`ui/progress`): Persists workout logs in Room and computes training streaks (`StreakCalculator`).
- **Theme Toggle**: Supports light and dark Material 3 themes from the top app bar.

## Tech Stack

- **Language & Build**: Kotlin 2.1.10, Android Gradle Plugin 8.9.1, Java 17 (with core library desugaring)
- **SDK**: `minSdk 26`, `targetSdk 35`, `compileSdk 35`
- **UI**: Jetpack Compose (BOM `2025.02.00`), Material 3, Navigation Compose 2.8.8, Coil 2.7.0
- **Persistence**: Room 2.6.1 with KSP
- **Tests**: JUnit 4, `kotlinx-coroutines-test` (`app/src/test/java/com/dojoflow/app/DojoCatalogAndStreakTest.kt`)

## Project Layout

```
app/src/main/java/com/dojoflow/app/
├── data/
│   ├── local/       # Room database, DAOs, entities, converters
│   ├── model/       # Domain enums
│   ├── repository/  # DojoRepository, StreakCalculator, PhotoStorageHelper
│   └── seed/        # Default weekly plan and exercise catalog seeds
└── ui/
    ├── components/  # Shared Compose components
    ├── editor/      # Exercise editor screen & ViewModel
    ├── library/     # Exercise list & detail screens
    ├── navigation/  # DojoAppShell and NavHost
    ├── planner/     # Weekly planner screen & ViewModel
    ├── player/      # Workout player screen & ViewModel
    ├── progress/    # Streak & log screen & ViewModel
    └── theme/       # Material 3 colors, typography, motion
```

## Building & Testing

This repository does not include a Gradle wrapper (`gradlew`). Open the project in Android Studio (which provisions Gradle and `local.properties`), or use a local Gradle installation:

```bash
gradle testDebugUnitTest
gradle assembleDebug
```
