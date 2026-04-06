# Phase 5.2: System Tray & Menus - System Monitor Dashboard

Add a system tray icon with a menu and native application menus to the System Monitor app, enabling background monitoring and quick access from the tray.

---

# Task 0: Enable the Tray Icon Feature

### Task

Configure the project to support system tray icons.

- Enable the `"tray-icon"` feature for the `tauri` dependency in `src-tauri/Cargo.toml`
- Add a tray icon image at `src-tauri/icons/tray-icon.png` (use any 32x32 or 64x64 PNG)
- Verify the project still compiles with `cargo tauri dev`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Add `features = ["tray-icon"]` to the `tauri` dependency in `Cargo.toml`
- You can copy one of the existing icons from `src-tauri/icons/` and resize it, or use the default app icon
- The tray icon image should have a transparent background for best results

### Solution

1. Open `src-tauri/Cargo.toml` and update the `tauri` dependency:
   ```toml
   tauri = { version = "2", features = ["tray-icon"] }
   ```

2. Copy an existing icon as the tray icon:
   ```bash
   cp src-tauri/icons/32x32.png src-tauri/icons/tray-icon.png
   ```

3. Verify it compiles:
   ```bash
   cargo tauri dev
   ```

---

# Task 1: Create a Basic Tray Icon with Menu

### Task

Add a system tray icon with a menu containing "Show", "Hide", and "Quit" items.

- In the `setup` hook, build a tray menu with three items
- Create a `TrayIcon` using `TrayIconBuilder`
- Handle menu events: "Show" focuses the main window, "Hide" hides it, "Quit" exits the app
- Use the tray icon image from Task 0

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import from `tauri::tray::{TrayIconBuilder}` and `tauri::menu::{MenuBuilder, MenuItemBuilder}`
- Use `TrayIconBuilder::new(app)` to start building
- Chain `.icon(...)`, `.menu(...)`, and `.on_menu_event(...)` before `.build()?`
- Load the icon with `tauri::image::Image::from_path("icons/tray-icon.png")`

### Solution

1. Add imports at the top of `src-tauri/src/lib.rs`:
   ```rust
   use tauri::menu::{MenuBuilder, MenuItemBuilder};
   use tauri::tray::TrayIconBuilder;
   ```

2. Inside the `setup` closure, after the splashscreen logic, add the tray icon setup:
   ```rust
   let show = MenuItemBuilder::new("Show").id("show").build(app)?;
   let hide = MenuItemBuilder::new("Hide").id("hide").build(app)?;
   let quit = MenuItemBuilder::new("Quit").id("quit").build(app)?;

   let menu = MenuBuilder::new(app)
       .item(&show)
       .item(&hide)
       .separator()
       .item(&quit)
       .build()?;

   TrayIconBuilder::new(app)
       .icon(app.default_window_icon().cloned().unwrap())
       .menu(&menu)
       .on_menu_event(|app, event| {
           match event.id().as_ref() {
               "show" => {
                   if let Some(w) = app.get_webview_window("main") {
                       let _ = w.show();
                       let _ = w.set_focus();
                   }
               }
               "hide" => {
                   if let Some(w) = app.get_webview_window("main") {
                       let _ = w.hide();
                   }
               }
               "quit" => app.exit(0),
               _ => {}
           }
       })
       .build()?;
   ```

---

# Task 2: Tray Click Events

### Task

Make the app respond to tray icon clicks: left-click shows/focuses the main window, and implement "minimize to tray" behavior (closing the window hides it instead of quitting).

- Add an `on_tray_icon_event` handler for left-click
- Override the window close behavior to hide instead of quit
- The app should only fully quit via the tray menu's "Quit" item

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `TrayIconEvent::Click` with `MouseButton::Left` and `MouseButtonState::Up` to detect clicks
- Import `tauri::tray::{TrayIconEvent, MouseButton, MouseButtonState}`
- Use `.on_window_event()` on the Builder to intercept the close event
- In the close handler, call `window.hide()` and `event.prevent_close()` (Tauri 2 API)

### Solution

1. Add imports:
   ```rust
   use tauri::tray::{MouseButton, MouseButtonState, TrayIconEvent};
   ```

