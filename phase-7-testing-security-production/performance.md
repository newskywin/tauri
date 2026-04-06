Performance optimization for Tauri 2 — bundle size reduction, frontend optimization, lazy-loading webviews, and Rust backend profiling.

# Task 0: Measure Your Baseline

### Task
Before optimizing, you need to know where you stand. Measure the **baseline performance** of your Task Manager app:

- **Bundle size**: How large is the final installer/app?
- **Startup time**: How long from launch to interactive UI?
- **Memory usage**: How much RAM does the app consume at idle and under load?
- **Binary size**: How large is the Rust binary alone?

Record these numbers so you can compare after each optimization.

### Hint
- Use `ls -lh` on the output bundles in `src-tauri/target/release/bundle/`.
- Use `time` command on macOS/Linux to measure startup time, or measure from Rust using `std::time::Instant`.
- Use Activity Monitor (macOS), Task Manager (Windows), or `htop` (Linux) for memory.
- The Rust binary is at `src-tauri/target/release/your-app-name`.

### Solution
1. Build the release version:
   ```bash
   cargo tauri build
   ```
2. Measure bundle sizes:
   ```bash
   # macOS
   ls -lh src-tauri/target/release/bundle/dmg/*.dmg
   ls -lh src-tauri/target/release/bundle/macos/*.app

   # Linux
   ls -lh src-tauri/target/release/bundle/deb/*.deb
   ls -lh src-tauri/target/release/bundle/appimage/*.AppImage

   # Rust binary alone
   ls -lh src-tauri/target/release/task-manager
   ```
3. Measure startup time — add timing to your Rust entry point in `src-tauri/src/main.rs`:
   ```rust
   fn main() {
       let start = std::time::Instant::now();

       // Your app builder...
       tauri::Builder::default()
           .setup(move |_app| {
               println!("App started in {:?}", start.elapsed());
               Ok(())
           })
           .run(tauri::generate_context!())
           .expect("error running app");
   }
   ```
4. Record your baseline in a table:
   ```
   | Metric          | Baseline  |
   |-----------------|-----------|
   | .dmg size       | ?? MB     |
   | Binary size     | ?? MB     |
   | Startup time    | ?? ms     |
   | Idle memory     | ?? MB     |
   ```

---

# Task 1: Optimize Bundle Size

### Task
Reduce the size of your Rust binary and final app bundle. Tauri apps are already small compared to Electron, but you can make them even smaller.

Apply these optimizations:
- Configure Cargo release profile for size optimization
- Strip debug symbols
- Enable LTO (Link-Time Optimization)
- Minimize the number of Tauri features/plugins included

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Cargo profile settings go in `src-tauri/Cargo.toml` under `[profile.release]`.
- `opt-level = "s"` optimizes for size; `"z"` optimizes even more aggressively for size.
- `lto = true` enables link-time optimization (slower builds, smaller binaries).
- `strip = true` removes debug symbols from the release binary.
- `codegen-units = 1` allows more aggressive optimizations.

### Solution
1. Update `src-tauri/Cargo.toml` with an optimized release profile:
   ```toml
   [profile.release]
   opt-level = "s"      # Optimize for size ("z" for even smaller)
   lto = true           # Enable Link-Time Optimization
   strip = true         # Strip debug symbols
   codegen-units = 1    # Better optimization, slower compile
   panic = "abort"      # Smaller binary, no unwinding
   ```
2. Audit your Tauri features — only include what you use. In `src-tauri/Cargo.toml`:
   ```toml
   [dependencies]
   tauri = { version = "2", features = [] }  # Start with no optional features
   ```
3. Remove unused plugins. Each plugin adds to binary size. Check `src-tauri/Cargo.toml` for plugins you included for testing but don't need:
   ```bash
   grep "tauri-plugin" src-tauri/Cargo.toml
   ```
4. Rebuild and compare:
   ```bash
   cargo tauri build
   ls -lh src-tauri/target/release/task-manager
   ```
5. Compare with your baseline — typical savings are 20-40% in binary size.

---

# Task 2: Optimize Frontend Loading

### Task
The frontend bundle directly affects startup time — a smaller, faster-loading frontend means a snappier app. Optimize your React frontend for Tauri.

