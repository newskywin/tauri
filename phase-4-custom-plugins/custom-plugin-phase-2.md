Integrate your **System Info** plugin into a Tauri 2 host app. In Phase 2, you'll add plugin state management, lifecycle hooks, setup a host app, build a React dashboard UI, and learn advanced plugin patterns like managed state and error handling.

# Task 0: Create the Host App

### Task

Create a new Tauri 2 + React + TypeScript app that will consume your `tauri-plugin-system-info` plugin.

1. Scaffold a new app:
   ```bash
   cargo create-tauri-app sysinfo-dashboard --template react-ts
   ```
2. Install dependencies:
   ```bash
   cd sysinfo-dashboard
   npm install
   ```
3. Add your plugin as a **path dependency** in `src-tauri/Cargo.toml` (since it's a local crate).
4. Register the plugin in `src-tauri/src/lib.rs`.
5. Add the plugin's default permissions to `src-tauri/capabilities/default.json`.
6. Verify the app runs with `cargo tauri dev`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use a relative path dependency: `tauri-plugin-system-info = { path = "../../tauri-plugin-system-info" }`.
- Register with `.plugin(tauri_plugin_system_info::init())`.
- In `capabilities/default.json`, add `"system-info:default"` to the `permissions` array.
- Make sure the path in `Cargo.toml` correctly resolves to your plugin directory.

### Solution

1. Scaffold the app:
   ```bash
   cargo create-tauri-app sysinfo-dashboard --template react-ts
   cd sysinfo-dashboard
   npm install
   ```

2. Add the plugin dependency in `src-tauri/Cargo.toml`:
   ```toml
   [dependencies]
   tauri-plugin-system-info = { path = "../../tauri-plugin-system-info" }
   ```

3. Register the plugin in `src-tauri/src/lib.rs`:
   ```rust
   #[cfg_attr(mobile, tauri::mobile_entry_point)]
   pub fn run() {
       tauri::Builder::default()
           .plugin(tauri_plugin_system_info::init())
           .run(tauri::generate_context!())
           .expect("error while running tauri application");
   }
   ```

4. Update `src-tauri/capabilities/default.json` to grant permissions:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "default",
     "description": "Capability for the main window",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "system-info:default"
     ]
   }
   ```

5. Verify it runs:
   ```bash
   cargo tauri dev
   ```

---

# Task 1: Build the CPU Info Component

### Task

Create a React component that displays CPU information from your plugin.

1. Copy the TypeScript types and functions from your plugin's `guest-js/index.ts` into a new file `src/plugin-api.ts` in the host app (or reference the plugin's JS package directly).
2. Create `src/components/CpuInfo.tsx` that:
   - Calls `getCpuInfo()` on mount
   - Displays CPU brand, core count, and usage percentage
   - Shows a loading state while fetching
3. Render `<CpuInfo />` in `src/App.tsx`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `useEffect` + `useState` to fetch on mount.
- Copy the `invoke` calls and types from `guest-js/index.ts` into `src/plugin-api.ts`.
- For the invoke import, use `import { invoke } from "@tauri-apps/api/core"`.
- Format CPU usage with `toFixed(1)` for a clean display.

### Solution

1. Create `src/plugin-api.ts` with the types and functions:
   ```typescript
   import { invoke } from "@tauri-apps/api/core";

   export interface CpuInfo {
     cpu_count: number;
     cpu_brand: string;
     global_cpu_usage: number;
   }

   export interface MemoryInfo {
     total_memory: number;
     used_memory: number;
     total_swap: number;
     used_swap: number;
   }

   export interface DiskInfo {
     name: string;
     mount_point: string;
     total_space: number;
     available_space: number;
     file_system: string;
   }

   export async function getCpuInfo(): Promise<CpuInfo> {
     return await invoke<CpuInfo>("plugin:system-info|get_cpu_info");
   }

   export async function getMemoryInfo(): Promise<MemoryInfo> {
     return await invoke<MemoryInfo>("plugin:system-info|get_memory_info");
   }

   export async function getDiskInfo(): Promise<DiskInfo[]> {
     return await invoke<DiskInfo[]>("plugin:system-info|get_disk_info");
   }
   ```

2. Create `src/components/CpuInfo.tsx`:
   ```tsx
   import { useEffect, useState } from "react";
   import { getCpuInfo, type CpuInfo as CpuInfoType } from "../plugin-api";

   export default function CpuInfo() {
     const [info, setInfo] = useState<CpuInfoType | null>(null);

     useEffect(() => {
       getCpuInfo().then(setInfo);
     }, []);

     if (!info) return <p>Loading CPU info...</p>;

     return (
       <div className="card">
         <h2>CPU</h2>
         <p><strong>Brand:</strong> {info.cpu_brand}</p>
         <p><strong>Cores:</strong> {info.cpu_count}</p>
         <p><strong>Usage:</strong> {info.global_cpu_usage.toFixed(1)}%</p>
       </div>
     );
   }
   ```

3. Update `src/App.tsx`:
   ```tsx
   import CpuInfo from "./components/CpuInfo";

   function App() {
     return (
       <main>
         <h1>System Info Dashboard</h1>
         <CpuInfo />
       </main>
     );
   }

   export default App;
   ```

---

# Task 2: Add Memory and Disk Components

### Task

Create two more components to complete the dashboard:

1. **`src/components/MemoryInfo.tsx`** — displays total/used memory and swap. Format bytes as human-readable (e.g., "16.0 GB").
2. **`src/components/DiskInfo.tsx`** — displays a list of all disks with name, mount point, total/available space, and file system type.

Add both components to `src/App.tsx`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Create a helper function `formatBytes(bytes: number): string` that converts bytes to GB/MB/KB.
- Use `(bytes / (1024 ** 3)).toFixed(1) + " GB"` for a simple GB formatter.
- Map over the disk array to render each disk as a card or table row.
- Both components follow the same `useEffect` + `useState` pattern as `CpuInfo`.

### Solution

1. Create a shared helper `src/utils.ts`:
   ```typescript
   export function formatBytes(bytes: number): string {
     if (bytes >= 1024 ** 3) return (bytes / 1024 ** 3).toFixed(1) + " GB";
     if (bytes >= 1024 ** 2) return (bytes / 1024 ** 2).toFixed(1) + " MB";
     if (bytes >= 1024) return (bytes / 1024).toFixed(1) + " KB";
     return bytes + " B";
   }
   ```

2. Create `src/components/MemoryInfo.tsx`:
   ```tsx
   import { useEffect, useState } from "react";
   import { getMemoryInfo, type MemoryInfo as MemoryInfoType } from "../plugin-api";
   import { formatBytes } from "../utils";

   export default function MemoryInfo() {
     const [info, setInfo] = useState<MemoryInfoType | null>(null);

     useEffect(() => {
       getMemoryInfo().then(setInfo);
     }, []);

     if (!info) return <p>Loading memory info...</p>;

     return (
       <div className="card">
         <h2>Memory</h2>
         <p><strong>RAM:</strong> {formatBytes(info.used_memory)} / {formatBytes(info.total_memory)}</p>
         <p><strong>Swap:</strong> {formatBytes(info.used_swap)} / {formatBytes(info.total_swap)}</p>
       </div>
     );
   }
   ```

3. Create `src/components/DiskInfo.tsx`:
   ```tsx
   import { useEffect, useState } from "react";
   import { getDiskInfo, type DiskInfo as DiskInfoType } from "../plugin-api";
   import { formatBytes } from "../utils";

   export default function DiskInfo() {
     const [disks, setDisks] = useState<DiskInfoType[] | null>(null);

     useEffect(() => {
       getDiskInfo().then(setDisks);
     }, []);

     if (!disks) return <p>Loading disk info...</p>;

     return (
       <div className="card">
         <h2>Disks</h2>
         {disks.map((disk, i) => (
           <div key={i} style={{ marginBottom: "0.5rem" }}>
             <p><strong>{disk.name || "Unnamed"}</strong> ({disk.file_system})</p>
             <p>Mount: <code>{disk.mount_point}</code></p>
             <p>Space: {formatBytes(disk.available_space)} free / {formatBytes(disk.total_space)} total</p>
           </div>
         ))}
       </div>
     );
   }
   ```

4. Update `src/App.tsx`:
   ```tsx
   import CpuInfo from "./components/CpuInfo";
   import MemoryInfo from "./components/MemoryInfo";
   import DiskInfo from "./components/DiskInfo";

   function App() {
     return (
       <main>
         <h1>System Info Dashboard</h1>
         <CpuInfo />
         <MemoryInfo />
         <DiskInfo />
       </main>
     );
   }

   export default App;
   ```

---

# Task 3: Add Plugin State with `setup` Hook

### Task

Currently, each command creates a new `System` instance — this is wasteful. Use **plugin managed state** to share a single `System` instance across all commands.

1. In your plugin's `src/lib.rs`, add a `.setup()` lifecycle hook that initializes a `System` and stores it as managed state.
2. Wrap the state in `Mutex<System>` for thread safety.
3. Update all commands in `src/commands.rs` to accept `tauri::State<Mutex<System>>` instead of creating their own instance.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `.setup(|app, _api| { ... })` on the `Builder` to run code when the plugin initializes.
- Call `app.manage(Mutex::new(System::new_all()))` to register managed state.
- In commands, add a parameter `state: tauri::State<'_, Mutex<System>>` — Tauri injects it automatically.
- Lock the mutex with `state.lock().unwrap()` and call refresh methods before reading.

