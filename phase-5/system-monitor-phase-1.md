# Phase 5.1: Multi-Window & WebView - System Monitor Dashboard

Build a system monitor dashboard with multiple windows, learning Tauri 2's multi-window architecture, inter-window communication, and the splashscreen pattern.

---

# Task 0: Scaffold the Project

### Task

Create a new Tauri + React + TypeScript project named `system-monitor`. Then add the `sysinfo` crate to the Rust backend for reading system metrics.

- Run `cargo create-tauri-app system-monitor` and select React + TypeScript
- Add `sysinfo` and `serde` to `src-tauri/Cargo.toml`
- Verify the app runs with `cargo tauri dev`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `cargo create-tauri-app` and follow the prompts: select `pnpm`, `React`, `TypeScript`
- Add `sysinfo = "0.33"` and `serde = { version = "1", features = ["derive"] }` to `[dependencies]` in `src-tauri/Cargo.toml`

### Solution

1. Scaffold the project:
   ```bash
   cargo create-tauri-app system-monitor
   # Select: pnpm, React, TypeScript
   cd system-monitor
   pnpm install
   ```

2. Open `src-tauri/Cargo.toml` and add under `[dependencies]`:
   ```toml
   sysinfo = "0.33"
   serde = { version = "1", features = ["derive"] }
   ```

3. Verify the app runs:
   ```bash
   cargo tauri dev
   ```

---

# Task 1: System Info Commands

### Task

Create Rust commands that return system information (CPU, memory, disk) to the frontend. Define serializable structs for each data type.

- Create a `SystemInfo` struct with fields: `cpu_brand`, `cpu_count`, `total_memory`, `used_memory`, `disks` (a `Vec<DiskInfo>`)
- Create a `DiskInfo` struct with fields: `name`, `total_space`, `available_space`
- Create a `get_system_info` command that returns `SystemInfo`
- Register the command in `main.rs` or `lib.rs`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `sysinfo::System` to read CPU and memory info, and `sysinfo::Disks` for disk info
- Derive `Serialize` on your structs so Tauri can serialize them to JSON for the frontend
- Call `sys.refresh_cpu_all()` twice with a short sleep between to get accurate CPU data

### Solution

1. Open `src-tauri/src/lib.rs` (or `main.rs`). Add the imports at the top:
   ```rust
   use serde::Serialize;
   use sysinfo::{Disks, System};
   ```

2. Define the response structs:
   ```rust
   #[derive(Serialize)]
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
   ```

3. Create the command:
   ```rust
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
           cpu_brand: sys.cpus().first().map(|c| c.brand().to_string()).unwrap_or_default(),
           cpu_count: sys.cpus().len(),
           total_memory: sys.total_memory(),
           used_memory: sys.used_memory(),
           disks: disk_info,
       }
   }
   ```

4. Register the command in the builder:
   ```rust
   tauri::Builder::default()
       .invoke_handler(tauri::generate_handler![get_system_info])
       .run(tauri::generate_context!())
       .expect("error while running tauri application");
   ```

---

# Task 2: Dashboard UI

### Task

Build a React dashboard that displays the system information returned by the `get_system_info` command.

- Create a `Dashboard` component in `src/Dashboard.tsx`
- Call the `get_system_info` command on mount using `invoke`
- Display CPU brand, core count, memory usage (formatted in GB), and a list of disks
- Add a "Refresh" button to re-fetch the data
- Use the component in `App.tsx`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import `invoke` from `@tauri-apps/api/core`
- Define TypeScript interfaces matching your Rust structs (camelCase field names)
- Use `useEffect` for initial fetch and a handler for the refresh button
- Format bytes to GB: `(bytes / 1_073_741_824).toFixed(2)`

### Solution

