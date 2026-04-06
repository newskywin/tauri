# Phase 8.2: Deep OS Integration

Build a **Quick Launcher** desktop app that deeply integrates with the operating system using native drag-and-drop, deep links, global shortcuts, and accessibility features.

---

# Task 0: Project Setup

### Task

Scaffold a new Tauri + React + TypeScript project for the Quick Launcher app.

1. Create the project:
   ```bash
   cargo create-tauri-app phase-8-2-quick-launcher --template react-ts
   cd phase-8-2-quick-launcher
   npm install
   ```
2. Install the Tauri plugins you'll need throughout this phase:
   ```bash
   cargo add tauri-plugin-global-shortcut tauri-plugin-deep-link tauri-plugin-notification
   npm install @tauri-apps/plugin-global-shortcut @tauri-apps/plugin-deep-link @tauri-apps/plugin-notification
   ```
3. Verify the app runs with `cargo tauri dev`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Each Tauri plugin has both a Rust crate and an npm package.
- Register plugins in `src-tauri/src/lib.rs` using `.plugin(tauri_plugin_xxx::init())`.
- Add corresponding permissions in `src-tauri/capabilities/default.json`.

### Solution

1. Scaffold and install:
   ```bash
   cargo create-tauri-app phase-8-2-quick-launcher --template react-ts
   cd phase-8-2-quick-launcher && npm install
   ```
2. Add Rust dependencies in `src-tauri/Cargo.toml`:
   ```toml
   [dependencies]
   tauri-plugin-global-shortcut = "2"
   tauri-plugin-deep-link = "2"
   tauri-plugin-notification = "2"
   ```
3. Add npm packages:
   ```bash
   npm install @tauri-apps/plugin-global-shortcut @tauri-apps/plugin-deep-link @tauri-apps/plugin-notification
   ```
4. Register all plugins in `src-tauri/src/lib.rs`:
   ```rust
   tauri::Builder::default()
       .plugin(tauri_plugin_global_shortcut::Builder::new().build())
       .plugin(tauri_plugin_deep_link::init())
       .plugin(tauri_plugin_notification::init())
       .run(tauri::generate_context!())
       .expect("error while running tauri application");
   ```
5. Update `src-tauri/capabilities/default.json` to include permissions:
   ```json
   {
     "identifier": "default",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "global-shortcut:allow-register",
       "global-shortcut:allow-unregister",
       "deep-link:default",
       "notification:default"
     ]
   }
   ```

---

# Task 1: Native Drag and Drop

### Task

Implement **native drag-and-drop** so users can drag files into the app window. Tauri 2 provides drag-and-drop events through the window's `DragDropEvent`.

- Listen for drag-and-drop events on the Rust side using `tauri::Builder::on_window_event`.
- When files are dropped, extract their paths and emit an event to the frontend.
- On the frontend, listen for the event and display the dropped file paths in a list.
- Show a visual indicator when files are being dragged over the window.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `on_window_event` on the builder, matching on `tauri::WindowEvent::DragDrop(event)`.
- The `DragDropEvent` enum has variants: `Enter`, `Over`, `Drop`, and `Leave`.
- `DragDropEvent::Drop { paths, .. }` contains the file paths.
- Use `window.emit("files-dropped", &paths)` to send to the frontend.

### Solution

1. In `src-tauri/src/lib.rs`, add drag-and-drop handling:
   ```rust
   use tauri::DragDropEvent;

   tauri::Builder::default()
       .on_window_event(|window, event| {
           if let tauri::WindowEvent::DragDrop(drag_event) = event {
               match drag_event {
                   DragDropEvent::Enter { paths, .. } => {
                       let _ = window.emit("drag-enter", &paths);
                   }
                   DragDropEvent::Drop { paths, .. } => {
                       let _ = window.emit("files-dropped", &paths);
                   }
                   DragDropEvent::Leave => {
                       let _ = window.emit("drag-leave", ());
                   }
                   _ => {}
               }
           }
       })
       // ... rest of builder
   ```
