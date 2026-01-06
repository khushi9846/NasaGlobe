# NasaGlobe
🌍 ComposeWorldWind – 3D Globe Demo (POC)

Status: ⚠️ Proof of Concept (POC)
Maintenance: ❌ Not actively maintained
Intended Use: Exploration, demos, learning, internal experiments

Overview

ComposeWorldWind is a proof-of-concept Android application that demonstrates how to embed a NASA WorldWind 3D globe inside a Jetpack Compose–based UI using AndroidView.

The project focuses on visual interaction and experimentation, not production readiness.

⚠️ Project Status & Maintenance

Important Notice

This project is not actively maintained

APIs, dependencies, and build configuration may break with future updates

No backward compatibility guarantees

Not recommended for direct production use

Use this repository as:

A reference implementation

A visual demo

A learning resource

✨ Key Features

🌐 3D Earth globe using NASA WorldWind

🧩 Hybrid UI:

Jetpack Compose for UI

WorldWind (OpenGL / SurfaceView) for rendering

📍 Static markers for predefined locations

✈️ Animated curved arcs between locations

🎴 Destination selector using Compose cards

🎥 Camera repositioning based on selection

🧱 Technical Stack
Layer	Technology
Language	Kotlin
UI	Jetpack Compose
Globe Rendering	NASA WorldWind (Android)
Interop	AndroidView
Animation	Kotlin Coroutines
Build System	Gradle
Min SDK	24
🧠 Architectural Notes
Compose UI Layer
   |
   |-- AndroidView
          |
          |-- WorldWindow (SurfaceView)
                 |
                 |-- Background Layer
                 |-- Atmosphere Layer
                 |-- Star Field Layer
                 |-- Marker Layer
                 |-- Path / Arc Layer

Important Observations

WorldWind is imperative and OpenGL-based

Compose is not used for rendering the globe

UI and rendering are loosely coupled

Care must be taken with lifecycle and redraws

⚠️ Known Limitations

❌ Not Compose-native (uses SurfaceView)

❌ No ViewModel / state hoisting

❌ No configuration-change handling

❌ No memory or performance optimization

❌ No test coverage

❌ Hardcoded locations and assets

❌ Limited error handling

🚫 Not Suitable For

Production apps

Mission-critical navigation

Long-term maintained codebases

Heavy real-time interactions

Frequent dependency upgrades

✅ Suitable For

Proof of concepts (POC)

Visual demos

Learning OpenGL + Compose interop

Internal experiments

Technical exploration

🔧 Integration Notes (Important)

If you plan to integrate or extend this project:

You MUST:

Pin dependency versions strictly

Test across device configurations

Handle SurfaceView lifecycle manually

Avoid frequent Compose recompositions over the globe

Expect breaking changes in WorldWind

Recommended Improvements:

Introduce ViewModel layer

Isolate WorldWind logic

Move hardcoded data to config/models

Add lifecycle-aware cleanup

Add performance profiling

🚀 Setup & Build
Prerequisites

Android Studio (recent version recommended)

JDK 17

Android API 24+

Git (installed and added to PATH)

Build
git clone <repo-url>
cd ComposeWorldWind
./gradlew assembleDebug

📸 Screenshots / Demo

<img width="118" height="251" alt="image" src="https://github.com/user-attachments/assets/fd3d4b45-0a99-41fc-903d-c71868b3d02c" />
<img width="118" height="251" alt="image" src="https://github.com/user-attachments/assets/aeb73255-dc55-48bc-bb99-96c82740e522" />


📜 License

This repository is intended for educational and experimental use only.

WorldWind is licensed under the NASA Open Source Agreement.
Please review licensing terms before redistribution.

🙌 Acknowledgements

NASA WorldWind Team

Android Jetpack / Compose Team

❗ Final Disclaimer

This project is not production-ready and should not be treated as a maintained library.

If you use any part of this codebase in a real application, you do so at your own risk.