1. Create `src/Dashboard.tsx`:
   ```tsx
   import { useState, useEffect } from "react";
   import { invoke } from "@tauri-apps/api/core";

   interface DiskInfo {
     name: string;
     total_space: number;
     available_space: number;
   }

   interface SystemInfo {
     cpu_brand: string;
     cpu_count: number;
     total_memory: number;
     used_memory: number;
     disks: DiskInfo[];
   }

   function formatGB(bytes: number): string {
     return (bytes / 1_073_741_824).toFixed(2);
   }

   export default function Dashboard() {
     const [info, setInfo] = useState<SystemInfo | null>(null);

     const fetchInfo = async () => {
       const data = await invoke<SystemInfo>("get_system_info");
       setInfo(data);
     };

     useEffect(() => { fetchInfo(); }, []);

     if (!info) return <p>Loading...</p>;

     return (
       <div>
         <h1>System Monitor</h1>
         <button onClick={fetchInfo}>Refresh</button>

         <section>
           <h2>CPU</h2>
           <p>{info.cpu_brand} - {info.cpu_count} cores</p>
         </section>

         <section>
           <h2>Memory</h2>
           <p>{formatGB(info.used_memory)} / {formatGB(info.total_memory)} GB</p>
         </section>

         <section>
           <h2>Disks</h2>
           {info.disks.map((d, i) => (
             <p key={i}>
               {d.name || "Unnamed"}: {formatGB(d.available_space)} / {formatGB(d.total_space)} GB free
             </p>
           ))}
         </section>
       </div>
     );
   }
   ```

2. Update `src/App.tsx` to use the Dashboard:
   ```tsx
   import Dashboard from "./Dashboard";

   function App() {
     return <Dashboard />;
   }

   export default App;
   ```

---

# Task 3: Create a Details Window from Rust

### Task

Create a Rust command that opens a new "details" window showing detailed info for a specific disk or CPU. This teaches you how to programmatically create windows from the backend.

- Create a `open_details_window` command that takes the `AppHandle` and a `title` string
- Use `WebviewWindowBuilder` to create a new window with label `"details"` pointing to a `/details` route
- Set the window size to 500x400 and the title to the provided string
- Handle the case where the window already exists (bring it to focus instead)

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `tauri::WebviewWindowBuilder::new()` with `tauri::WebviewUrl::App`
- Use `app.get_webview_window("details")` to check if the window already exists
- Call `.set_focus()` on an existing window, or build a new one if it doesn't exist
- Don't forget to register the new command in `generate_handler!`

### Solution

1. Add the import at the top of `src-tauri/src/lib.rs`:
   ```rust
   use tauri::{AppHandle, WebviewUrl, WebviewWindowBuilder};
   ```

2. Create the command:
   ```rust
   #[tauri::command]
   async fn open_details_window(app: AppHandle, title: String) -> Result<(), String> {
       // If window already exists, focus it
       if let Some(window) = app.get_webview_window("details") {
           window.set_focus().map_err(|e| e.to_string())?;
           return Ok(());
       }

       // Create a new window
       WebviewWindowBuilder::new(&app, "details", WebviewUrl::App("/details".into()))
           .title(title)
           .inner_size(500.0, 400.0)
           .build()
           .map_err(|e| e.to_string())?;

       Ok(())
   }
   ```

3. Register it:
   ```rust
   .invoke_handler(tauri::generate_handler![get_system_info, open_details_window])
   ```

4. Create a placeholder `src/Details.tsx`:
   ```tsx
   export default function Details() {
     return (
       <div>
         <h1>Details</h1>
         <p>Detailed system information will appear here.</p>
       </div>
     );
   }
   ```

5. Add routing in `src/App.tsx` (simple hash-based routing):
   ```tsx
   import Dashboard from "./Dashboard";
   import Details from "./Details";

   function App() {
     const route = window.location.pathname;
     if (route === "/details") return <Details />;
     return <Dashboard />;
   }

   export default App;
   ```

6. Add the `"details"` window to the `"windows"` array in your capability file at `src-tauri/capabilities/default.json`:
   ```json
   "windows": ["main", "details"]
   ```

---

# Task 4: Create a Window from the Frontend

### Task

Add a button in the dashboard that opens the details window directly from JavaScript, without calling a Rust command.

- Import `WebviewWindow` from `@tauri-apps/api/webviewWindow`
- Add an "Open Details" button to the Dashboard component
- On click, create a new `WebviewWindow` with label `"details"` and URL `/details`
- If the window already exists, focus it instead of creating a duplicate

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- `new WebviewWindow(label, options)` creates a window from JS
- Listen to the `"tauri://error"` event on the new window to detect creation failures
- Use `WebviewWindow.getByLabel("details")` to check if the window already exists

