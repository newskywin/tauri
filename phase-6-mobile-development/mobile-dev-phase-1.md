Set up mobile development environments and run your first Tauri app on iOS and Android simulators.

# Task 0: Prerequisites & Environment Setup

### Task
Before building Tauri mobile apps, you need platform-specific tooling installed. Your task is to set up the development environments for **both iOS and Android**.

**iOS (macOS only):**
- Install **Xcode** from the Mac App Store (version 15+)
- Install Xcode Command Line Tools
- Install at least one **iOS Simulator** runtime

**Android:**
- Install **Android Studio**
- Install the Android SDK (API level 33+), NDK, and build tools via SDK Manager
- Set the `ANDROID_HOME` and `NDK_HOME` environment variables
- Install the Android system image and create an **AVD** (Android Virtual Device)

**Rust mobile targets:**
- Add the iOS and Android Rust compilation targets

Verify your setup by running `tauri info` and confirming mobile targets are listed.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `xcode-select --install` for command line tools.
- In Android Studio, go to **Settings > Languages & Frameworks > Android SDK** to install SDK components.
- Use `rustup target add` to add mobile targets like `aarch64-apple-ios` and `aarch64-linux-android`.
- The `ANDROID_HOME` is typically `~/Library/Android/sdk` on macOS.

### Solution
1. Install Xcode from the Mac App Store, then install command line tools:
   ```bash
   xcode-select --install
   ```
2. Open Xcode > Settings > Platforms, and download an iOS simulator runtime (e.g., iOS 17+).

3. Install Android Studio from https://developer.android.com/studio. Then open **Settings > Languages & Frameworks > Android SDK** and install:
   - **SDK Platforms**: Android 14 (API 34)
   - **SDK Tools**: Android SDK Build-Tools, NDK (Side by side), Android SDK Command-line Tools, Android SDK Platform-Tools

4. Add environment variables to your `~/.zshrc` (or `~/.bashrc`):
   ```bash
   export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
   export ANDROID_HOME="$HOME/Library/Android/sdk"
   export NDK_HOME="$ANDROID_HOME/ndk/$(ls -1 $ANDROID_HOME/ndk)"
   ```
   Then reload: `source ~/.zshrc`

5. Create an AVD in Android Studio: **Tools > Device Manager > Create Device** (e.g., Pixel 7, API 34).

6. Add Rust mobile targets:
   ```bash
   # iOS
   rustup target add aarch64-apple-ios x86_64-apple-ios aarch64-apple-ios-sim

   # Android
   rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android i686-linux-android
   ```

7. Verify:
   ```bash
   cargo tauri info
   ```

---

# Task 1: Initialize a Tauri Mobile Project

### Task
Create a new Tauri + React + TypeScript project and initialize it for **both iOS and Android** development.

- Scaffold a new Tauri app named `cross-todo`
- Initialize the iOS project inside `src-tauri/`
- Initialize the Android project inside `src-tauri/`
- Explore the generated mobile project structures: `src-tauri/gen/apple/` and `src-tauri/gen/android/`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `cargo create-tauri-app` or `npm create tauri-app@latest` to scaffold.
- Use `cargo tauri ios init` and `cargo tauri android init` to generate mobile project files.
- The `gen/` folder inside `src-tauri/` contains the native iOS (Xcode) and Android (Gradle) projects.

### Solution
1. Scaffold the project:
   ```bash
   npm create tauri-app@latest cross-todo -- --template react-ts
   cd cross-todo
   npm install
   ```

2. Initialize iOS:
   ```bash
   cargo tauri ios init
   ```
   This creates `src-tauri/gen/apple/` containing an Xcode project with a Swift-based wrapper.

3. Initialize Android:
   ```bash
   cargo tauri android init
   ```
   This creates `src-tauri/gen/android/` containing a Gradle project with a Kotlin-based wrapper.

4. Explore the generated structures:
   - `src-tauri/gen/apple/cross-todo_iOS/` — iOS app source, `Info.plist`, assets
   - `src-tauri/gen/apple/cross-todo_iOS.xcodeproj` — Xcode project file
   - `src-tauri/gen/android/app/` — Android app module (Kotlin source, `AndroidManifest.xml`)
   - `src-tauri/gen/android/build.gradle.kts` — top-level Gradle config
   - `src-tauri/gen/android/buildSrc/` — Tauri-generated Gradle build helpers

---

# Task 2: Run on iOS Simulator

### Task
Build and run your Tauri app on an **iOS Simulator**. This is the fastest way to test iOS during development.

- Launch the app on an iOS simulator using the Tauri CLI
- Observe the app running — it should show the default Tauri + React welcome page
- Note: The first build will take several minutes as it compiles Rust for the iOS target

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `cargo tauri ios dev` to run in development mode on a simulator.
- If prompted, select a simulator from the list.
- You can also open the Xcode project in `src-tauri/gen/apple/` directly if you need to debug native iOS issues.