2. Add `.on_tray_icon_event()` to the `TrayIconBuilder` chain (before `.build()?`):
   ```rust
   .on_tray_icon_event(|tray, event| {
       if let TrayIconEvent::Click {
           button: MouseButton::Left,
           button_state: MouseButtonState::Up,
           ..
       } = event
       {
           let app = tray.app_handle();
           if let Some(w) = app.get_webview_window("main") {
               let _ = w.show();
               let _ = w.set_focus();
           }
       }
   })
   ```

3. Add `.on_window_event()` to the `tauri::Builder` chain to intercept close:
   ```rust
   .on_window_event(|window, event| {
       if let tauri::WindowEvent::CloseRequested { api, .. } = event {
           if window.label() == "main" {
               api.prevent_close();
               let _ = window.hide();
           }
       }
   })
   ```

Now closing the main window hides it to the tray. Only "Quit" from the tray menu actually exits.

---

# Task 3: Application Menu Bar

### Task

Add a native application menu bar with "File" and "View" submenus. The File menu should have "Refresh" and "Quit" items. The View menu should have "Dashboard" and "Details" items that switch between windows.

- Build the menu using `MenuBuilder` and `SubmenuBuilder`
- Set the menu on the app using `app.set_menu()`
- Handle menu events with `.on_menu_event()` on the Builder

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import `tauri::menu::{SubmenuBuilder, PredefinedMenuItem}`
- Use `PredefinedMenuItem::separator(app)?` for menu separators
- Use `PredefinedMenuItem::quit(app, Some("Quit"))?` for a platform-native quit item
- Set the menu on the app handle in the `setup` hook

### Solution

1. Add the import:
   ```rust
   use tauri::menu::{PredefinedMenuItem, SubmenuBuilder};
   ```

2. Inside the `setup` hook, build the application menu:
   ```rust
   let refresh_item = MenuItemBuilder::new("Refresh")
       .id("menu_refresh")
       .accelerator("CmdOrCtrl+R")
       .build(app)?;

   let file_menu = SubmenuBuilder::new(app, "File")
       .item(&refresh_item)
       .separator()
       .item(&PredefinedMenuItem::quit(app, Some("Quit"))?)
       .build()?;

   let dashboard_item = MenuItemBuilder::new("Dashboard")
       .id("menu_dashboard")
       .build(app)?;
   let details_item = MenuItemBuilder::new("Details")
       .id("menu_details")
       .build(app)?;

   let view_menu = SubmenuBuilder::new(app, "View")
       .item(&dashboard_item)
       .item(&details_item)
       .build()?;

   let app_menu = MenuBuilder::new(app)
       .item(&file_menu)
       .item(&view_menu)
       .build()?;

   app.set_menu(app_menu)?;
   ```

3. Add `.on_menu_event()` to the `tauri::Builder` chain:
   ```rust
   .on_menu_event(|app, event| {
       match event.id().as_ref() {
           "menu_refresh" => {
               if let Some(w) = app.get_webview_window("main") {
                   let _ = w.emit("menu-refresh", ());
               }
           }
           "menu_dashboard" => {
               if let Some(w) = app.get_webview_window("main") {
                   let _ = w.show();
                   let _ = w.set_focus();
               }
           }
           "menu_details" => {
               if app.get_webview_window("details").is_none() {
                   let _ = WebviewWindowBuilder::new(
                       app,
                       "details",
                       WebviewUrl::App("/details".into()),
                   )
                   .title("Details")
                   .inner_size(500.0, 400.0)
                   .build();
               }
               if let Some(w) = app.get_webview_window("details") {
                   let _ = w.set_focus();
               }
           }
           _ => {}
       }
   })
   ```

4. In `src/Dashboard.tsx`, listen for the menu refresh event:
   ```tsx
   import { listen } from "@tauri-apps/api/event";

   useEffect(() => {
     const unlisten = listen("menu-refresh", () => { fetchInfo(); });
     return () => { unlisten.then((fn) => fn()); };
   }, []);
   ```

---

# Task 4: Context Menus

### Task

Add a right-click context menu to disk items in the dashboard. The context menu should offer "View Details" and "Copy Name" options.

- Create a Rust command `show_context_menu` that builds and shows a popup menu on the given window
- Call it from the frontend on right-click (`onContextMenu`)
- Handle the menu item clicks

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `window.popup_menu(&menu)?` to show a context menu at the cursor position
- The `popup_menu` call blocks until the user selects an item or dismisses the menu
- Use `tauri::WebviewWindow` parameter in the command to get the calling window
- Handle `onContextMenu` in React with `e.preventDefault()` to suppress the browser default

