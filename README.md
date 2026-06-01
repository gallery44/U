# U

This repository contains an initial Android scaffold for a PineconeMC-inspired launcher port.

Purpose
- Provide a Kotlin/Android scaffold to start porting the PineconeMC (Prism/Pinecone) desktop launcher to Android.
- Serve as the starting point for implementing instance management, downloads, and a native UI.

What’s included
- Minimal Android app skeleton (Kotlin, AndroidX) with a single MainActivity and layout.
- Gradle build files so you can open the project in Android Studio.
- README with next steps and a TODO checklist for porting Pinecone features.

Next steps
1. Verify license compatibility of the upstream PineconeMC / ElyPrismLauncher code.
2. Decide which Java backend classes can be reused and which desktop-only modules (LWJGL, native libs) must be replaced.
3. Implement networking/downloads and instance management using Android storage and background services.
4. Build UI screens for Accounts, Instances, Settings, Logs.

If you want, I can now create a feature branch with the initial porting checklist and start importing files from the upstream PineconeMC repo (I will not copy upstream code until you confirm license compatibility).
