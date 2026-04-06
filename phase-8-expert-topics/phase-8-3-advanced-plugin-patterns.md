# Phase 8.3: Advanced Plugin Patterns

Build a **cross-platform system info plugin** with platform-specific native code (Swift for macOS, Kotlin for Android), plugin composition, and publishable packaging.

---

# Task 0: Scaffold the Plugin

### Task

Use the Tauri CLI to scaffold a new plugin project. You'll build a `tauri-plugin-sysinfo` that exposes system information (battery level, display brightness, Wi-Fi network name) using platform-native APIs.

1. Create the plugin scaffold:
   ```bash
   cargo tauri plugin init --name sysinfo
   ```
2. Explore the generated structure:
   ```
   tauri-plugin-sysinfo/
     src/           # Rust plugin code
     guest-js/      # JavaScript/TypeScript API
     permissions/   # Default permissions
     ios/           # Swift bindings (generated)
     android/       # Kotlin bindings (generated)
     build.rs
     Cargo.toml
   ```
3. Understand each directory's purpose.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- `cargo tauri plugin init` generates the full plugin boilerplate.
- The `--name` flag sets the plugin name (will become `tauri-plugin-sysinfo`).
- The `src/` directory contains `lib.rs` (plugin entry), `commands.rs`, `error.rs`, and `models.rs`.
- The `guest-js/` directory contains the TypeScript API that apps will import.

### Solution

1. Run the scaffold command:
   ```bash
   cargo tauri plugin init --name sysinfo
   cd tauri-plugin-sysinfo
   ```
2. Review the generated files:
   - **`src/lib.rs`**: Plugin entry point with `Builder` setup, command registration.
   - **`src/commands.rs`**: Where you'll define Tauri commands.
   - **`src/error.rs`**: Custom error types for the plugin.
   - **`src/models.rs`**: Data structures shared between Rust and JS.
   - **`guest-js/index.ts`**: TypeScript bindings that consuming apps import.
   - **`permissions/default.toml`**: Default permission set.
   - **`build.rs`**: Build script that generates permission schemas.

3. Verify it compiles:
   ```bash
   cargo build
   ```

---

# Task 1: Define the Plugin API

### Task

Design the data models and commands for your system info plugin.

- Create a `SystemInfo` struct in `src/models.rs` with fields: `os_name`, `os_version`, `hostname`, `cpu_arch`.
- Create a command `get_system_info` in `src/commands.rs` that returns `SystemInfo`.
- Register the command in `src/lib.rs`.
- Update the TypeScript API in `guest-js/index.ts` to expose a `getSystemInfo()` function.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `serde::Serialize` on the struct so it can be returned from commands.
- Use `std::env::consts` for basic OS info (`OS`, `ARCH`).
- Use `gethostname` crate or `hostname::get()` for the hostname.
- In `guest-js/index.ts`, use `invoke("plugin:sysinfo|get_system_info")` to call the command.

### Solution

1. Define the model in `src/models.rs`:
   ```rust
   use serde::{Deserialize, Serialize};

   #[derive(Debug, Serialize, Deserialize)]
   pub struct SystemInfo {
       pub os_name: String,
       pub os_version: String,
       pub hostname: String,
       pub cpu_arch: String,
   }
   ```
2. Implement the command in `src/commands.rs`:
   ```rust
   use tauri::{AppHandle, Runtime};
   use crate::models::SystemInfo;

   #[tauri::command]
   pub async fn get_system_info<R: Runtime>(_app: AppHandle<R>) -> Result<SystemInfo, String> {
       Ok(SystemInfo {
           os_name: std::env::consts::OS.to_string(),
           os_version: os_version().unwrap_or_else(|| "unknown".to_string()),
           hostname: hostname::get()
               .map(|h| h.to_string_lossy().to_string())
               .unwrap_or_else(|_| "unknown".to_string()),
           cpu_arch: std::env::consts::ARCH.to_string(),
       })
   }

   fn os_version() -> Option<String> {
       #[cfg(target_os = "macos")]
       {
           let output = std::process::Command::new("sw_vers")
               .arg("-productVersion")
               .output()
               .ok()?;
           Some(String::from_utf8_lossy(&output.stdout).trim().to_string())
       }
       #[cfg(target_os = "linux")]
       {
           std::fs::read_to_string("/etc/os-release")
               .ok()
               .and_then(|c| {
                   c.lines()
                       .find(|l| l.starts_with("VERSION_ID="))
                       .map(|l| l.trim_start_matches("VERSION_ID=").trim_matches('"').to_string())
               })
       }
       #[cfg(target_os = "windows")]
       {
           Some("Windows".to_string())
       }
   }
   ```
