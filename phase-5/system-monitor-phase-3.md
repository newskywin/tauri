# Phase 5.3: Advanced IPC & Real-Time Data - System Monitor Dashboard

Implement real-time data streaming from Rust to the frontend using Tauri channels, background monitoring tasks, progress reporting, and system notifications.

---

# Task 0: Add Dependencies for Streaming

### Task

Prepare the project for real-time data streaming by adding the necessary dependencies.

- Add `tokio` with the `time` feature to `src-tauri/Cargo.toml` (Tauri 2 already includes tokio, but you may need the `time` feature)
- Add the `tauri-plugin-notification` plugin for system notifications
- Install the frontend package: `pnpm add @tauri-apps/plugin-notification`
- Add notification permissions to your capability file

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Check if `tokio` is already in your `Cargo.toml` via Tauri's dependency — you may need to add it explicitly for `time`
- For the notification plugin: `cargo add tauri-plugin-notification` in `src-tauri/`
- Register the plugin with `.plugin(tauri_plugin_notification::init())` on the Builder
- Add `"notification:default"` to your capability permissions

### Solution

1. In `src-tauri/`, add the notification plugin:
   ```bash
   cd src-tauri && cargo add tauri-plugin-notification
   ```

2. Ensure `tokio` has the `time` feature in `src-tauri/Cargo.toml`:
   ```toml
   tokio = { version = "1", features = ["time"] }
   ```

3. Install the frontend notification package:
   ```bash
   pnpm add @tauri-apps/plugin-notification
   ```

4. Register the plugin in your Builder (in `lib.rs`):
   ```rust
   tauri::Builder::default()
       .plugin(tauri_plugin_notification::init())
       // ... rest of the builder
   ```

5. Update `src-tauri/capabilities/default.json` to add permissions:
   ```json
   "permissions": [
     "core:default",
     "core:window:allow-set-focus",
     "core:webview:allow-create-webview-window",
     "notification:default"
   ]
   ```

---

# Task 1: Stream CPU Usage with Channel

### Task

Create a command that streams real-time CPU usage data to the frontend using Tauri's **`Channel`** API. Unlike events, channels provide a typed, high-performance streaming mechanism designed for continuous data flow.

- Define a `CpuReading` struct with `usage` (Vec of per-core percentages) and `timestamp` (milliseconds)
- Create an async command `stream_cpu` that accepts a `Channel<CpuReading>` parameter
- Send CPU readings every second through the channel
- The command should run until the channel is dropped (frontend disconnects)

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import `tauri::ipc::Channel` for the streaming channel
- The channel parameter name in Rust (e.g., `on_event`) maps to camelCase in JS (`onEvent`)
- Use `sysinfo::System` to read per-CPU usage, but remember to call `refresh_cpu_all()` twice with a delay for accurate readings
- Use `tokio::time::interval` for precise timing
- When `channel.send()` returns an error, the frontend has disconnected — break the loop

### Solution

1. Add the import at the top of `lib.rs`:
   ```rust
   use tauri::ipc::Channel;
   ```

2. Define the streaming data type:
   ```rust
   #[derive(Clone, Serialize)]
   pub struct CpuReading {
       usage: Vec<f32>,
       timestamp: u64,
   }
   ```

3. Create the streaming command:
   ```rust
   #[tauri::command]
   async fn stream_cpu(on_event: Channel<CpuReading>) {
       let mut sys = System::new();
       sys.refresh_cpu_all();
       // Initial refresh needs time to establish baseline
       tokio::time::sleep(std::time::Duration::from_millis(500)).await;

       let mut interval = tokio::time::interval(std::time::Duration::from_secs(1));

       loop {
           interval.tick().await;
           sys.refresh_cpu_all();

           let usage: Vec<f32> = sys.cpus().iter().map(|cpu| cpu.cpu_usage()).collect();
           let timestamp = std::time::SystemTime::now()
               .duration_since(std::time::UNIX_EPOCH)
               .unwrap()
               .as_millis() as u64;

           let reading = CpuReading { usage, timestamp };

           // If send fails, the frontend disconnected
           if on_event.send(reading).is_err() {
               break;
           }
       }
   }
   ```

4. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![
       get_system_info,
       open_details_window,
       show_disk_context_menu,
       stream_cpu,
   ])
   ```

---

# Task 2: Display Real-Time CPU Chart

### Task

Create a `CpuMonitor` component that connects to the `stream_cpu` channel and displays a live-updating CPU usage visualization.

- Import `Channel` from `@tauri-apps/api/core`
- Create a channel, set its `onmessage` callback, and pass it to `invoke("stream_cpu")`
- Display per-core usage as animated bars that update in real time
- Show the average CPU usage as a percentage
- Clean up when the component unmounts

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- `new Channel<T>()` creates a frontend channel; set `.onmessage` before invoking
- Pass the channel as `{ onEvent: channel }` to match the Rust parameter name
- Use `useRef` to store the channel reference for cleanup
- Keep a history of readings in state for the visualization (e.g., last 30 readings)

### Solution

1. Create `src/CpuMonitor.tsx`:
   ```tsx
   import { useState, useEffect, useRef } from "react";
   import { invoke, Channel } from "@tauri-apps/api/core";

   interface CpuReading {
     usage: number[];
     timestamp: number;
   }

   export default function CpuMonitor() {
     const [currentUsage, setCurrentUsage] = useState<number[]>([]);
     const [history, setHistory] = useState<number[]>([]);
     const channelRef = useRef<Channel<CpuReading> | null>(null);

     useEffect(() => {
       const channel = new Channel<CpuReading>();
       channelRef.current = channel;

       channel.onmessage = (reading: CpuReading) => {
         setCurrentUsage(reading.usage);

         // Track average CPU over time (last 60 readings)
         const avg =
           reading.usage.reduce((a, b) => a + b, 0) / reading.usage.length;
         setHistory((prev) => [...prev.slice(-59), avg]);
       };

       invoke("stream_cpu", { onEvent: channel });

       return () => {
         // Channel is cleaned up when the component unmounts
         channelRef.current = null;
       };
     }, []);

     const average =
       currentUsage.length > 0
         ? (
             currentUsage.reduce((a, b) => a + b, 0) / currentUsage.length
           ).toFixed(1)
         : "0.0";

     return (
       <div style={{ padding: 20 }}>
         <h2>CPU Usage: {average}%</h2>

         {/* Per-core bars */}
         <div style={{ display: "flex", gap: 4, alignItems: "flex-end", height: 100 }}>
           {currentUsage.map((usage, i) => (
             <div
               key={i}
               style={{
                 width: 20,
                 height: `${usage}%`,
                 background: usage > 80 ? "#f44336" : usage > 50 ? "#ff9800" : "#4caf50",
                 borderRadius: "2px 2px 0 0",
                 transition: "height 0.3s ease",
               }}
               title={`Core ${i}: ${usage.toFixed(1)}%`}
             />
           ))}
         </div>
         <p style={{ fontSize: 12, color: "#888" }}>Per-core usage</p>

         {/* History sparkline */}
         <h3>Average CPU History</h3>
         <div style={{ display: "flex", gap: 1, alignItems: "flex-end", height: 60 }}>
           {history.map((val, i) => (
             <div
               key={i}
               style={{
                 width: 4,
                 height: `${val}%`,
                 background: "#2196f3",
                 borderRadius: 1,
               }}
             />
           ))}
         </div>
       </div>
     );
   }
   ```

2. Add the component to `src/Dashboard.tsx`:
   ```tsx
   import CpuMonitor from "./CpuMonitor";

   // Inside the Dashboard return, add:
   <CpuMonitor />
   ```

---

# Task 3: Background Monitoring Task

### Task

Create a background task in Rust that continuously monitors system metrics and emits alerts when thresholds are exceeded. This task runs independently of any frontend command invocation.

- Spawn a background `tokio` task in the `setup` hook
- Monitor memory usage every 5 seconds
- When memory usage exceeds 80%, emit a `"memory-alert"` event to all windows
- Use the managed `MonitoringState` to check if monitoring is enabled before checking

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `tauri::async_runtime::spawn()` to spawn a background task from `setup`
- Clone the `AppHandle` to move it into the spawned task (`app.handle().clone()`)
- Use `app_handle.state::<MonitoringState>()` inside the task to check the toggle
- Use `app_handle.emit("memory-alert", payload)` to notify all windows

### Solution

1. Define an alert payload struct:
   ```rust
   #[derive(Clone, Serialize)]
   pub struct MemoryAlert {
       used_memory: u64,
       total_memory: u64,
       usage_percent: f64,
   }
   ```

2. In the `setup` hook, after managing state, spawn the background task:
   ```rust
   let app_handle = app.handle().clone();

   tauri::async_runtime::spawn(async move {
       let mut interval = tokio::time::interval(std::time::Duration::from_secs(5));

       loop {
           interval.tick().await;

           // Check if monitoring is enabled
           let state = app_handle.state::<MonitoringState>();
           let is_monitoring = *state.0.lock().unwrap();
           if !is_monitoring {
               continue;
           }

           // Check memory
           let mut sys = System::new();
           sys.refresh_memory();

           let total = sys.total_memory();
           let used = sys.used_memory();
           let usage_percent = (used as f64 / total as f64) * 100.0;

           if usage_percent > 80.0 {
               let alert = MemoryAlert {
                   used_memory: used,
                   total_memory: total,
                   usage_percent,
               };
               let _ = app_handle.emit("memory-alert", alert);
           }
       }
   });
   ```

3. In `src/Dashboard.tsx`, listen for memory alerts:
   ```tsx
   const [alert, setAlert] = useState<string | null>(null);

   useEffect(() => {
     const unlisten = listen<{ usage_percent: number }>("memory-alert", (event) => {
       setAlert(`Memory usage high: ${event.payload.usage_percent.toFixed(1)}%`);
       setTimeout(() => setAlert(null), 5000);
     });
     return () => { unlisten.then((fn) => fn()); };
   }, []);

   // In the JSX:
   {alert && (
     <div style={{
       background: "#f44336",
       color: "white",
       padding: "8px 16px",
       borderRadius: 4,
       marginBottom: 10,
     }}>
       {alert}
     </div>
   )}
   ```

---

# Task 4: Progress Reporting

### Task

Create a command that performs a "system scan" (scanning all files in a directory) and reports progress back to the frontend using a channel. This demonstrates the progress reporting pattern.

- Create a `scan_directory` command that takes a path and a `Channel<ScanProgress>`
- Define `ScanProgress` with fields: `scanned`, `total`, `current_file`
- Walk the directory tree, sending progress updates
- Return a summary when complete

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `std::fs::read_dir` recursively or `walkdir` crate for directory traversal
- First count total entries (quick pass), then iterate with progress updates
- Send progress through the channel every N files to avoid overwhelming the frontend
- Return a `ScanResult` with total files, total size, etc.

### Solution

1. Add the progress types:
   ```rust
   #[derive(Clone, Serialize)]
   pub struct ScanProgress {
       scanned: usize,
       total: usize,
       current_file: String,
   }

   #[derive(Serialize)]
   pub struct ScanResult {
       total_files: usize,
       total_size: u64,
   }
   ```

2. Create a helper to count files:
   ```rust
   fn count_entries(path: &std::path::Path) -> usize {
       let mut count = 0;
       if let Ok(entries) = std::fs::read_dir(path) {
           for entry in entries.flatten() {
               count += 1;
               if entry.path().is_dir() {
                   count += count_entries(&entry.path());
               }
           }
       }
       count
   }
   ```

3. Create the command:
   ```rust
   #[tauri::command]
   async fn scan_directory(
       path: String,
       on_progress: Channel<ScanProgress>,
   ) -> Result<ScanResult, String> {
       let root = std::path::PathBuf::from(&path);
       if !root.exists() {
           return Err("Path does not exist".to_string());
       }

       // Count total entries first
       let total = count_entries(&root);

       let mut scanned = 0usize;
       let mut total_size = 0u64;

       fn walk(
           path: &std::path::Path,
           scanned: &mut usize,
           total_size: &mut u64,
           total: usize,
           on_progress: &Channel<ScanProgress>,
       ) {
           if let Ok(entries) = std::fs::read_dir(path) {
               for entry in entries.flatten() {
                   *scanned += 1;

                   if let Ok(meta) = entry.metadata() {
                       *total_size += meta.len();
                   }

                   // Send progress every 10 files
                   if *scanned % 10 == 0 || *scanned == total {
                       let _ = on_progress.send(ScanProgress {
                           scanned: *scanned,
                           total,
                           current_file: entry.path().to_string_lossy().to_string(),
                       });
                   }

                   if entry.path().is_dir() {
                       walk(&entry.path(), scanned, total_size, total, on_progress);
                   }
               }
           }
       }

       walk(&root, &mut scanned, &mut total_size, total, &on_progress);

       Ok(ScanResult {
           total_files: scanned,
           total_size,
       })
   }
   ```

4. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![
       get_system_info,
       open_details_window,
       show_disk_context_menu,
       stream_cpu,
       scan_directory,
   ])
   ```