2. In the React frontend, listen for the events:
   ```tsx
   import { listen } from "@tauri-apps/api/event";
   import { useState, useEffect } from "react";

   function App() {
     const [files, setFiles] = useState<string[]>([]);
     const [isDragging, setIsDragging] = useState(false);

     useEffect(() => {
       const unlistenDrop = listen<string[]>("files-dropped", (event) => {
         setFiles((prev) => [...prev, ...event.payload]);
         setIsDragging(false);
       });
       const unlistenEnter = listen("drag-enter", () => setIsDragging(true));
       const unlistenLeave = listen("drag-leave", () => setIsDragging(false));

       return () => {
         unlistenDrop.then((fn) => fn());
         unlistenEnter.then((fn) => fn());
         unlistenLeave.then((fn) => fn());
       };
     }, []);

     return (
       <div style={{
         border: isDragging ? "2px dashed #4CAF50" : "2px dashed #ccc",
         padding: 20, minHeight: 200, borderRadius: 8,
         background: isDragging ? "#f0fff0" : "transparent",
       }}>
         <h2>Drop Files Here</h2>
         <ul>
           {files.map((f, i) => <li key={i}>{f}</li>)}
         </ul>
       </div>
     );
   }
   ```

---

# Task 2: Deep Links / URL Schemes

### Task

Register a **custom URL scheme** so your app can be opened from a browser or another app using a URL like `quicklauncher://open?query=hello`.

- Configure the deep link plugin with a custom scheme `quicklauncher`.
- Handle incoming deep link URLs on the Rust side and forward them to the frontend.
- Parse the URL on the frontend and display the parsed query parameters.
- Test by opening the URL from a terminal.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Configure the scheme in `tauri.conf.json` under `"plugins": { "deep-link": { "desktop": { "schemes": ["quicklauncher"] } } }`.
- On macOS, also add the scheme to `Info.plist` via `tauri.conf.json`'s bundle config.
- Use `app.deep_link().on_open_url(|event| { ... })` to listen for deep link events.
- Test with: `open quicklauncher://open?query=hello` (macOS).

### Solution

1. Configure the deep link scheme in `src-tauri/tauri.conf.json`:
   ```json
   "plugins": {
     "deep-link": {
       "desktop": {
         "schemes": ["quicklauncher"]
       }
     }
   }
   ```
2. Also add the scheme to the macOS bundle config in `tauri.conf.json`:
   ```json
   "bundle": {
     "macOS": {
       "frameworks": [],
       "minimumSystemVersion": "",
       "exceptionDomain": ""
     }
   }
   ```
3. Handle deep link events in `src-tauri/src/lib.rs` using the `setup` hook:
   ```rust
   use tauri::Manager;

   tauri::Builder::default()
       .setup(|app| {
           #[cfg(desktop)]
           {
               use tauri_plugin_deep_link::DeepLinkExt;
               app.deep_link().on_open_url(|event| {
                   for url in event.urls() {
                       println!("Deep link received: {}", url);
                       // Emit to all windows
                       if let Some(window) = event.webview_windows().values().next() {
                           let _ = window.emit("deep-link", url.to_string());
                       }
                   }
               });
           }
           Ok(())
       })
   ```
4. In the frontend, listen for the deep link event:
   ```tsx
   const [deepLink, setDeepLink] = useState<string | null>(null);

   useEffect(() => {
     const unlisten = listen<string>("deep-link", (event) => {
       setDeepLink(event.payload);
       // Parse the URL
       const url = new URL(event.payload);
       console.log("Host:", url.host);
       console.log("Query:", url.searchParams.get("query"));
     });
     return () => { unlisten.then((fn) => fn()); };
   }, []);
   ```
5. Test from terminal (macOS):
   ```bash
   open "quicklauncher://open?query=hello"
   ```

---

# Task 3: Global Shortcuts

### Task

Register **global keyboard shortcuts** that work even when your app is not focused. This is a key feature for a launcher app.

- Register `Cmd+Shift+Space` (macOS) / `Ctrl+Shift+Space` (Windows/Linux) as a global shortcut to toggle the app window visibility.
- Register `Cmd+Shift+Q` / `Ctrl+Shift+Q` to quit the app.
- Show a notification when a shortcut is triggered.
- Unregister shortcuts when the app exits.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `tauri_plugin_global_shortcut::GlobalShortcutExt` on the app handle.
- The `app.global_shortcut().on_shortcut(shortcut, handler)` method registers a handler.
- Use `window.is_visible()` and `window.show()`/`window.hide()` to toggle visibility.
- Parse shortcuts from strings like `"CmdOrCtrl+Shift+Space"`.

### Solution