Apply these optimizations:
- Code splitting and lazy loading for routes
- Tree shaking unused imports
- Pre-rendering the initial view (SSG/static HTML)
- Minimizing CSS bundle

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Vite (Tauri's default bundler) already does tree shaking and minification in production.
- Use `React.lazy()` and `Suspense` for route-based code splitting.
- For the fastest initial load, render the initial HTML statically so the webview doesn't show a blank screen.
- Analyze your bundle with `npx vite-bundle-visualizer` to find what's taking up space.

### Solution
1. Analyze your current frontend bundle:
   ```bash
   npx vite-bundle-visualizer
   ```
   This generates an HTML report showing which modules take up the most space.

2. Add code splitting for routes in your React app:
   ```tsx
   import { lazy, Suspense } from 'react';

   // Instead of: import { Settings } from './pages/Settings';
   const Settings = lazy(() => import('./pages/Settings'));
   const TaskDetail = lazy(() => import('./pages/TaskDetail'));

   function App() {
     return (
       <Suspense fallback={<div>Loading...</div>}>
         {/* Your router with lazy-loaded routes */}
       </Suspense>
     );
   }
   ```

3. Optimize Vite config in `vite.config.ts`:
   ```typescript
   import { defineConfig } from 'vite';
   import react from '@vitejs/plugin-react';

   export default defineConfig({
     plugins: [react()],
     build: {
       // Increase chunk size warning limit
       chunkSizeWarningLimit: 600,
       rollupOptions: {
         output: {
           // Manual chunks for vendor splitting
           manualChunks: {
             vendor: ['react', 'react-dom'],
           },
         },
       },
       // Minify with terser for smaller output
       minify: 'terser',
       terserOptions: {
         compress: {
           drop_console: true,  // Remove console.log in production
           drop_debugger: true,
         },
       },
     },
   });
   ```

4. Pre-render a minimal shell in `index.html` to avoid a blank screen:
   ```html
   <div id="root">
     <!-- Inline minimal loading state -->
     <div style="display:flex;align-items:center;justify-content:center;height:100vh;">
       <p>Loading...</p>
     </div>
   </div>
   ```

5. Rebuild and check the frontend bundle size:
   ```bash
   npm run build
   ls -lh dist/assets/
   ```

---

# Task 3: Lazy-Load Webviews and Splash Screens

### Task
For apps with multiple windows, loading all webviews at startup is wasteful. Implement **lazy-loaded webviews** and a **splash screen** to improve perceived startup time.

Create:
- A lightweight splash screen that shows immediately on launch
- The main window that loads in the background
- Hide the splash and show the main window once the frontend is ready

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Create the splash screen window as `visible: true` and the main window as `visible: false` in `tauri.conf.json`.
- Use `WebviewWindow::close()` on the splash screen from Rust once the main window signals it's ready.
- The frontend can signal readiness via a Tauri command or event.

### Solution
1. Configure two windows in `src-tauri/tauri.conf.json`:
   ```json
   {
     "app": {
       "windows": [
         {
           "label": "splash",
           "title": "Loading...",
           "url": "/splash.html",
           "width": 400,
           "height": 300,
           "decorations": false,
           "resizable": false,
           "center": true
         },
         {
           "label": "main",
           "title": "Task Manager",
           "url": "/",
           "width": 1024,
           "height": 768,
           "visible": false
         }
       ]
     }
   }
   ```

2. Create a simple `public/splash.html`:
   ```html
   <!DOCTYPE html>
   <html>
   <head>
     <style>
       body {
         margin: 0; display: flex; align-items: center;
         justify-content: center; height: 100vh;
         background: #1a1a2e; color: white; font-family: system-ui;
       }
       .loader { text-align: center; }
       .spinner {
         width: 40px; height: 40px; border: 3px solid #333;
         border-top-color: #6c63ff; border-radius: 50%;
         animation: spin 0.8s linear infinite; margin: 0 auto 16px;
       }
       @keyframes spin { to { transform: rotate(360deg); } }
     </style>
   </head>
   <body>
     <div class="loader">
       <div class="spinner"></div>
       <p>Loading Task Manager...</p>
     </div>
   </body>
   </html>
   ```

3. Add a Rust command to close the splash and show main window in `src-tauri/src/lib.rs`:
   ```rust
   use tauri::Manager;

   #[tauri::command]
   async fn close_splash(app: tauri::AppHandle) {
       if let Some(splash) = app.get_webview_window("splash") {
           splash.close().unwrap();
       }
       if let Some(main) = app.get_webview_window("main") {
           main.show().unwrap();
       }
   }
   ```

4. Call from your React app once the initial render is complete:
   ```typescript
   import { invoke } from '@tauri-apps/api/core';
   import { useEffect } from 'react';

   function App() {
     useEffect(() => {
       // Signal that the app is ready
       invoke('close_splash');
     }, []);

     return <div>/* Your app */</div>;
   }
   ```

5. Don't forget to add the `close_splash` command to your handler:
   ```rust
   .invoke_handler(tauri::generate_handler![close_splash, /* other commands */])
   ```

---

# Task 4: Profile the Rust Backend

### Task
Identify and fix performance bottlenecks in your Rust backend. Profile your Tauri commands to find slow operations and optimize them.

Profile:
- Command execution time
- Memory allocations in hot paths
- Lock contention on shared state (`Mutex`/`RwLock`)

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `std::time::Instant` for simple timing of specific commands.
- For detailed profiling, use `cargo-flamegraph` to generate flame graphs.
- If you have `Mutex` contention, consider switching to `RwLock` for read-heavy workloads or using `DashMap` for concurrent access.
- Use `tokio::time::Instant` for async commands.

### Solution
1. Add timing instrumentation to your commands using a simple wrapper:
   ```rust
   use std::time::Instant;

   #[tauri::command]
   pub fn list_tasks(state: State<'_, AppState>) -> Vec<Task> {
       let start = Instant::now();
       let result = state.list_tasks();
       let elapsed = start.elapsed();
       if elapsed.as_millis() > 10 {
           eprintln!("SLOW: list_tasks took {:?}", elapsed);
       }
       result
   }
   ```

2. For deep profiling, install and use `cargo-flamegraph`:
   ```bash
   cargo install flamegraph

   # On macOS, you may need to grant permissions for dtrace
   cd src-tauri
   cargo flamegraph --bin task-manager
   ```
   This generates an `flamegraph.svg` showing where CPU time is spent.

3. Optimize lock contention — if `list_tasks` is called frequently, switch from `Mutex` to `RwLock`:
   ```rust
   use std::sync::RwLock;

   pub struct AppState {
       pub tasks: RwLock<Vec<Task>>,
       pub next_id: Mutex<u32>,  // Write-only, Mutex is fine
   }

   impl AppState {
       pub fn list_tasks(&self) -> Vec<Task> {
           // Multiple readers can hold this lock simultaneously
           self.tasks.read().unwrap().clone()
       }

       pub fn add_task(&self, title: String) -> Task {
           let mut tasks = self.tasks.write().unwrap();
           let mut next_id = self.next_id.lock().unwrap();
           let task = Task { id: *next_id, title, done: false };
           *next_id += 1;
           tasks.push(task.clone());
           task
       }
   }
   ```

4. For large datasets, avoid cloning entire vectors — use pagination:
   ```rust
   #[tauri::command]
   pub fn list_tasks_paginated(
       page: u32,
       per_page: u32,
       state: State<'_, AppState>,
   ) -> Vec<Task> {
       let tasks = state.tasks.read().unwrap();
       tasks.iter()
           .skip((page * per_page) as usize)
           .take(per_page as usize)
           .cloned()
           .collect()
   }
   ```

5. Update your baseline table with the optimized measurements and compare:
   ```
   | Metric          | Baseline  | Optimized | Improvement |
   |-----------------|-----------|-----------|-------------|
   | .dmg size       | ?? MB     | ?? MB     | -%          |
   | Binary size     | ?? MB     | ?? MB     | -%          |
   | Startup time    | ?? ms     | ?? ms     | -%          |
   | Idle memory     | ?? MB     | ?? MB     | -%          |
   ```

# Congratulations!
You've optimized your Tauri app for production! You know how to reduce bundle size with Cargo profile tuning, speed up frontend loading with code splitting and pre-rendering, implement splash screens for perceived performance, and profile Rust code to eliminate bottlenecks. Next up: the Production-Ready App capstone project.