### Solution

1. In `src/Dashboard.tsx`, add the import:
   ```tsx
   import { WebviewWindow } from "@tauri-apps/api/webviewWindow";
   ```

2. Add the handler function inside the `Dashboard` component:
   ```tsx
   const openDetails = async () => {
     const existing = await WebviewWindow.getByLabel("details");
     if (existing) {
       await existing.setFocus();
       return;
     }

     const detailsWindow = new WebviewWindow("details", {
       url: "/details",
       title: "System Details",
       width: 500,
       height: 400,
     });

     detailsWindow.once("tauri://error", (e) => {
       console.error("Window creation error:", e);
     });
   };
   ```

3. Add the button in the JSX:
   ```tsx
   <button onClick={openDetails}>Open Details</button>
   ```

4. You need the `core:webview:allow-create-webview-window` permission. Update `src-tauri/capabilities/default.json`:
   ```json
   "permissions": [
     "core:default",
     "core:window:allow-set-focus",
     "core:webview:allow-create-webview-window"
   ]
   ```

---

# Task 5: Inter-Window Communication

### Task

When the user clicks on a disk in the Dashboard, emit an event with that disk's data to the details window, which then displays it.

- In `Dashboard.tsx`, make each disk item clickable
- When clicked, open the details window (if not open) and emit a `"show-disk-details"` event with the `DiskInfo` payload
- In `Details.tsx`, listen for the `"show-disk-details"` event and display the disk info

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `emit` from `@tauri-apps/api/event` to emit global events
- Use `listen` from `@tauri-apps/api/event` to listen for events in the details window
- Remember to clean up listeners on component unmount (call the `unlisten` function)
- Add a small delay after creating the window before emitting, so the listener has time to register

### Solution

1. In `src/Dashboard.tsx`, add the import:
   ```tsx
   import { emit } from "@tauri-apps/api/event";
   ```

2. Create the click handler:
   ```tsx
   const showDiskDetails = async (disk: DiskInfo) => {
     // Ensure details window is open
     let existing = await WebviewWindow.getByLabel("details");
     if (!existing) {
       const win = new WebviewWindow("details", {
         url: "/details",
         title: "Disk Details",
         width: 500,
         height: 400,
       });
       // Wait for window to initialize
       await new Promise((r) => setTimeout(r, 500));
     }
     await emit("show-disk-details", disk);
   };
   ```

3. Update the disk list JSX to be clickable:
   ```tsx
   {info.disks.map((d, i) => (
     <p key={i} onClick={() => showDiskDetails(d)} style={{ cursor: "pointer" }}>
       {d.name || "Unnamed"}: {formatGB(d.available_space)} / {formatGB(d.total_space)} GB free
     </p>
   ))}
   ```

4. In `src/Details.tsx`, listen for the event:
   ```tsx
   import { useState, useEffect } from "react";
   import { listen } from "@tauri-apps/api/event";

   interface DiskInfo {
     name: string;
     total_space: number;
     available_space: number;
   }

   function formatGB(bytes: number): string {
     return (bytes / 1_073_741_824).toFixed(2);
   }

   export default function Details() {
     const [disk, setDisk] = useState<DiskInfo | null>(null);

     useEffect(() => {
       const unlisten = listen<DiskInfo>("show-disk-details", (event) => {
         setDisk(event.payload);
       });

       return () => {
         unlisten.then((fn) => fn());
       };
     }, []);

     if (!disk) return <p>Select a disk from the dashboard to view details.</p>;

     const usedSpace = disk.total_space - disk.available_space;
     const usagePercent = ((usedSpace / disk.total_space) * 100).toFixed(1);

     return (
       <div>
         <h1>Disk: {disk.name || "Unnamed"}</h1>
         <p>Total: {formatGB(disk.total_space)} GB</p>
         <p>Used: {formatGB(usedSpace)} GB ({usagePercent}%)</p>
         <p>Free: {formatGB(disk.available_space)} GB</p>
         <div style={{ background: "#333", borderRadius: 4, height: 20, width: "100%" }}>
           <div style={{
             background: "#4caf50",
             borderRadius: 4,
             height: "100%",
             width: `${usagePercent}%`,
           }} />
         </div>
       </div>
     );
   }
   ```