5. Create the frontend component `src/Scanner.tsx`:
   ```tsx
   import { useState } from "react";
   import { invoke, Channel } from "@tauri-apps/api/core";

   interface ScanProgress {
     scanned: number;
     total: number;
     current_file: string;
   }

   interface ScanResult {
     total_files: number;
     total_size: number;
   }

   export default function Scanner() {
     const [progress, setProgress] = useState<ScanProgress | null>(null);
     const [result, setResult] = useState<ScanResult | null>(null);
     const [scanning, setScanning] = useState(false);

     const startScan = async () => {
       setScanning(true);
       setResult(null);

       const channel = new Channel<ScanProgress>();
       channel.onmessage = (msg: ScanProgress) => {
         setProgress(msg);
       };

       const res = await invoke<ScanResult>("scan_directory", {
         path: "/tmp",
         onProgress: channel,
       });

       setResult(res);
       setScanning(false);
     };

     const percent = progress ? ((progress.scanned / progress.total) * 100).toFixed(0) : 0;

     return (
       <div style={{ padding: 20 }}>
         <h2>Directory Scanner</h2>
         <button onClick={startScan} disabled={scanning}>
           {scanning ? "Scanning..." : "Scan /tmp"}
         </button>

         {progress && scanning && (
           <div style={{ marginTop: 10 }}>
             <div style={{ background: "#333", borderRadius: 4, height: 20, width: "100%" }}>
               <div style={{
                 background: "#2196f3",
                 borderRadius: 4,
                 height: "100%",
                 width: `${percent}%`,
                 transition: "width 0.1s",
               }} />
             </div>
             <p>{progress.scanned} / {progress.total} files ({percent}%)</p>
             <p style={{ fontSize: 12, color: "#888", wordBreak: "break-all" }}>
               {progress.current_file}
             </p>
           </div>
         )}

         {result && (
           <div style={{ marginTop: 10 }}>
             <p>Scan complete: {result.total_files} files, {(result.total_size / 1_048_576).toFixed(2)} MB</p>
           </div>
         )}
       </div>
     );
   }
   ```