### Solution

1. Add a new command in `src-tauri/src/lib.rs`:
   ```rust
   #[tauri::command]
   async fn show_disk_context_menu(window: tauri::WebviewWindow, disk_name: String) -> Result<String, String> {
       let view_details = MenuItemBuilder::new("View Details")
           .id("ctx_view")
           .build(window.app_handle())
           .map_err(|e| e.to_string())?;
       let copy_name = MenuItemBuilder::new("Copy Name")
           .id("ctx_copy")
           .build(window.app_handle())
           .map_err(|e| e.to_string())?;

       let menu = MenuBuilder::new(window.app_handle())
           .item(&view_details)
           .item(&copy_name)
           .build()
           .map_err(|e| e.to_string())?;

       window.popup_menu(&menu).map_err(|e| e.to_string())?;

       Ok(disk_name)
   }
   ```

2. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![
       get_system_info,
       open_details_window,
       show_disk_context_menu,
   ])
   ```

3. In `src/Dashboard.tsx`, add the context menu handler:
   ```tsx
   const handleDiskContextMenu = async (e: React.MouseEvent, disk: DiskInfo) => {
     e.preventDefault();
     await invoke("show_disk_context_menu", { diskName: disk.name || "Unnamed" });
   };
   ```

4. Attach it to the disk items:
   ```tsx
   <p
     key={i}
     onClick={() => showDiskDetails(d)}
     onContextMenu={(e) => handleDiskContextMenu(e, d)}
     style={{ cursor: "pointer" }}
   >
     {d.name || "Unnamed"}: {formatGB(d.available_space)} / {formatGB(d.total_space)} GB free
   </p>
   ```

---

# Task 5: Dynamic Menu Updates

### Task

Add a "Monitoring" toggle to the tray menu that changes its label between "Start Monitoring" and "Stop Monitoring" when clicked. This teaches you how to dynamically update menus at runtime.

- Store a monitoring state (boolean) in Tauri managed state
- When the monitoring menu item is clicked, toggle the state and update the menu item text
- Emit an event to the frontend when monitoring state changes

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `tauri::State<Mutex<bool>>` or store the `MenuItem` handle to update it later
- `MenuItemBuilder` returns a `MenuItem` — store it and call `.set_text()` to update
- Use `Arc<Mutex<>>` to share the monitoring state between the menu event handler and the tray builder
- Alternatively, use `app.manage()` to store the state and access it via `app.state::<>()`

### Solution

1. Add the state type and imports at the top of `lib.rs`:
   ```rust
   use std::sync::{Arc, Mutex};

   struct MonitoringState(Mutex<bool>);
   ```

2. Inside the `setup` hook, create the monitoring menu item and store a reference:
   ```rust
   let monitoring_item = MenuItemBuilder::new("Start Monitoring")
       .id("toggle_monitoring")
       .build(app)?;

   app.manage(MonitoringState(Mutex::new(false)));
   ```

3. Add the `monitoring_item` to your tray menu (before the separator and quit):
   ```rust
   let menu = MenuBuilder::new(app)
       .item(&show)
       .item(&hide)
       .separator()
       .item(&monitoring_item)
       .separator()
       .item(&quit)
       .build()?;
   ```

4. Update the `on_menu_event` closure to handle the toggle:
   ```rust
   "toggle_monitoring" => {
       let state = app.state::<MonitoringState>();
       let mut is_monitoring = state.0.lock().unwrap();
       *is_monitoring = !*is_monitoring;

       let new_text = if *is_monitoring {
           "Stop Monitoring"
       } else {
           "Start Monitoring"
       };
       let _ = monitoring_item.set_text(new_text);
       let _ = app.emit("monitoring-changed", *is_monitoring);
   }
   ```

   Note: You'll need to clone `monitoring_item` before moving it into the closure, or wrap it in an `Arc`. A simple approach is to clone:
   ```rust
   let monitoring_item_clone = monitoring_item.clone();
   // ... use monitoring_item_clone inside the on_menu_event closure
   ```

5. In `src/Dashboard.tsx`, listen for the monitoring state change:
   ```tsx
   const [monitoring, setMonitoring] = useState(false);

   useEffect(() => {
     const unlisten = listen<boolean>("monitoring-changed", (event) => {
       setMonitoring(event.payload);
     });
     return () => { unlisten.then((fn) => fn()); };
   }, []);
   ```

6. Show the status in the UI:
   ```tsx
   <p>Monitoring: {monitoring ? "Active" : "Inactive"}</p>
   ```

---

# Task 6: Phase Summary - Full Rust Code Review

### Task

Review the complete `lib.rs` with all tray, menu, and window management features integrated. Verify your implementation matches.

### Solution

**`src-tauri/src/lib.rs`** (complete):
```rust
use serde::Serialize;
use std::sync::Mutex;
use sysinfo::{Disks, System};
use tauri::menu::{MenuBuilder, MenuItemBuilder, PredefinedMenuItem, SubmenuBuilder};
use tauri::tray::{MouseButton, MouseButtonState, TrayIconBuilder, TrayIconEvent};
use tauri::{AppHandle, Emitter, WebviewUrl, WebviewWindowBuilder};