1. In `src-tauri/src/lib.rs`, register shortcuts in the `setup` hook:
   ```rust
   use tauri_plugin_global_shortcut::{GlobalShortcutExt, Shortcut, ShortcutState};

   .setup(|app| {
       // Toggle window visibility
       let toggle_shortcut: Shortcut = "CmdOrCtrl+Shift+Space".parse().unwrap();
       app.global_shortcut().on_shortcut(toggle_shortcut, |app, _shortcut, event| {
           if event.state == ShortcutState::Pressed {
               if let Some(window) = app.get_webview_window("main") {
                   if window.is_visible().unwrap_or(false) {
                       let _ = window.hide();
                   } else {
                       let _ = window.show();
                       let _ = window.set_focus();
                   }
               }
           }
       })?;

       // Quit shortcut
       let quit_shortcut: Shortcut = "CmdOrCtrl+Shift+Q".parse().unwrap();
       app.global_shortcut().on_shortcut(quit_shortcut, |app, _shortcut, event| {
           if event.state == ShortcutState::Pressed {
               app.exit(0);
           }
       })?;

       Ok(())
   })
   ```
2. The shortcuts will now work globally. You can verify by:
   - Pressing `Cmd+Shift+Space` to hide/show the window.
   - Pressing `Cmd+Shift+Q` to quit.

3. Optionally, register shortcuts from the frontend instead:
   ```typescript
   import { register, unregister } from "@tauri-apps/plugin-global-shortcut";

   await register("CmdOrCtrl+Shift+K", (event) => {
     if (event.state === "Pressed") {
       console.log("Custom shortcut triggered!");
     }
   });

   // Cleanup
   await unregister("CmdOrCtrl+Shift+K");
   ```

---

# Task 4: Accessibility — Window Configuration

### Task

Improve your app's **accessibility** by configuring proper window attributes and handling focus correctly.

- Set the window title dynamically based on current state (e.g., "Quick Launcher - 3 items").
- Configure the window to be non-resizable with a fixed size (600x400) for the launcher overlay.
- Make the window **always on top** when activated via the global shortcut.
- Set the window to appear **centered** on the screen.
- Add keyboard navigation: pressing `Escape` should hide the window.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Configure initial window properties in `tauri.conf.json` under `"app": { "windows": [...] }`.
- Use `window.set_title()`, `window.set_always_on_top()` from Rust.
- For Escape key handling, use a `keydown` event listener in the frontend.
- Use `window.center()` to center the window on screen.

### Solution

1. Configure the window in `src-tauri/tauri.conf.json`:
   ```json
   "app": {
     "windows": [
       {
         "label": "main",
         "title": "Quick Launcher",
         "width": 600,
         "height": 400,
         "resizable": false,
         "center": true,
         "decorations": true,
         "alwaysOnTop": false
       }
     ]
   }
   ```
2. Update the toggle shortcut handler in Rust to set always-on-top when showing:
   ```rust
   if window.is_visible().unwrap_or(false) {
       let _ = window.set_always_on_top(false);
       let _ = window.hide();
   } else {
       let _ = window.center();
       let _ = window.set_always_on_top(true);
       let _ = window.show();
       let _ = window.set_focus();
   }
   ```
3. Create a Rust command to update the window title dynamically:
   ```rust
   #[tauri::command]
   fn update_title(window: tauri::Window, count: usize) -> Result<(), String> {
       window.set_title(&format!("Quick Launcher - {} items", count))
           .map_err(|e| e.to_string())
   }
   ```
4. In the frontend, handle the Escape key:
   ```tsx
   import { getCurrentWindow } from "@tauri-apps/api/window";

   useEffect(() => {
     const handleKeyDown = async (e: KeyboardEvent) => {
       if (e.key === "Escape") {
         const win = getCurrentWindow();
         await win.setAlwaysOnTop(false);
         await win.hide();
       }
     };
     document.addEventListener("keydown", handleKeyDown);
     return () => document.removeEventListener("keydown", handleKeyDown);
   }, []);
   ```

---

# Task 5: Combining It All — Launch Items

### Task

Bring all the OS integration features together. Create a functional launcher that:

- Maintains a list of **launch items** (name + file path or URL).
- Users can add items by **dragging and dropping** files onto the window.
- Items can be opened by clicking them (use `tauri::api::shell::open` or the shell plugin).
- The window is summoned with the **global shortcut** and dismissed with `Escape`.
- Deep link URLs like `quicklauncher://add?name=Docs&url=https://docs.rs` add items.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Store launch items in Tauri state using `Mutex<Vec<LaunchItem>>`.
- Use `tauri-plugin-shell` with `shell.open(path)` to open files/URLs with the default application.
- Combine all the event listeners from previous tasks in one `useEffect`.
- Use the notification plugin to confirm when items are added.

### Solution

1. Add the shell plugin:
   ```bash
   cargo add tauri-plugin-shell
   npm install @tauri-apps/plugin-shell
   ```
2. Define the state and commands in `src-tauri/src/lib.rs`:
   ```rust
   use std::sync::Mutex;
   use serde::{Deserialize, Serialize};

   #[derive(Debug, Clone, Serialize, Deserialize)]
   struct LaunchItem {
       name: String,
       path: String,
   }

   struct AppState {
       items: Mutex<Vec<LaunchItem>>,
   }

   #[tauri::command]
   fn get_items(state: tauri::State<AppState>) -> Vec<LaunchItem> {
       state.items.lock().unwrap().clone()
   }

   #[tauri::command]
   fn add_item(state: tauri::State<AppState>, name: String, path: String) {
       state.items.lock().unwrap().push(LaunchItem { name, path });
   }
   ```
3. Register state and commands in the builder:
   ```rust
   .manage(AppState { items: Mutex::new(Vec::new()) })
   .plugin(tauri_plugin_shell::init())
   .invoke_handler(tauri::generate_handler![get_items, add_item, update_title])
   ```
4. Add shell permission to capabilities:
   ```json
   "permissions": [
     "shell:allow-open"
   ]
   ```
5. In the frontend, open items using the shell plugin:
   ```typescript
   import { open } from "@tauri-apps/plugin-shell";

   const handleOpen = async (path: string) => {
     await open(path);
   };
   ```

---

# Task 6: Phase Summary — Full Integration Review

### Task

Review the complete Quick Launcher app. Verify your implementation covers all OS integration features.

### Solution

**`src-tauri/src/lib.rs`** (complete):
```rust
use serde::{Deserialize, Serialize};
use std::sync::Mutex;
use tauri::{DragDropEvent, Manager};
use tauri_plugin_global_shortcut::{GlobalShortcutExt, Shortcut, ShortcutState};

#[derive(Debug, Clone, Serialize, Deserialize)]
struct LaunchItem {
    name: String,
    path: String,
}

struct AppState {
    items: Mutex<Vec<LaunchItem>>,
}

#[tauri::command]
fn get_items(state: tauri::State<AppState>) -> Vec<LaunchItem> {
    state.items.lock().unwrap().clone()
}

#[tauri::command]
fn add_item(state: tauri::State<AppState>, name: String, path: String) {
    state.items.lock().unwrap().push(LaunchItem { name, path });
}

#[tauri::command]
fn update_title(window: tauri::Window, count: usize) -> Result<(), String> {
    window
        .set_title(&format!("Quick Launcher - {} items", count))
        .map_err(|e| e.to_string())
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .manage(AppState {
            items: Mutex::new(Vec::new()),
        })
        .plugin(tauri_plugin_global_shortcut::Builder::new().build())
        .plugin(tauri_plugin_deep_link::init())
        .plugin(tauri_plugin_notification::init())
        .plugin(tauri_plugin_shell::init())
        .on_window_event(|window, event| {
            if let tauri::WindowEvent::DragDrop(drag_event) = event {
                match drag_event {
                    DragDropEvent::Enter { paths, .. } => {
                        let _ = window.emit("drag-enter", &paths);
                    }
                    DragDropEvent::Drop { paths, .. } => {
                        let _ = window.emit("files-dropped", &paths);
                    }
                    DragDropEvent::Leave => {
                        let _ = window.emit("drag-leave", ());
                    }
                    _ => {}
                }
            }
        })
        .setup(|app| {
            // Global shortcut: toggle window
            let toggle: Shortcut = "CmdOrCtrl+Shift+Space".parse().unwrap();
            app.global_shortcut().on_shortcut(toggle, |app, _, event| {
                if event.state == ShortcutState::Pressed {
                    if let Some(window) = app.get_webview_window("main") {
                        if window.is_visible().unwrap_or(false) {
                            let _ = window.set_always_on_top(false);
                            let _ = window.hide();
                        } else {
                            let _ = window.center();
                            let _ = window.set_always_on_top(true);
                            let _ = window.show();
                            let _ = window.set_focus();
                        }
                    }
                }
            })?;

            // Global shortcut: quit
            let quit: Shortcut = "CmdOrCtrl+Shift+Q".parse().unwrap();
            app.global_shortcut().on_shortcut(quit, |app, _, event| {
                if event.state == ShortcutState::Pressed {
                    app.exit(0);
                }
            })?;

            Ok(())
        })
        .invoke_handler(tauri::generate_handler![get_items, add_item, update_title])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`** (complete):