### Solution
1. Start the iOS development server:
   ```bash
   cargo tauri ios dev
   ```
2. If multiple simulators are available, you'll be prompted to choose one. Select an iPhone simulator (e.g., iPhone 15).

3. The CLI will:
   - Start the Vite dev server for the React frontend
   - Compile the Rust backend for `aarch64-apple-ios-sim` (or `x86_64-apple-ios` for Intel Macs)
   - Build the iOS app and launch it in the simulator

4. You should see the default Tauri welcome page in the iOS Simulator. Changes to the React frontend will hot-reload automatically.

5. To run on a **specific simulator**:
   ```bash
   cargo tauri ios dev --device "iPhone 15 Pro"
   ```

---

# Task 3: Run on Android Emulator

### Task
Build and run your Tauri app on an **Android Emulator**.

- Start your Android emulator (AVD) from Android Studio or command line
- Launch the app on the Android emulator using the Tauri CLI
- Verify the app renders the same React UI as on iOS

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Start the emulator first: use Android Studio's Device Manager or `emulator -avd <avd_name>`.
- Use `cargo tauri android dev` to build and run.
- If you encounter NDK errors, double-check your `NDK_HOME` environment variable.

### Solution
1. Start your Android emulator (if not already running):
   ```bash
   # List available AVDs
   emulator -list-avds

   # Start one (replace with your AVD name)
   emulator -avd Pixel_7_API_34 &
   ```

2. Run the Tauri Android dev build:
   ```bash
   cargo tauri android dev
   ```

3. The CLI will:
   - Start the Vite dev server
   - Compile Rust for the Android target (`aarch64-linux-android` for ARM emulators)
   - Build the APK via Gradle
   - Install and launch on the running emulator

4. The same React UI should appear in the Android emulator. Hot-reload works the same as on iOS.

---

# Task 4: Add a Simple Cross-Platform Command

### Task
Create a Rust command that returns **platform information** and call it from the React frontend. This will confirm that the IPC bridge works on all platforms (desktop, iOS, Android).

- Define a `get_platform` command in Rust that returns the current OS name
- Call it from the React frontend and display the result
- Test it on **desktop**, **iOS simulator**, and **Android emulator** to see different values

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `std::env::consts::OS` to get the OS name at runtime.
- The `#[tauri::command]` macro and `invoke` from `@tauri-apps/api/core` work identically on mobile.
- On iOS you'll see `"ios"`, on Android `"android"`, on macOS `"macos"`.

### Solution
1. Open `src-tauri/src/lib.rs` and add the command:
   ```rust
   #[tauri::command]
   fn get_platform() -> String {
       std::env::consts::OS.to_string()
   }
   ```

2. Register it in the builder (in `run()` or where `invoke_handler` is set):
   ```rust
   .invoke_handler(tauri::generate_handler![get_platform])
   ```

3. In the React frontend (e.g., `src/App.tsx`), call the command:
   ```tsx
   import { invoke } from "@tauri-apps/api/core";
   import { useState, useEffect } from "react";

   function App() {
     const [platform, setPlatform] = useState("");

     useEffect(() => {
       invoke<string>("get_platform").then(setPlatform);
     }, []);

     return (
       <div>
         <h1>Cross-Platform App</h1>
         <p>Running on: <strong>{platform}</strong></p>
       </div>
     );
   }

   export default App;
   ```

4. Test on all three platforms:
   ```bash
   # Desktop
   cargo tauri dev

   # iOS
   cargo tauri ios dev

   # Android
   cargo tauri android dev
   ```
   Each should display a different platform name.

---

# Task 5: Platform-Specific Rust Code with cfg

### Task
Sometimes you need code that only runs on a specific platform. Use Rust's **conditional compilation** (`#[cfg]`) to write platform-specific logic.

- Create a command `get_device_info` that returns different information depending on the target OS
- On **desktop** (macOS/Windows/Linux): return the hostname
- On **iOS**: return `"iOS Device"`
- On **Android**: return `"Android Device"`
- Display the result in the frontend

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `#[cfg(target_os = "macos")]`, `#[cfg(target_os = "ios")]`, `#[cfg(target_os = "android")]` to conditionally compile code.
- For hostname on desktop, you can use `gethostname` crate or `std::process::Command` with `hostname`.
- You can also use `cfg!()` macro for runtime checks instead of compile-time conditional blocks.

### Solution
1. Open `src-tauri/src/lib.rs` and add the command:
   ```rust
   #[tauri::command]
   fn get_device_info() -> String {
       #[cfg(target_os = "macos")]
       {
           "macOS Desktop".to_string()
       }
       #[cfg(target_os = "windows")]
       {
           "Windows Desktop".to_string()
       }
       #[cfg(target_os = "linux")]
       {
           "Linux Desktop".to_string()
       }
       #[cfg(target_os = "ios")]
       {
           "iOS Device".to_string()
       }
       #[cfg(target_os = "android")]
       {
           "Android Device".to_string()
       }
   }
   ```

2. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![get_platform, get_device_info])
   ```

3. Call it from the frontend and display alongside the platform info:
   ```tsx
   const [deviceInfo, setDeviceInfo] = useState("");

   useEffect(() => {
     invoke<string>("get_platform").then(setPlatform);
     invoke<string>("get_device_info").then(setDeviceInfo);
   }, []);
   ```

4. Render:
   ```tsx
   <p>Device: <strong>{deviceInfo}</strong></p>
   ```

---

# Task 6: Build Release Binaries for Mobile

### Task
Build **release versions** of your app for iOS and Android. This is how you'd prepare the app for distribution (App Store / Play Store).

- Build a release iOS app (generates an `.app` bundle)
- Build a release Android app (generates an `.apk` or `.aab`)
- Understand the difference between debug and release builds

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `cargo tauri ios build` and `cargo tauri android build` for release builds.
- Release builds are optimized and take longer than dev builds.
- For Android, the `--apk` flag generates an APK (for sideloading). Without it, you get an AAB (for Play Store).
- For iOS distribution, you'll eventually need an Apple Developer account and provisioning profiles.

### Solution
1. Build for iOS (release):
   ```bash
   cargo tauri ios build
   ```
   This compiles Rust with `--release`, builds the Xcode project in Release configuration, and outputs an `.app` bundle. For App Store submission, you'd open the Xcode project and use **Product > Archive**.

2. Build for Android (APK for testing):
   ```bash
   cargo tauri android build --apk
   ```
   The APK is generated at `src-tauri/gen/android/app/build/outputs/apk/universal/release/app-universal-release-unsigned.apk`.

3. Build for Android (AAB for Play Store):
   ```bash
   cargo tauri android build
   ```
   The AAB is generated at `src-tauri/gen/android/app/build/outputs/bundle/universalRelease/`.

4. Key differences between debug and release:
   | Aspect | Debug (`dev`) | Release (`build`) |
   |--------|--------------|-------------------|
   | Rust optimization | None (`dev` profile) | Full (`release` profile) |
   | Bundle size | Larger | Smaller |
   | Dev server | Connected (hot-reload) | Frontend bundled in |
   | Debugging | Enabled | Stripped |

---

# Task 7: Phase Summary — Full Project Review

### Task
Review your complete project setup. At this point you should have a Tauri app that runs on desktop, iOS simulator, and Android emulator, with platform-detection commands.

### Solution

**`src-tauri/src/lib.rs`:**
```rust
#[tauri::command]
fn get_platform() -> String {
    std::env::consts::OS.to_string()
}

#[tauri::command]
fn get_device_info() -> String {
    #[cfg(target_os = "macos")]
    {
        "macOS Desktop".to_string()
    }
    #[cfg(target_os = "windows")]
    {
        "Windows Desktop".to_string()
    }
    #[cfg(target_os = "linux")]
    {
        "Linux Desktop".to_string()
    }
    #[cfg(target_os = "ios")]
    {
        "iOS Device".to_string()
    }
    #[cfg(target_os = "android")]
    {
        "Android Device".to_string()
    }
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .invoke_handler(tauri::generate_handler![get_platform, get_device_info])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`:**
```tsx
import { invoke } from "@tauri-apps/api/core";
import { useState, useEffect } from "react";

function App() {
  const [platform, setPlatform] = useState("");
  const [deviceInfo, setDeviceInfo] = useState("");

  useEffect(() => {
    invoke<string>("get_platform").then(setPlatform);
    invoke<string>("get_device_info").then(setDeviceInfo);
  }, []);

  return (
    <div style={{ padding: "2rem", textAlign: "center" }}>
      <h1>Cross-Platform Tauri App</h1>
      <p>Platform: <strong>{platform}</strong></p>
      <p>Device: <strong>{deviceInfo}</strong></p>
    </div>
  );
}

export default App;
```

**Project structure:**
```
cross-todo/
├── src/                          # React frontend
│   ├── App.tsx
│   └── main.tsx
├── src-tauri/
│   ├── src/
│   │   └── lib.rs                # Rust commands
│   ├── gen/
│   │   ├── apple/                # iOS project (Xcode)
│   │   └── android/              # Android project (Gradle)
│   ├── tauri.conf.json
│   └── Cargo.toml
├── package.json
└── index.html
```

# Congratulations on completing Phase 1!
You've successfully set up mobile development environments, initialized iOS and Android projects, and built a Tauri app that runs on desktop, iOS simulator, and Android emulator. You also learned how to write platform-specific Rust code with `#[cfg]` and build release binaries. In Phase 2, you'll build a full cross-platform Todo app with SQLite storage and platform-adaptive UI.