### Solution

1. Update `src/lib.rs` to add state setup:
   ```rust
   use tauri::{
       plugin::{Builder, TauriPlugin},
       Manager, Runtime,
   };
   use std::sync::Mutex;
   use sysinfo::System;

   mod commands;
   pub mod models;

   pub fn init<R: Runtime>() -> TauriPlugin<R> {
       Builder::new("system-info")
           .invoke_handler(tauri::generate_handler![
               commands::get_cpu_info,
               commands::get_memory_info,
               commands::get_disk_info,
           ])
           .setup(|app, _api| {
               app.manage(Mutex::new(System::new_all()));
               Ok(())
           })
           .build()
   }
   ```

2. Update `src/commands.rs` to use managed state:
   ```rust
   use std::sync::Mutex;
   use tauri::{command, State};
   use sysinfo::{System, Disks};
   use crate::models::{CpuInfo, MemoryInfo, DiskInfo};

   #[command]
   pub async fn get_cpu_info(state: State<'_, Mutex<System>>) -> Result<CpuInfo, String> {
       let mut sys = state.lock().map_err(|e| e.to_string())?;
       sys.refresh_cpu_all();

       let cpu_brand = sys.cpus()
           .first()
           .map(|cpu| cpu.brand().to_string())
           .unwrap_or_else(|| "Unknown".to_string());

       Ok(CpuInfo {
           cpu_count: sys.cpus().len(),
           cpu_brand,
           global_cpu_usage: sys.global_cpu_usage(),
       })
   }

   #[command]
   pub async fn get_memory_info(state: State<'_, Mutex<System>>) -> Result<MemoryInfo, String> {
       let mut sys = state.lock().map_err(|e| e.to_string())?;
       sys.refresh_memory();

       Ok(MemoryInfo {
           total_memory: sys.total_memory(),
           used_memory: sys.used_memory(),
           total_swap: sys.total_swap(),
           used_swap: sys.used_swap(),
       })
   }

   #[command]
   pub async fn get_disk_info() -> Vec<DiskInfo> {
       let disks = Disks::new_with_refreshed_list();

       disks.iter().map(|disk| DiskInfo {
           name: disk.name().to_string_lossy().to_string(),
           mount_point: disk.mount_point().to_string_lossy().to_string(),
           total_space: disk.total_space(),
           available_space: disk.available_space(),
           file_system: disk.file_system().to_string_lossy().to_string(),
       }).collect()
   }
   ```

   > Note: `get_disk_info` doesn't use the `System` state because `sysinfo::Disks` is a separate type. CPU and memory commands now share a single `System` instance.