```tsx
import { useState, useEffect } from "react";
import { invoke } from "@tauri-apps/api/core";
import { listen } from "@tauri-apps/api/event";
import { getCurrentWindow } from "@tauri-apps/api/window";
import { open } from "@tauri-apps/plugin-shell";

interface LaunchItem {
  name: string;
  path: string;
}

function App() {
  const [items, setItems] = useState<LaunchItem[]>([]);
  const [isDragging, setIsDragging] = useState(false);

  const refreshItems = async () => {
    const data = await invoke<LaunchItem[]>("get_items");
    setItems(data);
    await invoke("update_title", { count: data.length });
  };

  const addFile = async (filePath: string) => {
    const name = filePath.split("/").pop() || filePath;
    await invoke("add_item", { name, path: filePath });
    await refreshItems();
  };

  useEffect(() => {
    refreshItems();

    const listeners = [
      listen<string[]>("files-dropped", async (event) => {
        setIsDragging(false);
        for (const path of event.payload) {
          await addFile(path);
        }
      }),
      listen("drag-enter", () => setIsDragging(true)),
      listen("drag-leave", () => setIsDragging(false)),
      listen<string>("deep-link", async (event) => {
        const url = new URL(event.payload);
        const name = url.searchParams.get("name") || "Untitled";
        const target = url.searchParams.get("url") || "";
        if (target) {
          await invoke("add_item", { name, path: target });
          await refreshItems();
        }
      }),
    ];

    const handleKeyDown = async (e: KeyboardEvent) => {
      if (e.key === "Escape") {
        const win = getCurrentWindow();
        await win.setAlwaysOnTop(false);
        await win.hide();
      }
    };
    document.addEventListener("keydown", handleKeyDown);

    return () => {
      listeners.forEach((p) => p.then((fn) => fn()));
      document.removeEventListener("keydown", handleKeyDown);
    };
  }, []);

  return (
    <div style={{ padding: 20, fontFamily: "-apple-system, sans-serif" }}>
      <h2>Quick Launcher</h2>

      <div
        style={{
          border: isDragging ? "2px dashed #4CAF50" : "2px dashed #ccc",
          padding: 16,
          borderRadius: 8,
          marginBottom: 16,
          background: isDragging ? "#f0fff0" : "transparent",
          textAlign: "center",
          color: "#888",
        }}
      >
        Drop files here to add them
      </div>

      <div>
        {items.length === 0 ? (
          <p style={{ color: "#888" }}>No items yet. Drop files or use a deep link to add.</p>
        ) : (
          items.map((item, i) => (
            <div
              key={i}
              onClick={() => open(item.path)}
              style={{
                padding: "8px 12px",
                cursor: "pointer",
                borderBottom: "1px solid #eee",
                display: "flex",
                justifyContent: "space-between",
              }}
            >
              <span>{item.name}</span>
              <span style={{ color: "#aaa", fontSize: 12 }}>{item.path}</span>
            </div>
          ))
        )}
      </div>

      <p style={{ marginTop: 16, fontSize: 12, color: "#aaa" }}>
        Cmd+Shift+Space to toggle | Escape to hide | Cmd+Shift+Q to quit
      </p>
    </div>
  );
}

export default App;
```

---

# Congratulations!

You've completed Phase 8.2! You now understand:

- **Native drag and drop** with `DragDropEvent` handling
- **Deep links / custom URL schemes** for app activation from external sources
- **Global shortcuts** that work system-wide, even when the app is unfocused
- **Window accessibility** configuration (always-on-top, centering, keyboard navigation)
- How to **combine multiple OS integration features** into a cohesive app