---

# Task 6: Splashscreen Pattern

### Task

Add a splashscreen that shows while the app loads system data, then transitions to the main dashboard.

- Define a second window `"splashscreen"` in `tauri.conf.json` (visible by default)
- Set the `"main"` window to `"visible": false` initially
- Create a Rust `setup` hook that loads data, then hides the splashscreen and shows the main window
- Create a simple `splashscreen.html` in the frontend

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- In `tauri.conf.json`, add a second entry in `"windows"` with `"label": "splashscreen"` and a URL to a static HTML file
- Use the `setup` hook on `Builder` to run initialization logic
- Use `app.get_webview_window("splashscreen")` and `app.get_webview_window("main")` to control visibility
- Place `splashscreen.html` in the frontend's `public/` directory so it's served as a static asset

### Solution

1. Create `public/splashscreen.html`:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
     <style>
       body {
         margin: 0;
         display: flex;
         justify-content: center;
         align-items: center;
         height: 100vh;
         background: #1a1a2e;
         color: #e0e0e0;
         font-family: system-ui, sans-serif;
       }
       .loader { font-size: 24px; }
     </style>
   </head>
   <body>
     <div class="loader">Loading System Monitor...</div>
   </body>
   </html>
   ```

2. Update `src-tauri/tauri.conf.json` — modify the `"windows"` array:
   ```json
   "windows": [
     {
       "label": "main",
       "title": "System Monitor",
       "width": 900,
       "height": 600,
       "visible": false
     },
     {
       "label": "splashscreen",
       "title": "Loading...",
       "url": "/splashscreen.html",
       "width": 400,
       "height": 200,
       "decorations": false,
       "resizable": false,
       "center": true
     }
   ]
   ```

3. Add a `setup` hook in `src-tauri/src/lib.rs`:
   ```rust
   tauri::Builder::default()
       .setup(|app| {
           let splashscreen = app.get_webview_window("splashscreen").unwrap();
           let main_window = app.get_webview_window("main").unwrap();

           // Simulate loading (replace with real initialization)
           std::thread::spawn(move || {
               std::thread::sleep(std::time::Duration::from_secs(2));
               splashscreen.close().unwrap();
               main_window.show().unwrap();
           });

           Ok(())
       })
       .invoke_handler(tauri::generate_handler![get_system_info, open_details_window])
       .run(tauri::generate_context!())
       .expect("error while running tauri application");
   ```

4. Update your capability file to include the `"splashscreen"` window:
   ```json
   "windows": ["main", "details", "splashscreen"]
   ```

---

# Task 7: Phase Summary - Full Code Review

### Task

Review your complete project files to verify everything works together. Run `cargo tauri dev`, confirm the splashscreen shows and transitions to the dashboard, click a disk to see details in the second window, and test the refresh button.

### Solution

**`src-tauri/src/lib.rs`** (complete):
```rust
use serde::Serialize;
use sysinfo::{Disks, System};
use tauri::{AppHandle, WebviewUrl, WebviewWindowBuilder};

#[derive(Serialize)]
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
        cpu_brand: sys.cpus().first().map(|c| c.brand().to_string()).unwrap_or_default(),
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

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .setup(|app| {
            let splashscreen = app.get_webview_window("splashscreen").unwrap();
            let main_window = app.get_webview_window("main").unwrap();

            std::thread::spawn(move || {
                std::thread::sleep(std::time::Duration::from_secs(2));
                splashscreen.close().unwrap();
                main_window.show().unwrap();
            });

            Ok(())
        })
        .invoke_handler(tauri::generate_handler![get_system_info, open_details_window])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`** (complete):
```tsx
import Dashboard from "./Dashboard";
import Details from "./Details";

function App() {
  const route = window.location.pathname;
  if (route === "/details") return <Details />;
  return <Dashboard />;
}