---

# Task 4: Add Custom Error Handling

### Task

Your commands currently return `Result<T, String>`, but a proper plugin should have a structured error type. Create a custom error type for the plugin.

1. Create `src/error.rs` with a custom `Error` enum that covers:
   - `LockError` — when the mutex lock fails
   - `SystemError(String)` — for general system query failures
2. Implement `std::fmt::Display`, `serde::Serialize`, and `From<Error>` for Tauri's error conversion.
3. Update all commands to return `Result<T, Error>`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Tauri commands need error types that implement `serde::Serialize` so they can cross the IPC boundary.
- Implement `Into<tauri::InvokeError>` or `serde::Serialize` on your error — Tauri handles the conversion.
- Create a type alias `pub type Result<T> = std::result::Result<T, Error>` for convenience.

### Solution

1. Create `src/error.rs`:
   ```rust
   use serde::Serialize;

   #[derive(Debug, Serialize)]
   pub enum Error {
       LockError(String),
       SystemError(String),
   }

   impl std::fmt::Display for Error {
       fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
           match self {
               Error::LockError(msg) => write!(f, "Lock error: {msg}"),
               Error::SystemError(msg) => write!(f, "System error: {msg}"),
           }
       }
   }

   impl std::error::Error for Error {}

   pub type Result<T> = std::result::Result<T, Error>;
   ```