---

# Task 5: System Notifications

### Task

Send a native OS notification when the background monitoring detects high memory usage, using `tauri-plugin-notification`.

- Import the notification plugin in the Rust backend
- When a memory alert fires and monitoring is active, send a system notification
- Also add a button in the frontend to manually test notifications

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `tauri_plugin_notification::NotificationExt` trait on the `AppHandle`
- Call `app_handle.notification().builder().title("...").body("...").show()`
- On the frontend, use `sendNotification` from `@tauri-apps/plugin-notification`
- You may need to call `requestPermission()` first

### Solution

1. In `src-tauri/src/lib.rs`, add the import:
   ```rust
   use tauri_plugin_notification::NotificationExt;
   ```

2. In the background monitoring task, after emitting the `"memory-alert"` event, add:
   ```rust
   if usage_percent > 80.0 {
       let alert = MemoryAlert {
           used_memory: used,
           total_memory: total,
           usage_percent,
       };
       let _ = app_handle.emit("memory-alert", alert);

       // Send native notification
       let _ = app_handle
           .notification()
           .builder()
           .title("System Monitor Alert")
           .body(format!("Memory usage is at {:.1}%!", usage_percent))
           .show();
   }
   ```

3. On the frontend, add a test notification button to `src/Dashboard.tsx`:
   ```tsx
   import {
     isPermissionGranted,
     requestPermission,
     sendNotification,
   } from "@tauri-apps/plugin-notification";

   const testNotification = async () => {
     let granted = await isPermissionGranted();
     if (!granted) {
       const permission = await requestPermission();
       granted = permission === "granted";
     }
     if (granted) {
       sendNotification({
         title: "System Monitor",
         body: "Notifications are working!",
       });
     }
   };

   // In the JSX:
   <button onClick={testNotification}>Test Notification</button>
   ```

---

# Task 6: Phase Summary - Complete Integration

### Task

Review the final state of the project. Verify that all features work together:
1. Splashscreen shows on launch, then transitions to dashboard
2. CPU usage streams in real time with animated bars
3. System tray with show/hide/monitoring toggle/quit
4. Left-clicking tray icon shows the window, closing minimizes to tray
5. Application menu bar with Refresh and View options
6. Click a disk to see details in a second window
7. Right-click a disk for a context menu
8. Directory scanner with progress bar
9. Notifications fire when memory exceeds threshold

### Solution