export default App;
```

**`src/Dashboard.tsx`** (complete):
```tsx
import { useState, useEffect } from "react";
import { invoke } from "@tauri-apps/api/core";
import { emit } from "@tauri-apps/api/event";
import { WebviewWindow } from "@tauri-apps/api/webviewWindow";

interface DiskInfo {
  name: string;
  total_space: number;
  available_space: number;
}

interface SystemInfo {
  cpu_brand: string;
  cpu_count: number;
  total_memory: number;
  used_memory: number;
  disks: DiskInfo[];
}

function formatGB(bytes: number): string {
  return (bytes / 1_073_741_824).toFixed(2);
}

export default function Dashboard() {
  const [info, setInfo] = useState<SystemInfo | null>(null);

  const fetchInfo = async () => {
    const data = await invoke<SystemInfo>("get_system_info");
    setInfo(data);
  };

  const showDiskDetails = async (disk: DiskInfo) => {
    const existing = await WebviewWindow.getByLabel("details");
    if (!existing) {
      new WebviewWindow("details", {
        url: "/details",
        title: "Disk Details",
        width: 500,
        height: 400,
      });
      await new Promise((r) => setTimeout(r, 500));
    } else {
      await existing.setFocus();
    }
    await emit("show-disk-details", disk);
  };

  useEffect(() => { fetchInfo(); }, []);

  if (!info) return <p>Loading...</p>;

  const memPercent = ((info.used_memory / info.total_memory) * 100).toFixed(1);

  return (
    <div style={{ padding: 20 }}>
      <h1>System Monitor</h1>
      <button onClick={fetchInfo}>Refresh</button>

      <section>
        <h2>CPU</h2>
        <p>{info.cpu_brand} - {info.cpu_count} cores</p>
      </section>

      <section>
        <h2>Memory ({memPercent}% used)</h2>
        <p>{formatGB(info.used_memory)} / {formatGB(info.total_memory)} GB</p>
      </section>

      <section>
        <h2>Disks (click for details)</h2>
        {info.disks.map((d, i) => (
          <p key={i} onClick={() => showDiskDetails(d)} style={{ cursor: "pointer" }}>
            {d.name || "Unnamed"}: {formatGB(d.available_space)} / {formatGB(d.total_space)} GB free
          </p>
        ))}
      </section>
    </div>
  );
}
```

**`src/Details.tsx`** (complete):
```tsx
import { useState, useEffect } from "react";
import { listen } from "@tauri-apps/api/event";

interface DiskInfo {
  name: string;
  total_space: number;
  available_space: number;
}

function formatGB(bytes: number): string {
  return (bytes / 1_073_741_824).toFixed(2);
}

export default function Details() {
  const [disk, setDisk] = useState<DiskInfo | null>(null);

  useEffect(() => {
    const unlisten = listen<DiskInfo>("show-disk-details", (event) => {
      setDisk(event.payload);
    });
    return () => { unlisten.then((fn) => fn()); };
  }, []);

  if (!disk) return <p>Select a disk from the dashboard to view details.</p>;

  const usedSpace = disk.total_space - disk.available_space;
  const usagePercent = ((usedSpace / disk.total_space) * 100).toFixed(1);

  return (
    <div style={{ padding: 20 }}>
      <h1>Disk: {disk.name || "Unnamed"}</h1>
      <p>Total: {formatGB(disk.total_space)} GB</p>
      <p>Used: {formatGB(usedSpace)} GB ({usagePercent}%)</p>
      <p>Free: {formatGB(disk.available_space)} GB</p>
      <div style={{ background: "#333", borderRadius: 4, height: 20, width: "100%" }}>
        <div style={{
          background: "#4caf50",
          borderRadius: 4,
          height: "100%",
          width: `${usagePercent}%`,
        }} />
      </div>
    </div>
  );
}
```

# Congratulations!

You've completed Phase 5.1! You now know how to:

- **Create system info commands** using the `sysinfo` crate
- **Build multi-window apps** from both Rust and JavaScript
- **Communicate between windows** using Tauri's event system
- **Implement the splashscreen pattern** for polished app startup

Next up: **Phase 5.2 - System Tray & Menus** where you'll add a system tray icon and native menus to your monitor app.