2. Update `src/lib.rs` to declare the module:
   ```rust
   mod commands;
   mod error;
   pub mod models;
   ```

3. Update `src/commands.rs` to use the custom error:
   ```rust
   use crate::error::{Error, Result};

   #[command]
   pub async fn get_cpu_info(state: State<'_, Mutex<System>>) -> Result<CpuInfo> {
       let mut sys = state.lock().map_err(|e| Error::LockError(e.to_string()))?;
       sys.refresh_cpu_all();

       let cpu_brand = sys.cpus()
           .first()
           .map(|cpu| cpu.brand().to_string())
           .unwrap_or_else(|| "Unknown".to_string());

       Ok(CpuInfo {
           cpu_count: sys.cpus().len(),
           cpu_brand,
           global_cpu_usage: sys.global_cpu_usage(),
       })
   }

   #[command]
   pub async fn get_memory_info(state: State<'_, Mutex<System>>) -> Result<MemoryInfo> {
       let mut sys = state.lock().map_err(|e| Error::LockError(e.to_string()))?;
       sys.refresh_memory();

       Ok(MemoryInfo {
           total_memory: sys.total_memory(),
           used_memory: sys.used_memory(),
           total_swap: sys.total_swap(),
           used_swap: sys.used_swap(),
       })
   }

   #[command]
   pub async fn get_disk_info() -> Result<Vec<DiskInfo>> {
       Ok(Disks::new_with_refreshed_list()
           .iter()
           .map(|disk| DiskInfo {
               name: disk.name().to_string_lossy().to_string(),
               mount_point: disk.mount_point().to_string_lossy().to_string(),
               total_space: disk.total_space(),
               available_space: disk.available_space(),
               file_system: disk.file_system().to_string_lossy().to_string(),
           })
           .collect())
   }
   ```

---

# Task 5: Add a Refresh Button with Auto-Refresh

### Task

Static data is boring! Add interactivity to the dashboard:

1. Add a **Refresh** button to each component that re-fetches the data.
2. Add an **auto-refresh toggle** that polls every 2 seconds when enabled.
3. Create a shared `useSystemInfo` hook in `src/hooks/useSystemInfo.ts` that handles fetching, loading state, and auto-refresh logic.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Create a custom hook that takes a fetch function and returns `{ data, loading, refresh }`.
- Use `setInterval` for auto-refresh, cleaned up in the `useEffect` return.
- Accept an `autoRefresh` boolean and `interval` number as parameters.
- Each component can use `useSystemInfo(getCpuInfo, { autoRefresh, interval: 2000 })`.

### Solution

1. Create `src/hooks/useSystemInfo.ts`:
   ```typescript
   import { useEffect, useState, useCallback } from "react";

   interface Options {
     autoRefresh?: boolean;
     interval?: number;
   }

   export function useSystemInfo<T>(
     fetcher: () => Promise<T>,
     options: Options = {}
   ) {
     const { autoRefresh = false, interval = 2000 } = options;
     const [data, setData] = useState<T | null>(null);
     const [loading, setLoading] = useState(true);

     const refresh = useCallback(() => {
       setLoading(true);
       fetcher().then((result) => {
         setData(result);
         setLoading(false);
       });
     }, [fetcher]);

     useEffect(() => {
       refresh();
     }, [refresh]);

     useEffect(() => {
       if (!autoRefresh) return;
       const id = setInterval(refresh, interval);
       return () => clearInterval(id);
     }, [autoRefresh, interval, refresh]);

     return { data, loading, refresh };
   }
   ```

2. Update `src/components/CpuInfo.tsx` to use the hook:
   ```tsx
   import { getCpuInfo } from "../plugin-api";
   import { useSystemInfo } from "../hooks/useSystemInfo";

   interface Props {
     autoRefresh?: boolean;
   }

   export default function CpuInfo({ autoRefresh = false }: Props) {
     const { data: info, loading, refresh } = useSystemInfo(getCpuInfo, {
       autoRefresh,
     });

     return (
       <div className="card">
         <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center" }}>
           <h2>CPU</h2>
           <button onClick={refresh} disabled={loading}>Refresh</button>
         </div>
         {info ? (
           <>
             <p><strong>Brand:</strong> {info.cpu_brand}</p>
             <p><strong>Cores:</strong> {info.cpu_count}</p>
             <p><strong>Usage:</strong> {info.global_cpu_usage.toFixed(1)}%</p>
           </>
         ) : (
           <p>Loading...</p>
         )}
       </div>
     );
   }
   ```

3. Apply the same pattern to `MemoryInfo` and `DiskInfo` components (replace `useEffect`/`useState` with `useSystemInfo`).

4. Add an auto-refresh toggle in `src/App.tsx`:
   ```tsx
   import { useState } from "react";
   import CpuInfo from "./components/CpuInfo";
   import MemoryInfo from "./components/MemoryInfo";
   import DiskInfo from "./components/DiskInfo";

   function App() {
     const [autoRefresh, setAutoRefresh] = useState(false);

     return (
       <main>
         <h1>System Info Dashboard</h1>
         <label>
           <input
             type="checkbox"
             checked={autoRefresh}
             onChange={(e) => setAutoRefresh(e.target.checked)}
           />
           Auto-refresh (every 2s)
         </label>
         <CpuInfo autoRefresh={autoRefresh} />
         <MemoryInfo autoRefresh={autoRefresh} />
         <DiskInfo autoRefresh={autoRefresh} />
       </main>
     );
   }

   export default App;
   ```

---

# Task 6: Plugin Lifecycle — the `on_event` Hook

### Task

Tauri plugins can react to application lifecycle events. Add an `on_event` hook to your plugin that logs when the app is ready and when it's about to exit.

1. In your plugin's `src/lib.rs`, add `.on_event()` to the Builder.
2. Handle `RunEvent::Ready` and `RunEvent::ExitRequested` events.
3. Print messages to stdout so you can see them in the terminal.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `.on_event(|app, event| { ... })` on the Builder.
- Match on `tauri::RunEvent::Ready` and `tauri::RunEvent::ExitRequested { .. }`.
- You'll need `use tauri::RunEvent` in scope.
- These events fire at app-level, not per-window.