**Frontend structure** (complete):
```
src/
  App.tsx         — Simple router (pathname-based)
  Dashboard.tsx   — Main dashboard with system info + alerts
  Details.tsx     — Disk detail view (second window)
  CpuMonitor.tsx  — Real-time CPU streaming display
  Scanner.tsx     — Directory scanner with progress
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
import { emit, listen } from "@tauri-apps/api/event";
import { WebviewWindow } from "@tauri-apps/api/webviewWindow";
import {
  isPermissionGranted,
  requestPermission,
  sendNotification,
} from "@tauri-apps/plugin-notification";
import CpuMonitor from "./CpuMonitor";
import Scanner from "./Scanner";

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
  const [monitoring, setMonitoring] = useState(false);
  const [alert, setAlert] = useState<string | null>(null);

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

  const handleDiskContextMenu = async (e: React.MouseEvent, disk: DiskInfo) => {
    e.preventDefault();
    await invoke("show_disk_context_menu", { diskName: disk.name || "Unnamed" });
  };

  const testNotification = async () => {
    let granted = await isPermissionGranted();
    if (!granted) {
      const permission = await requestPermission();
      granted = permission === "granted";
    }
    if (granted) {
      sendNotification({ title: "System Monitor", body: "Notifications are working!" });
    }
  };

  useEffect(() => { fetchInfo(); }, []);

  useEffect(() => {
    const u1 = listen("menu-refresh", () => { fetchInfo(); });
    const u2 = listen<boolean>("monitoring-changed", (e) => { setMonitoring(e.payload); });
    const u3 = listen<{ usage_percent: number }>("memory-alert", (e) => {
      setAlert(`Memory usage high: ${e.payload.usage_percent.toFixed(1)}%`);
      setTimeout(() => setAlert(null), 5000);
    });

    return () => {
      u1.then((fn) => fn());
      u2.then((fn) => fn());
      u3.then((fn) => fn());
    };
  }, []);

  if (!info) return <p>Loading...</p>;

  const memPercent = ((info.used_memory / info.total_memory) * 100).toFixed(1);

  return (
    <div style={{ padding: 20 }}>
      <h1>System Monitor</h1>
      <div style={{ display: "flex", gap: 8 }}>
        <button onClick={fetchInfo}>Refresh</button>
        <button onClick={testNotification}>Test Notification</button>
      </div>

      <p>Monitoring: {monitoring ? "Active" : "Inactive"}</p>

      {alert && (
        <div style={{
          background: "#f44336", color: "white",
          padding: "8px 16px", borderRadius: 4, marginBottom: 10,
        }}>
          {alert}
        </div>
      )}

      <section>
        <h2>CPU</h2>
        <p>{info.cpu_brand} - {info.cpu_count} cores</p>
      </section>

      <CpuMonitor />

      <section>
        <h2>Memory ({memPercent}% used)</h2>
        <p>{formatGB(info.used_memory)} / {formatGB(info.total_memory)} GB</p>
      </section>

      <section>
        <h2>Disks (click for details, right-click for menu)</h2>
        {info.disks.map((d, i) => (
          <p
            key={i}
            onClick={() => showDiskDetails(d)}
            onContextMenu={(e) => handleDiskContextMenu(e, d)}
            style={{ cursor: "pointer" }}
          >
            {d.name || "Unnamed"}: {formatGB(d.available_space)} / {formatGB(d.total_space)} GB free
          </p>
        ))}
      </section>

      <Scanner />
    </div>
  );
}
```

**Key Tauri 2 concepts practiced:**

| Concept | API Used |
|---------|----------|
| Streaming IPC | `tauri::ipc::Channel<T>` + `Channel` from JS |
| Background tasks | `tauri::async_runtime::spawn()` |
| Progress reporting | `Channel<ScanProgress>` with incremental sends |
| System notifications | `tauri-plugin-notification` |
| Event broadcasting | `app_handle.emit()` to all windows |

# Congratulations!

You've completed Phase 5 of the Tauri Learning Plan! You've built a full-featured **System Monitor Dashboard** with:

- **Multi-window architecture** with splashscreen, dashboard, and details views
- **System tray** with menu, click handlers, and minimize-to-tray behavior
- **Native menus** (application menu bar + context menus)
- **Real-time data streaming** from Rust to React via channels
- **Background monitoring** with threshold-based alerts
- **Progress reporting** for long-running operations
- **System notifications** for alerting users

You now have deep practical knowledge of Tauri 2's advanced patterns. These techniques are the building blocks for production-quality desktop applications.