3. Register in `src/lib.rs`:
   ```rust
   use tauri::plugin::{Builder, TauriPlugin};
   use tauri::Runtime;

   mod commands;
   mod error;
   mod models;

   pub fn init<R: Runtime>() -> TauriPlugin<R> {
       Builder::new("sysinfo")
           .invoke_handler(tauri::generate_handler![commands::get_system_info])
           .build()
   }
   ```
4. Add the dependency in `Cargo.toml`:
   ```toml
   [dependencies]
   hostname = "0.4"
   ```
5. Create the TypeScript API in `guest-js/index.ts`:
   ```typescript
   import { invoke } from "@tauri-apps/api/core";

   export interface SystemInfo {
     os_name: string;
     os_version: string;
     hostname: string;
     cpu_arch: string;
   }

   export async function getSystemInfo(): Promise<SystemInfo> {
     return await invoke<SystemInfo>("plugin:sysinfo|get_system_info");
   }
   ```

---

# Task 2: Define Plugin Permissions

### Task

Set up the **permission system** for your plugin. Every Tauri 2 plugin must declare permissions so consuming apps can control access.

- Define a permission for `get_system_info` in the `permissions/` directory.
- Create a default permission set that includes the basic info command.
- Create a more permissive `allow-all` permission set for future commands.
- Document each permission with a description.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Permissions are defined as TOML files in the `permissions/` directory.
- The `default.toml` file defines what's enabled by default.
- Use `[[permission]]` blocks with `identifier`, `description`, and `commands.allow` fields.
- The `build.rs` script auto-generates the permission schemas from these TOML files.

### Solution

1. Create `permissions/default.toml`:
   ```toml
   [default]
   description = "Default permissions for the sysinfo plugin — allows reading basic system info."
   permissions = ["allow-get-system-info"]
   ```
2. Create `permissions/schemas/schema.toml` (or in the autogenerate format). With the scaffolded plugin, you typically define permissions as:

   Create `permissions/autogenerated/commands/get_system_info.toml`:
   ```toml
   # This is auto-generated by build.rs, but you can manually define:
   ```

   Or define explicit permissions in `permissions/allow-get-system-info.toml`:
   ```toml
   [[permission]]
   identifier = "allow-get-system-info"
   description = "Allows reading basic system information (OS, hostname, architecture)."

   [permission.commands]
   allow = ["get_system_info"]
   ```
3. Create `permissions/allow-all.toml` for a permissive set:
   ```toml
   [[permission]]
   identifier = "allow-all"
   description = "Allows all sysinfo plugin commands."

   [permission.commands]
   allow = ["get_system_info"]
   # Add future commands here as they're created
   ```
4. The `build.rs` auto-generates additional permission metadata. Ensure it contains:
   ```rust
   const COMMANDS: &[&str] = &["get_system_info"];
   ```

---

# Task 3: Platform-Specific Code with Swift (macOS)

### Task

Add a **macOS-specific** command using Swift that reads information only available through Apple's native APIs — specifically, the Mac's **display brightness** and **battery level**.

- Create a Swift source file in the `ios/` directory (shared between macOS and iOS).
- Write Swift functions that return brightness and battery percentage.
- Bridge the Swift code into Rust using Tauri's mobile plugin system.
- For **desktop macOS** (non-mobile), use `#[cfg(target_os = "macos")]` with `objc` crate calls or shell commands as a fallback.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- For desktop macOS, use the `objc` crate or call system commands to get brightness/battery.
- `ioreg -l | grep CurrentCapacity` gives battery info on macOS.
- `brightness` CLI or IOKit framework gives display brightness.
- Use `#[cfg(target_os = "macos")]` to conditionally compile.
- For mobile (iOS), Swift code goes in the `ios/Sources/` directory.

### Solution