### Solution

1. Update `src/lib.rs`:
   ```rust
   use tauri::{
       plugin::{Builder, TauriPlugin},
       Manager, RunEvent, Runtime,
   };
   use std::sync::Mutex;
   use sysinfo::System;

   mod commands;
   mod error;
   pub mod models;

   pub fn init<R: Runtime>() -> TauriPlugin<R> {
       Builder::new("system-info")
           .invoke_handler(tauri::generate_handler![
               commands::get_cpu_info,
               commands::get_memory_info,
               commands::get_disk_info,
           ])
           .setup(|app, _api| {
               app.manage(Mutex::new(System::new_all()));
               Ok(())
           })
           .on_event(|_app, event| {
               match event {
                   RunEvent::Ready => {
                       println!("[system-info] Plugin ready — system monitoring active");
                   }
                   RunEvent::ExitRequested { .. } => {
                       println!("[system-info] App exit requested — cleaning up");
                   }
                   _ => {}
               }
           })
           .build()
   }
   ```

2. Run the app with `cargo tauri dev` and observe the terminal output:
   - You should see `[system-info] Plugin ready — system monitoring active` when the app starts.
   - You should see `[system-info] App exit requested — cleaning up` when you close the window.

---

# Task 7: Phase Summary — Full Project Review

### Task

You've built a complete Tauri 2 plugin with managed state, custom errors, lifecycle hooks, and a React dashboard that consumes it. Review the final state of all key files below.

### Solution

**Plugin — `src/lib.rs`**:
```rust
use tauri::{
    plugin::{Builder, TauriPlugin},
    Manager, RunEvent, Runtime,
};
use std::sync::Mutex;
use sysinfo::System;

mod commands;
mod error;
pub mod models;

pub fn init<R: Runtime>() -> TauriPlugin<R> {
    Builder::new("system-info")
        .invoke_handler(tauri::generate_handler![
            commands::get_cpu_info,
            commands::get_memory_info,
            commands::get_disk_info,
        ])
        .setup(|app, _api| {
            app.manage(Mutex::new(System::new_all()));
            Ok(())
        })
        .on_event(|_app, event| {
            match event {
                RunEvent::Ready => {
                    println!("[system-info] Plugin ready — system monitoring active");
                }
                RunEvent::ExitRequested { .. } => {
                    println!("[system-info] App exit requested — cleaning up");
                }
                _ => {}
            }
        })
        .build()
}
```

**Plugin — `src/error.rs`**:
```rust
use serde::Serialize;

#[derive(Debug, Serialize)]
pub enum Error {
    LockError(String),
    SystemError(String),
}

impl std::fmt::Display for Error {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Error::LockError(msg) => write!(f, "Lock error: {msg}"),
            Error::SystemError(msg) => write!(f, "System error: {msg}"),
        }
    }
}

impl std::error::Error for Error {}

pub type Result<T> = std::result::Result<T, Error>;
```

**Plugin — `src/models.rs`**:
```rust
use serde::Serialize;

#[derive(Serialize)]
pub struct CpuInfo {
    pub cpu_count: usize,
    pub cpu_brand: String,
    pub global_cpu_usage: f32,
}

#[derive(Serialize)]
pub struct MemoryInfo {
    pub total_memory: u64,
    pub used_memory: u64,
    pub total_swap: u64,
    pub used_swap: u64,
}

#[derive(Serialize)]
pub struct DiskInfo {
    pub name: String,
    pub mount_point: String,
    pub total_space: u64,
    pub available_space: u64,
    pub file_system: String,
}
```

