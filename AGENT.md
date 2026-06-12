# HimaWari Android Project Guidelines for AI Agents

## Project Overview
HimaWari (葵) is an Android chat application implemented using WebSockets.
It supports user registration, login, single chat (planned), and group chat functionalities.
The application allows users to persist messages locally and handle switching between multiple chat groups.

## Tech Stack & Architecture
- **Language**: Kotlin (jvmTarget = '1.8')
- **UI Framework**: Jetpack Compose (Material3, Material)
- **Networking**: Ktor Client (OkHttp, WebSockets, Content Negotiation, Serialization with kotlinx.json and Gson)
- **Local Database**: Room (with KSP compiler)
- **Asynchronous & State**: Kotlin Coroutines, ViewModel with LiveData/StateFlow
- **Image Loading**: Coil Compose
- **Other Libraries**: Accompanist (Pager, System UI Controller), Paging 3, WorkManager, ConstraintLayout Compose.

## Directory Structure
- `app/src/main/java/com/anki/hima/` - The main package directory.
  - `ui/` - Contains Jetpack Compose UI screens, activities, and themes.
  - `viewmodel/` - Contains ViewModels.
  - `utils/` - Contains utility classes, data classes (`bean`), repositories, and DAOs.
  - `app/` - Contains the Application class.

## Build and Run
- The project uses Gradle for building.
- To build a debug APK, run: `./gradlew assembleDebug`
- To run tests, run: `./gradlew test`
- JDK 11 or higher might be required to build with AGP 7.4.2, ensure your environment matches.

## Coding Guidelines
1. **UI**: All new UI components must be built using Jetpack Compose. Follow Material Design guidelines.
2. **Network**: Use Ktor client for network requests and WebSockets.
3. **Database**: Use Room for data persistence. Ensure schemas are properly exported and version migrations are handled.
4. **State Management**: Use ViewModels to manage UI state, and collect states in Compose using `collectAsState()`.
5. **Permissions**: The app requests `READ_EXTERNAL_STORAGE` and `WRITE_EXTERNAL_STORAGE`, as well as file management permissions on newer Android versions. Ensure any feature requiring file access correctly handles these permissions.
6. **Architecture**: Follow MVVM-like patterns separating UI components, ViewModels, and Data Repositories.

## Agent Instructions
- When editing build files, maintain compatibility with `build.gradle` configurations (AGP 7.4.2, Kotlin 1.8.10).
- When asked to add features, refer to the README.md for the scope of the project.
- Do not edit generated code (like Room DB implementations or KSP outputs). Always modify the source Kotlin files.