1. Add a macOS-specific command in `src/commands.rs`:
   ```rust
   #[derive(Debug, serde::Serialize)]
   pub struct MacOSInfo {
       pub battery_percentage: Option<f64>,
       pub is_charging: bool,
       pub display_brightness: Option<f64>,
   }

   #[tauri::command]
   #[cfg(target_os = "macos")]
   pub async fn get_macos_info<R: Runtime>(_app: AppHandle<R>) -> Result<MacOSInfo, String> {
       let battery = get_battery_info();
       let brightness = get_display_brightness();

       Ok(MacOSInfo {
           battery_percentage: battery.0,
           is_charging: battery.1,
           display_brightness: brightness,
       })
   }

   #[cfg(target_os = "macos")]
   fn get_battery_info() -> (Option<f64>, bool) {
       use std::process::Command;

       let output = Command::new("pmset")
           .args(["-g", "batt"])
           .output()
           .ok();

       if let Some(output) = output {
           let text = String::from_utf8_lossy(&output.stdout);
           // Parse "XX%" from pmset output
           let percentage = text
               .lines()
               .find(|l| l.contains('%'))
               .and_then(|l| {
                   l.split_whitespace()
                       .find(|w| w.ends_with("%;") || w.ends_with('%'))
                       .and_then(|w| w.trim_end_matches(&['%', ';'][..]).parse::<f64>().ok())
               });
           let charging = text.contains("charging") && !text.contains("discharging");
           (percentage, charging)
       } else {
           (None, false)
       }
   }

   #[cfg(target_os = "macos")]
   fn get_display_brightness() -> Option<f64> {
       use std::process::Command;

       // Using CoreBrightness via system_profiler or ioreg
       let output = Command::new("ioreg")
           .args(["-c", "AppleBacklightDisplay", "-r", "-d", "1"])
           .output()
           .ok()?;

       let text = String::from_utf8_lossy(&output.stdout);
       // Parse brightness value (simplified)
       text.lines()
           .find(|l| l.contains("brightness"))
           .and_then(|l| {
               l.split('=')
                   .last()
                   .and_then(|v| v.trim().parse::<f64>().ok())
           })
   }
   ```
2. Conditionally register the command in `src/lib.rs`:
   ```rust
   pub fn init<R: Runtime>() -> TauriPlugin<R> {
       let builder = Builder::new("sysinfo")
           .invoke_handler(tauri::generate_handler![
               commands::get_system_info,
               #[cfg(target_os = "macos")]
               commands::get_macos_info,
           ]);

       builder.build()
   }
   ```
3. Add the TypeScript binding in `guest-js/index.ts`:
   ```typescript
   export interface MacOSInfo {
     battery_percentage: number | null;
     is_charging: boolean;
     display_brightness: number | null;
   }

   export async function getMacOSInfo(): Promise<MacOSInfo> {
     return await invoke<MacOSInfo>("plugin:sysinfo|get_macos_info");
   }
   ```
4. Add the permission in `permissions/allow-get-macos-info.toml`:
   ```toml
   [[permission]]
   identifier = "allow-get-macos-info"
   description = "Allows reading macOS-specific info (battery, brightness)."

   [permission.commands]
   allow = ["get_macos_info"]
   ```

---

# Task 4: Platform-Specific Code with Kotlin (Android)

### Task

Add **Android-specific** functionality using Kotlin. Implement a command that reads the device's **battery level** and **Wi-Fi SSID** using Android's native APIs.

- Create a Kotlin plugin class in `android/src/main/`.
- Implement methods for battery and Wi-Fi info.
- Bridge the Kotlin code back to the Rust plugin commands.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The Android plugin class extends `app.tauri.plugin.Plugin`.
- Use `@Command` annotation to expose methods to Tauri.
- Access Android's `BatteryManager` for battery info.
- Access `WifiManager` for Wi-Fi SSID.
- Declare required Android permissions in `AndroidManifest.xml`.

### Solution