**Plugin — `src/commands.rs`**:
```rust
use std::sync::Mutex;
use tauri::{command, State};
use sysinfo::{System, Disks};
use crate::error::{Error, Result};
use crate::models::{CpuInfo, MemoryInfo, DiskInfo};

#[command]
pub async fn get_cpu_info(state: State<'_, Mutex<System>>) -> Result<CpuInfo> {
    let mut sys = state.lock().map_err(|e| Error::LockError(e.to_string()))?;
    sys.refresh_cpu_all();

    let cpu_brand = sys.cpus()
        .first()
        .map(|cpu| cpu.brand().to_string())
        .unwrap_or_else(|| "Unknown".to_string());

    Ok(CpuInfo {
        cpu_count: sys.cpus().len(),
        cpu_brand,
        global_cpu_usage: sys.global_cpu_usage(),
    })
}

#[command]
pub async fn get_memory_info(state: State<'_, Mutex<System>>) -> Result<MemoryInfo> {
    let mut sys = state.lock().map_err(|e| Error::LockError(e.to_string()))?;
    sys.refresh_memory();

    Ok(MemoryInfo {
        total_memory: sys.total_memory(),
        used_memory: sys.used_memory(),
        total_swap: sys.total_swap(),
        used_swap: sys.used_swap(),
    })
}

#[command]
pub async fn get_disk_info() -> Result<Vec<DiskInfo>> {
    Ok(Disks::new_with_refreshed_list()
        .iter()
        .map(|disk| DiskInfo {
            name: disk.name().to_string_lossy().to_string(),
            mount_point: disk.mount_point().to_string_lossy().to_string(),
            total_space: disk.total_space(),
            available_space: disk.available_space(),
            file_system: disk.file_system().to_string_lossy().to_string(),
        })
        .collect())
}
```

**Host App — `src/App.tsx`**:
```tsx
import { useState } from "react";
import CpuInfo from "./components/CpuInfo";
import MemoryInfo from "./components/MemoryInfo";
import DiskInfo from "./components/DiskInfo";

function App() {
  const [autoRefresh, setAutoRefresh] = useState(false);

  return (
    <main>
      <h1>System Info Dashboard</h1>
      <label>
        <input
          type="checkbox"
          checked={autoRefresh}
          onChange={(e) => setAutoRefresh(e.target.checked)}
        />
        Auto-refresh (every 2s)
      </label>
      <CpuInfo autoRefresh={autoRefresh} />
      <MemoryInfo autoRefresh={autoRefresh} />
      <DiskInfo autoRefresh={autoRefresh} />
    </main>
  );
}

export default App;
```

**Host App — `src/hooks/useSystemInfo.ts`**:
```typescript
import { useEffect, useState, useCallback } from "react";

interface Options {
  autoRefresh?: boolean;
  interval?: number;
}

export function useSystemInfo<T>(
  fetcher: () => Promise<T>,
  options: Options = {}
) {
  const { autoRefresh = false, interval = 2000 } = options;
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);

  const refresh = useCallback(() => {
    setLoading(true);
    fetcher().then((result) => {
      setData(result);
      setLoading(false);
    });
  }, [fetcher]);

  useEffect(() => {
    refresh();
  }, [refresh]);

  useEffect(() => {
    if (!autoRefresh) return;
    const id = setInterval(refresh, interval);
    return () => clearInterval(id);
  }, [autoRefresh, interval, refresh]);

  return { data, loading, refresh };
}
```

# Congratulations on completing Phase 2!

You've mastered the full plugin development lifecycle in Tauri 2:

- **Plugin architecture** — Builder pattern, commands, guest JS, permissions
- **Managed state** — sharing a `System` instance across commands with `Mutex`
- **Custom errors** — structured, serializable error types for IPC
- **Lifecycle hooks** — `setup` for initialization, `on_event` for app events
- **Host integration** — consuming the plugin in a real Tauri app with a React dashboard
- **Permissions** — granular access control for each command

You now know how to build, structure, and integrate custom Tauri 2 plugins — a skill that makes you effective at extending Tauri beyond its built-in capabilities.