// --- State ---

struct MonitoringState(Mutex<bool>);

// --- Data Types ---

#[derive(Clone, Serialize)]
pub struct DiskInfo {
    name: String,
    total_space: u64,
    available_space: u64,
}

#[derive(Serialize)]
pub struct SystemInfo {
    cpu_brand: String,
    cpu_count: usize,
    total_memory: u64,
    used_memory: u64,
    disks: Vec<DiskInfo>,
}

// --- Commands ---

#[tauri::command]
fn get_system_info() -> SystemInfo {
    let mut sys = System::new_all();
    sys.refresh_all();

    let disks = Disks::new_with_refreshed_list();
    let disk_info: Vec<DiskInfo> = disks
        .iter()
        .map(|d| DiskInfo {
            name: d.name().to_string_lossy().to_string(),
            total_space: d.total_space(),
            available_space: d.available_space(),
        })
        .collect();

    SystemInfo {
        cpu_brand: sys
            .cpus()
            .first()
            .map(|c| c.brand().to_string())
            .unwrap_or_default(),
        cpu_count: sys.cpus().len(),
        total_memory: sys.total_memory(),
        used_memory: sys.used_memory(),
        disks: disk_info,
    }
}

#[tauri::command]
async fn open_details_window(app: AppHandle, title: String) -> Result<(), String> {
    if let Some(window) = app.get_webview_window("details") {
        window.set_focus().map_err(|e| e.to_string())?;
        return Ok(());
    }

    WebviewWindowBuilder::new(&app, "details", WebviewUrl::App("/details".into()))
        .title(title)
        .inner_size(500.0, 400.0)
        .build()
        .map_err(|e| e.to_string())?;

    Ok(())
}

#[tauri::command]
async fn show_disk_context_menu(
    window: tauri::WebviewWindow,
    disk_name: String,
) -> Result<String, String> {
    let view_details = MenuItemBuilder::new("View Details")
        .id("ctx_view")
        .build(window.app_handle())
        .map_err(|e| e.to_string())?;
    let copy_name = MenuItemBuilder::new("Copy Name")
        .id("ctx_copy")
        .build(window.app_handle())
        .map_err(|e| e.to_string())?;

    let menu = MenuBuilder::new(window.app_handle())
        .item(&view_details)
        .item(&copy_name)
        .build()
        .map_err(|e| e.to_string())?;

    window.popup_menu(&menu).map_err(|e| e.to_string())?;

    Ok(disk_name)
}