1. Create the Kotlin plugin at `android/src/main/java/SysinfoPlugin.kt`:
   ```kotlin
   package com.plugin.sysinfo

   import android.app.Activity
   import android.content.Context
   import android.net.wifi.WifiManager
   import android.os.BatteryManager
   import app.tauri.annotation.Command
   import app.tauri.annotation.TauriPlugin
   import app.tauri.plugin.JSObject
   import app.tauri.plugin.Plugin
   import app.tauri.plugin.Invoke

   @TauriPlugin
   class SysinfoPlugin(private val activity: Activity) : Plugin(activity) {

       @Command
       fun getAndroidInfo(invoke: Invoke) {
           val result = JSObject()

           // Battery
           val batteryManager = activity.getSystemService(Context.BATTERY_SERVICE) as BatteryManager
           val batteryLevel = batteryManager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
           result.put("battery_percentage", batteryLevel)
           result.put("is_charging",
               batteryManager.isCharging)

           // Wi-Fi
           val wifiManager = activity.applicationContext
               .getSystemService(Context.WIFI_SERVICE) as WifiManager
           val wifiInfo = wifiManager.connectionInfo
           result.put("wifi_ssid", wifiInfo?.ssid?.removeSurrounding("\"") ?: "unknown")

           invoke.resolve(result)
       }
   }
   ```
2. Update `android/src/main/AndroidManifest.xml` to add permissions:
   ```xml
   <manifest xmlns:android="http://schemas.android.com/apk/res/android">
       <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
       <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
   </manifest>
   ```
3. Add the Rust-side Android command in `src/commands.rs`:
   ```rust
   #[derive(Debug, serde::Serialize, serde::Deserialize)]
   pub struct AndroidInfo {
       pub battery_percentage: i32,
       pub is_charging: bool,
       pub wifi_ssid: String,
   }

   #[tauri::command]
   #[cfg(target_os = "android")]
   pub async fn get_android_info<R: Runtime>(app: AppHandle<R>) -> Result<AndroidInfo, String> {
       // This is handled by the Kotlin plugin via the mobile plugin bridge
       app.sysinfo().get_android_info()
   }
   ```
4. Add the TypeScript binding:
   ```typescript
   export interface AndroidInfo {
     battery_percentage: number;
     is_charging: boolean;
     wifi_ssid: string;
   }

   export async function getAndroidInfo(): Promise<AndroidInfo> {
     return await invoke<AndroidInfo>("plugin:sysinfo|get_android_info");
   }
   ```

---

# Task 5: Plugin Composition and Dependencies

### Task

Learn how to **compose plugins** — making your plugin depend on and interact with other Tauri plugins.

- Add a dependency on `tauri-plugin-notification` so your plugin can send a notification when battery drops below a threshold.
- Create a `monitor_battery` command that starts a background task checking battery periodically.
- When battery falls below 20%, send a notification via the notification plugin.
- Demonstrate how plugins can use other plugins' functionality.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Add `tauri-plugin-notification` as a dependency in your plugin's `Cargo.toml`.
- Use `app.notification().builder().title("Low Battery").body("...").show()` from Rust.
- Spawn a background task with `tauri::async_runtime::spawn`.
- Use `std::sync::Arc<AtomicBool>` to allow stopping the monitor.

### Solution

1. Add the dependency in `Cargo.toml`:
   ```toml
   [dependencies]
   tauri-plugin-notification = "2"
   ```
2. Add the monitoring command in `src/commands.rs`:
   ```rust
   use std::sync::atomic::{AtomicBool, Ordering};
   use std::sync::Arc;
   use tauri_plugin_notification::NotificationExt;

   #[tauri::command]
   pub async fn monitor_battery<R: Runtime>(
       app: AppHandle<R>,
       threshold: f64,
   ) -> Result<(), String> {
       let app_clone = app.clone();

       tauri::async_runtime::spawn(async move {
           loop {
               // Check battery (platform-specific)
               #[cfg(target_os = "macos")]
               {
                   let (percentage, _) = get_battery_info();
                   if let Some(level) = percentage {
                       if level < threshold {
                           let _ = app_clone
                               .notification()
                               .builder()
                               .title("Low Battery Warning")
                               .body(format!("Battery is at {:.0}%", level))
                               .show();
                       }
                   }
               }

               tokio::time::sleep(std::time::Duration::from_secs(60)).await;
           }
       });

       Ok(())
   }
   ```
3. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![
       commands::get_system_info,
       commands::monitor_battery,
       #[cfg(target_os = "macos")]
       commands::get_macos_info,
   ])
   ```
4. **Important**: The consuming app must also register `tauri-plugin-notification` in its builder. Your plugin README should document this:
   ```markdown
   ## Requirements
   This plugin requires `tauri-plugin-notification` to be registered in your app:
   ```rust
   .plugin(tauri_plugin_notification::init())
   .plugin(tauri_plugin_sysinfo::init())
   ```
   ```

---

# Task 6: Package and Publish the Plugin

### Task

Prepare your plugin for distribution so other developers can use it.

- Update `Cargo.toml` with proper metadata (name, version, description, license, repository).
- Write a minimal `README.md` with installation and usage instructions.
- Export all public types from `src/lib.rs`.
- Create an example app inside `examples/` that demonstrates using the plugin.
- Verify the plugin compiles as a standalone crate.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `cargo package --list` to see what would be published.
- Ensure `guest-js/` is properly built (`npm run build` in the guest-js directory).
- Export your models and init function from `src/lib.rs`.
- The example app should be a minimal Tauri project that demonstrates the plugin.

### Solution

1. Update `Cargo.toml`:
   ```toml
   [package]
   name = "tauri-plugin-sysinfo"
   version = "0.1.0"
   edition = "2021"
   description = "A Tauri plugin for accessing system information across platforms"
   license = "MIT"
   repository = "https://github.com/yourname/tauri-plugin-sysinfo"
   keywords = ["tauri", "plugin", "system-info"]
   categories = ["os"]

   [dependencies]
   tauri = "2"
   serde = { version = "1", features = ["derive"] }
   serde_json = "1"
   hostname = "0.4"
   tauri-plugin-notification = "2"
   tokio = { version = "1", features = ["time"] }
   ```
2. Re-export public API from `src/lib.rs`:
   ```rust
   pub mod commands;
   pub mod error;
   pub mod models;

   pub use models::{SystemInfo, MacOSInfo};
   pub use error::Error;

   // Re-export the init function
   pub fn init<R: Runtime>() -> TauriPlugin<R> {
       // ... builder code
   }
   ```
3. Build the guest-js package:
   ```bash
   cd guest-js && npm run build
   ```
4. Create `examples/basic/` with a minimal Tauri app that uses the plugin:
   ```rust
   // examples/basic/src-tauri/src/lib.rs
   pub fn run() {
       tauri::Builder::default()
           .plugin(tauri_plugin_notification::init())
           .plugin(tauri_plugin_sysinfo::init())
           .run(tauri::generate_context!())
           .expect("error while running tauri application");
   }
   ```
5. Verify it packages correctly:
   ```bash
   cargo package --list
   cargo publish --dry-run
   ```

---

# Task 7: Phase Summary — Plugin Architecture Review

### Task

Review the complete plugin structure. Verify your understanding of all the components.

### Solution

**Complete plugin directory structure:**
```
tauri-plugin-sysinfo/
  Cargo.toml                    # Rust crate metadata and dependencies
  build.rs                      # Auto-generates permission schemas
  README.md                     # Usage documentation
  src/
    lib.rs                      # Plugin entry: init(), re-exports
    commands.rs                 # All Tauri commands
    error.rs                    # Custom error types
    models.rs                   # Shared data structures
  guest-js/
    index.ts                    # TypeScript API for consuming apps
    package.json                # npm package config
    tsconfig.json               # TypeScript config
  permissions/
    default.toml                # Default permission set
    allow-get-system-info.toml  # Individual permission definitions
    allow-get-macos-info.toml
    allow-all.toml
  ios/
    Sources/
      SysinfoPlugin.swift       # iOS/macOS Swift native code
  android/
    src/main/
      java/SysinfoPlugin.kt    # Android Kotlin native code
      AndroidManifest.xml       # Android permissions
  examples/
    basic/                      # Example consuming app
```

**Key architectural concepts:**

| Concept | Description |
|---------|-------------|
| **Plugin Builder** | `Builder::new("name").invoke_handler(...).build()` pattern |
| **Conditional compilation** | `#[cfg(target_os = "...")]` for platform-specific code |
| **Guest JS** | TypeScript API using `invoke("plugin:name\|command")` |
| **Permissions** | TOML files defining command access control |
| **Mobile bridges** | Swift (`@objc`) and Kotlin (`@Command`) bindings |
| **Plugin composition** | Plugins depending on other plugins via Cargo deps |

---

# Congratulations!

You've completed Phase 8.3! You now understand:

- **Plugin scaffolding** with `cargo tauri plugin init`
- **Plugin architecture**: Rust core + JS API + permissions
- **Platform-specific code** with Swift (macOS/iOS) and Kotlin (Android)
- **Plugin permissions** and capability definitions
- **Plugin composition** — having plugins depend on other plugins
- **Publishing plugins** as reusable crates