// --- App Entry ---

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            // --- Splashscreen ---
            let splashscreen = app.get_webview_window("splashscreen").unwrap();
            let main_window = app.get_webview_window("main").unwrap();

            std::thread::spawn(move || {
                std::thread::sleep(std::time::Duration::from_secs(2));
                splashscreen.close().unwrap();
                main_window.show().unwrap();
            });

            // --- Managed State ---
            app.manage(MonitoringState(Mutex::new(false)));

            // --- Tray Menu ---
            let show = MenuItemBuilder::new("Show").id("show").build(app)?;
            let hide = MenuItemBuilder::new("Hide").id("hide").build(app)?;
            let monitoring_item = MenuItemBuilder::new("Start Monitoring")
                .id("toggle_monitoring")
                .build(app)?;
            let quit = MenuItemBuilder::new("Quit").id("quit").build(app)?;

            let tray_menu = MenuBuilder::new(app)
                .item(&show)
                .item(&hide)
                .separator()
                .item(&monitoring_item)
                .separator()
                .item(&quit)
                .build()?;

            let monitoring_item_clone = monitoring_item.clone();

            TrayIconBuilder::new(app)
                .icon(app.default_window_icon().cloned().unwrap())
                .menu(&tray_menu)
                .on_menu_event(move |app, event| match event.id().as_ref() {
                    "show" => {
                        if let Some(w) = app.get_webview_window("main") {
                            let _ = w.show();
                            let _ = w.set_focus();
                        }
                    }
                    "hide" => {
                        if let Some(w) = app.get_webview_window("main") {
                            let _ = w.hide();
                        }
                    }
                    "toggle_monitoring" => {
                        let state = app.state::<MonitoringState>();
                        let mut is_monitoring = state.0.lock().unwrap();
                        *is_monitoring = !*is_monitoring;

                        let new_text = if *is_monitoring {
                            "Stop Monitoring"
                        } else {
                            "Start Monitoring"
                        };
                        let _ = monitoring_item_clone.set_text(new_text);
                        let _ = app.emit("monitoring-changed", *is_monitoring);
                    }
                    "quit" => app.exit(0),
                    _ => {}
                })
                .on_tray_icon_event(|tray, event| {
                    if let TrayIconEvent::Click {
                        button: MouseButton::Left,
                        button_state: MouseButtonState::Up,
                        ..
                    } = event
                    {
                        let app = tray.app_handle();
                        if let Some(w) = app.get_webview_window("main") {
                            let _ = w.show();
                            let _ = w.set_focus();
                        }
                    }
                })
                .build()?;

            // --- Application Menu Bar ---
            let refresh_item = MenuItemBuilder::new("Refresh")
                .id("menu_refresh")
                .accelerator("CmdOrCtrl+R")
                .build(app)?;

            let file_menu = SubmenuBuilder::new(app, "File")
                .item(&refresh_item)
                .separator()
                .item(&PredefinedMenuItem::quit(app, Some("Quit"))?)
                .build()?;

            let dashboard_item = MenuItemBuilder::new("Dashboard")
                .id("menu_dashboard")
                .build(app)?;
            let details_item = MenuItemBuilder::new("Details")
                .id("menu_details")
                .build(app)?;

            let view_menu = SubmenuBuilder::new(app, "View")
                .item(&dashboard_item)
                .item(&details_item)
                .build()?;

            let app_menu = MenuBuilder::new(app)
                .item(&file_menu)
                .item(&view_menu)
                .build()?;

            app.set_menu(app_menu)?;

            Ok(())
        })
        .on_menu_event(|app, event| match event.id().as_ref() {
            "menu_refresh" => {
                if let Some(w) = app.get_webview_window("main") {
                    let _ = w.emit("menu-refresh", ());
                }
            }
            "menu_dashboard" => {
                if let Some(w) = app.get_webview_window("main") {
                    let _ = w.show();
                    let _ = w.set_focus();
                }
            }
            "menu_details" => {
                if app.get_webview_window("details").is_none() {
                    let _ = WebviewWindowBuilder::new(
                        app,
                        "details",
                        WebviewUrl::App("/details".into()),
                    )
                    .title("Details")
                    .inner_size(500.0, 400.0)
                    .build();
                }
                if let Some(w) = app.get_webview_window("details") {
                    let _ = w.set_focus();
                }
            }
            _ => {}
        })
        .on_window_event(|window, event| {
            if let tauri::WindowEvent::CloseRequested { api, .. } = event {
                if window.label() == "main" {
                    api.prevent_close();
                    let _ = window.hide();
                }
            }
        })
        .invoke_handler(tauri::generate_handler![
            get_system_info,
            open_details_window,
            show_disk_context_menu,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

# Congratulations!

You've completed Phase 5.2! You now know how to:

- **Create system tray icons** with menus and click handlers
- **Minimize to tray** by intercepting window close events
- **Build native menu bars** with submenus, accelerators, and predefined items
- **Show context menus** triggered from the frontend
- **Dynamically update menu items** at runtime based on app state

Next up: **Phase 5.3 - Advanced IPC & Real-Time Data** where you'll stream live CPU data to the frontend using Tauri channels and background tasks.
