# Phase 8.4: Tauri Internals — WRY & TAO

Explore Tauri's internal architecture by reading source code, understanding WRY (the webview library) and TAO (the window management library), and building a minimal Tauri-like app from the low-level primitives.

---

# Task 0: Understand the Architecture Stack

### Task

Before writing code, map out how Tauri's internal components fit together. Your goal is to understand the dependency chain.

1. Clone the Tauri monorepo:
   ```bash
   git clone --depth 1 https://github.com/tauri-apps/tauri.git tauri-source
   ```
2. Explore the workspace structure. Identify these core crates:
   - `tauri` — the main framework crate
   - `tauri-runtime` — runtime abstraction trait
   - `tauri-runtime-wry` — WRY-based runtime implementation
   - `tauri-utils` — shared utilities
   - `tauri-build` — build-time code generation
   - `tauri-codegen` — procedural macros
3. Read the top-level `Cargo.toml` workspace definition.
4. Draw a dependency diagram: `tauri` -> `tauri-runtime-wry` -> `wry` -> `tao`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The monorepo is at `https://github.com/tauri-apps/tauri`.
- Focus on `crates/` directory for the core crates.
- `wry` and `tao` are separate repos: `tauri-apps/wry` and `tauri-apps/tao`.
- Use `cargo tree` inside any crate to see its dependency graph.

### Solution

1. Clone and explore:
   ```bash
   git clone --depth 1 https://github.com/tauri-apps/tauri.git tauri-source
   ls tauri-source/crates/
   ```
2. Key directories in `tauri-source/crates/`:
   ```
   tauri/              # Main framework: Builder, App, Window, Manager, IPC
   tauri-runtime/      # Runtime trait: defines what a "runtime" must provide
   tauri-runtime-wry/  # Concrete implementation using WRY
   tauri-utils/        # Config parsing, CSP, pattern matching
   tauri-build/        # Build script helpers (context generation)
   tauri-codegen/      # Proc macros: generate_handler, generate_context
   tauri-macros/       # Attribute macros: #[tauri::command]
   ```
3. The dependency chain:
   ```
   Your App
     └── tauri (framework)
           ├── tauri-runtime (trait: Runtime, WebviewDispatch, WindowDispatch)
           ├── tauri-runtime-wry (implements Runtime using WRY)
           │     ├── wry (webview creation & management)
           │     │     └── tao (window creation & event loop)
           │     └── tao (re-exported for window types)
           ├── tauri-utils (config, CSP, patterns)
           ├── tauri-macros (#[command], generate_handler!)
           └── tauri-codegen (context generation)
   ```
4. Run dependency tree on the main crate:
   ```bash
   cd tauri-source/crates/tauri && cargo tree --depth 2
   ```

---

# Task 1: Explore WRY — The Webview Library

### Task

WRY (Web Renderer for You) is the library that creates and manages webviews across platforms. Study how it works.

1. Clone the WRY repository:
   ```bash
   git clone --depth 1 https://github.com/tauri-apps/wry.git wry-source
   ```
2. Read `wry-source/src/lib.rs` — the main entry point.
3. Identify the key types:
   - `WebView` — the core webview struct
   - `WebViewBuilder` — builder pattern for creating webviews
   - `WebViewAttributes` — configuration options
4. Find how WRY handles **IPC** (JavaScript-to-Rust communication) by searching for `ipc_handler`.
5. Find how **custom protocols** are registered by searching for `register_uri_scheme_protocol` or `custom_protocols`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- WRY uses platform-specific backends: WebKit2GTK on Linux, WebKit on macOS, WebView2 on Windows.
- Look for `#[cfg(target_os = "...")]` blocks to see platform differences.
- The `WebViewBuilder` is in `src/lib.rs` — search for `pub struct WebViewBuilder`.
- IPC is implemented via `window.ipc.postMessage()` on the JS side.

### Solution

1. Clone and open:
   ```bash
   git clone --depth 1 https://github.com/tauri-apps/wry.git wry-source
   ```
2. Key sections in `wry-source/src/lib.rs`:
   ```rust
   // The WebViewBuilder collects all configuration:
   pub struct WebViewBuilder<'a> { /* ... */ }

   impl<'a> WebViewBuilder<'a> {
       pub fn new() -> Self { /* ... */ }
       pub fn with_url(self, url: &str) -> Self { /* ... */ }
       pub fn with_html(self, html: &str) -> Self { /* ... */ }
       pub fn with_ipc_handler(self, handler: impl Fn(Request<String>) + 'static) -> Self { /* ... */ }
       pub fn with_custom_protocol(self, name: String, handler: impl Fn(...) + 'static) -> Self { /* ... */ }
       // ...
   }
   ```
3. IPC flow:
   - JS calls `window.ipc.postMessage(JSON.stringify(payload))`
   - WRY's platform backend intercepts this message
   - The message is passed to the `ipc_handler` callback
   - Tauri's `tauri-runtime-wry` processes it and routes to the right command

4. Custom protocol flow:
   - `with_custom_protocol("myscheme", handler)` registers a handler
   - When the webview requests `myscheme://...`, the handler is called
   - The handler returns bytes that the webview renders

5. Platform backends are in:
   ```
   src/webkitgtk/   # Linux (WebKit2GTK)
   src/wkwebview/   # macOS/iOS (WKWebView)
   src/webview2/    # Windows (WebView2)
   src/android/     # Android (WebView)
   ```

---

# Task 2: Explore TAO — The Window Management Library

### Task

TAO (The Abstracted OS) manages windows and event loops. It's a fork of `winit` with added features for Tauri.

1. Clone the TAO repository:
   ```bash
   git clone --depth 1 https://github.com/tauri-apps/tao.git tao-source
   ```
2. Identify the key types:
   - `EventLoop` — the main event loop
   - `Window` / `WindowBuilder` — window creation
   - `Event` — the event enum (window events, device events, etc.)
3. Read how the event loop works by finding `EventLoop::new()` and `event_loop.run()`.
4. Understand what TAO adds over `winit`:
   - System tray support
   - Global shortcuts
   - macOS-specific features (menu bar, etc.)

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- TAO's API is very similar to `winit` — if you know `winit`, TAO will feel familiar.
- Look at `src/event_loop.rs` for the event loop.
- Look at `src/window.rs` for window management.
- The `Event` enum in `src/event.rs` shows all possible events.
- System tray code is in `src/system_tray.rs` or `src/platform_impl/`.

### Solution

1. Clone and explore:
   ```bash
   git clone --depth 1 https://github.com/tauri-apps/tao.git tao-source
   ```
2. Key files:
   ```
   src/event_loop.rs   # EventLoop, EventLoopBuilder, EventLoopProxy
   src/window.rs       # Window, WindowBuilder, WindowAttributes
   src/event.rs        # Event enum: WindowEvent, DeviceEvent, UserEvent, etc.
   src/menu.rs         # Menu, MenuItem, CustomMenuItem
   src/system_tray.rs  # SystemTray, SystemTrayBuilder
   ```
3. The core event loop pattern:
   ```rust
   // This is how TAO's event loop works (simplified from tao source):
   let event_loop = EventLoop::new();
   let window = WindowBuilder::new()
       .with_title("My Window")
       .build(&event_loop)
       .unwrap();

   event_loop.run(move |event, _, control_flow| {
       *control_flow = ControlFlow::Wait;
       match event {
           Event::WindowEvent { event: WindowEvent::CloseRequested, .. } => {
               *control_flow = ControlFlow::Exit;
           }
           Event::WindowEvent { event: WindowEvent::Resized(size), .. } => {
               // Handle resize
           }
           _ => {}
       }
   });
   ```
4. TAO additions over winit:
   - **System tray**: `SystemTrayBuilder::new(icon, menu).build(&event_loop)`
   - **Global shortcuts**: `GlobalShortcutManager` for system-wide hotkeys
   - **Custom menu bar**: `MenuBar`, `CustomMenuItem` with click handlers
   - **macOS specifics**: `ActivationPolicy`, menubar behavior, titlebar customization

---

# Task 3: Build a Minimal App with WRY + TAO Directly

### Task

Build a **minimal desktop app** using WRY and TAO directly — **without Tauri**. This helps you understand what Tauri provides on top of these primitives.

- Create a new Rust project (not a Tauri app).
- Use TAO to create a window with an event loop.
- Use WRY to create a webview inside that window.
- Load a simple HTML page with a button.
- Implement basic IPC: clicking the button sends a message to Rust, which logs it.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Add `wry` and `tao` as dependencies (WRY re-exports TAO types).
- Use `wry::WebViewBuilder::new().with_url("data:text/html,...")` to inline HTML.
- Use `.with_ipc_handler(|request| { ... })` to handle messages from JS.
- In the HTML, use `window.ipc.postMessage("hello")` to send messages.

### Solution

1. Create a new Rust project:
   ```bash
   cargo new minimal-webview-app
   cd minimal-webview-app
   ```
2. Add dependencies in `Cargo.toml`:
   ```toml
   [dependencies]
   wry = "0.48"
   tao = "0.31"
   ```
3. Write `src/main.rs`:
   ```rust
   use tao::{
       event::{Event, WindowEvent},
       event_loop::{ControlFlow, EventLoop},
       window::WindowBuilder,
   };
   use wry::WebViewBuilder;

   fn main() {
       let event_loop = EventLoop::new();

       let window = WindowBuilder::new()
           .with_title("Minimal WRY + TAO App")
           .with_inner_size(tao::dpi::LogicalSize::new(800.0, 600.0))
           .build(&event_loop)
           .unwrap();

       let html = r#"
           <!DOCTYPE html>
           <html>
           <body style="font-family: sans-serif; padding: 20px;">
               <h1>Hello from WRY + TAO!</h1>
               <p>This app uses WRY and TAO directly, without Tauri.</p>
               <button onclick="sendMessage()">Send Message to Rust</button>
               <input id="input" type="text" placeholder="Type something..." />
               <div id="response" style="margin-top: 10px; color: green;"></div>
               <script>
                   let counter = 0;
                   function sendMessage() {
                       const text = document.getElementById('input').value || 'hello';
                       window.ipc.postMessage(JSON.stringify({
                           type: 'greet',
                           payload: text,
                           id: ++counter
                       }));
                   }
               </script>
           </body>
           </html>
       "#;

       let _webview = WebViewBuilder::new()
           .with_html(html)
           .with_ipc_handler(|request| {
               let body = request.body();
               println!("Received from JS: {}", body);
           })
           .build(&window)
           .unwrap();

       event_loop.run(move |event, _, control_flow| {
           *control_flow = ControlFlow::Wait;

           if let Event::WindowEvent {
               event: WindowEvent::CloseRequested,
               ..
           } = event
           {
               *control_flow = ControlFlow::Exit;
           }
       });
   }
   ```
4. Run it:
   ```bash
   cargo run
   ```
5. Click the button — you should see the message printed in your terminal.

---

# Task 4: Add Bidirectional IPC to the Minimal App

### Task

Extend your minimal WRY + TAO app to support **bidirectional communication** — Rust can now send responses back to JavaScript.

- When Rust receives a message from JS, parse it and send a response back.
- Use `webview.evaluate_script()` to execute JavaScript from Rust.
- Implement a simple "echo" protocol: JS sends a message, Rust echoes it back with a timestamp.
- Display the response in the HTML page.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- `WebView::evaluate_script(&self, script: &str)` runs JS in the webview.
- You need a reference to the webview from inside the IPC handler — use `Arc` or the event loop proxy.
- Format a JS call like: `document.getElementById('response').textContent = '...'`.
- Use `std::time::SystemTime` for the timestamp.

### Solution

1. The challenge is that `with_ipc_handler` captures the closure, and you need the webview reference inside it. Use the event loop proxy pattern:

   Update `src/main.rs`:
   ```rust
   use tao::{
       event::{Event, WindowEvent},
       event_loop::{ControlFlow, EventLoop, EventLoopBuilder},
       window::WindowBuilder,
   };
   use wry::WebViewBuilder;

   // Custom event for IPC messages
   enum UserEvent {
       IpcMessage(String),
   }

   fn main() {
       let event_loop: EventLoop<UserEvent> = EventLoopBuilder::with_user_event().build();
       let proxy = event_loop.create_proxy();

       let window = WindowBuilder::new()
           .with_title("Bidirectional IPC Demo")
           .with_inner_size(tao::dpi::LogicalSize::new(800.0, 600.0))
           .build(&event_loop)
           .unwrap();

       let html = r#"
           <!DOCTYPE html>
           <html>
           <body style="font-family: sans-serif; padding: 20px;">
               <h1>Bidirectional IPC</h1>
               <input id="input" type="text" placeholder="Type a message..." />
               <button onclick="sendMessage()">Send to Rust</button>
               <div id="responses" style="margin-top: 16px;"></div>
               <script>
                   function sendMessage() {
                       const text = document.getElementById('input').value;
                       window.ipc.postMessage(text);
                       document.getElementById('input').value = '';
                   }
                   // Called from Rust
                   function onResponse(msg) {
                       const div = document.createElement('div');
                       div.style.padding = '4px 0';
                       div.style.borderBottom = '1px solid #eee';
                       div.textContent = msg;
                       document.getElementById('responses').prepend(div);
                   }
               </script>
           </body>
           </html>
       "#;

       let webview = WebViewBuilder::new()
           .with_html(html)
           .with_ipc_handler(move |request| {
               let body = request.body().to_string();
               let _ = proxy.send_event(UserEvent::IpcMessage(body));
           })
           .build(&window)
           .unwrap();

       event_loop.run(move |event, _, control_flow| {
           *control_flow = ControlFlow::Wait;

           match event {
               Event::WindowEvent {
                   event: WindowEvent::CloseRequested,
                   ..
               } => {
                   *control_flow = ControlFlow::Exit;
               }
               Event::UserEvent(UserEvent::IpcMessage(msg)) => {
                   let timestamp = std::time::SystemTime::now()
                       .duration_since(std::time::UNIX_EPOCH)
                       .unwrap()
                       .as_secs();

                   let response = format!("[{}] Echo: {}", timestamp, msg);
                   let script = format!("onResponse('{}')", response.replace('\'', "\\'"));
                   let _ = webview.evaluate_script(&script);

                   println!("Echoed back: {}", response);
               }
               _ => {}
           }
       });
   }
   ```
2. Run and test — type a message, click Send, and see the echoed response with timestamp appear in the webview.

---

# Task 5: Add a Custom Protocol to the Minimal App

### Task

Add a **custom protocol** to your minimal WRY app — the same mechanism Tauri uses for `tauri://` and `asset://` URLs.

- Register a custom protocol `app` that serves HTML pages from memory.
- Create a mini "router" that serves different content based on the URL path.
- Navigate between pages using links like `app://localhost/home` and `app://localhost/about`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `WebViewBuilder::with_custom_protocol("app", handler)`.
- The handler receives a `Request` and returns a `Response`.
- Parse `request.uri().path()` to determine which page to serve.
- Use `wry::http::Response::builder().header("Content-Type", "text/html").body(...)`.

### Solution

1. Update `src/main.rs` to add the custom protocol:
   ```rust
   use wry::http::Response;

   let webview = WebViewBuilder::new()
       .with_custom_protocol("app".to_string(), |_ctx, request| {
           let path = request.uri().path();

           let html = match path {
               "/" | "/home" => r#"
                   <h1>Home Page</h1>
                   <p>Welcome! This is served via the <code>app://</code> protocol.</p>
                   <a href="app://localhost/about">Go to About</a> |
                   <a href="app://localhost/contact">Go to Contact</a>
               "#,
               "/about" => r#"
                   <h1>About Page</h1>
                   <p>This minimal app demonstrates WRY custom protocols.</p>
                   <a href="app://localhost/home">Back to Home</a>
               "#,
               "/contact" => r#"
                   <h1>Contact Page</h1>
                   <p>Reach us at hello@example.com</p>
                   <a href="app://localhost/home">Back to Home</a>
               "#,
               _ => r#"
                   <h1>404 — Not Found</h1>
                   <a href="app://localhost/home">Back to Home</a>
               "#,
           };

           let body = format!(
               r#"<!DOCTYPE html>
               <html><body style="font-family: sans-serif; padding: 20px;">
               {html}
               </body></html>"#
           );

           Response::builder()
               .header("Content-Type", "text/html")
               .body(body.into_bytes().into())
               .unwrap()
       })
       .with_url("app://localhost/home") // Start at the home page
       .with_ipc_handler(move |request| {
           let body = request.body().to_string();
           let _ = proxy.send_event(UserEvent::IpcMessage(body));
       })
       .build(&window)
       .unwrap();
   ```
2. Run it — you now have a multi-page app served entirely through a custom protocol, with no web server.

---

# Task 6: Compare Your Minimal App to Tauri

### Task

Now that you've built a minimal app with WRY + TAO, understand what **Tauri adds on top**. Read specific Tauri source code to appreciate the framework's value.

1. Open `tauri-source/crates/tauri/src/ipc/` and read how Tauri handles IPC:
   - Command routing (`invoke_handler`)
   - Argument deserialization
   - Error handling
   - Async command support
2. Open `tauri-source/crates/tauri/src/app.rs` and read how `Builder` orchestrates everything.
3. Open `tauri-source/crates/tauri-runtime-wry/src/lib.rs` and see how it bridges `tauri-runtime` traits to WRY.
4. Write down the key things Tauri provides that your minimal app lacks.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Focus on `crates/tauri/src/ipc/` for the command system.
- The `InvokeResolver` and `InvokeHandler` types show how commands are dispatched.
- In `app.rs`, look at `Builder::build()` to see everything that's wired together.
- Think about: plugin system, state management, permissions, multi-window, events, config.

### Solution

Read through these files and note the key abstractions:

1. **IPC System** (`crates/tauri/src/ipc/`):
   ```
   Your minimal app:  Raw string messages, manual parsing
   Tauri adds:        Typed commands with #[tauri::command]
                      Automatic serde serialization/deserialization
                      Result<T, E> error handling
                      Async command support
                      Command routing by name (invoke_handler)
                      Permission checking before execution
   ```

2. **App Builder** (`crates/tauri/src/app.rs`):
   ```
   Your minimal app:  Manual window + webview + event loop setup
   Tauri adds:        Declarative Builder pattern
                      Plugin registration and lifecycle
                      State management (tauri::State<T>)
                      Setup hooks
                      Multi-window management
                      Event system (emit/listen)
                      Config-driven (tauri.conf.json)
   ```

3. **Runtime Bridge** (`crates/tauri-runtime-wry/src/lib.rs`):
   ```
   Your minimal app:  Direct WRY usage
   Tauri adds:        Runtime trait abstraction
                      Could swap WRY for another backend
                      Window dispatch (thread-safe window operations)
                      Webview dispatch (thread-safe webview operations)
                      Menu handling
                      System tray management
   ```

4. **What Tauri provides that the minimal app lacks:**

   | Feature | Minimal WRY+TAO | Tauri |
   |---------|----------------|-------|
   | IPC | Raw strings | Typed, routed commands |
   | State | Manual globals | `tauri::State<T>` with DI |
   | Plugins | None | Full plugin system |
   | Security | None | Permissions, CSP, scopes |
   | Config | Hardcoded | `tauri.conf.json` |
   | Multi-window | Manual | Managed with labels |
   | Events | Manual | Typed emit/listen |
   | Build/Bundle | `cargo build` | `tauri build` with signing, updater |
   | Mobile | Desktop only | iOS + Android support |

---

# Task 7: Contribute Back — Fix or Improve Something

### Task

As a final expert exercise, find something small to improve in the Tauri ecosystem and prepare a contribution.

1. Browse open issues on [tauri-apps/tauri](https://github.com/tauri-apps/tauri/issues) labeled `good first issue` or `help wanted`.
2. Alternatively, while reading the source code, identify:
   - A missing or unclear doc comment
   - A small code improvement (unused import, clearer variable name)
   - A test that could be added
3. Fork the repo, make your change on a branch, and prepare a pull request.
4. Even if you don't submit the PR, go through the process of:
   - Running the existing test suite
   - Verifying your change compiles
   - Writing a clear commit message

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Start small: documentation improvements are the easiest first contribution.
- Run tests with `cargo test` in the specific crate you're modifying.
- Read `CONTRIBUTING.md` in the Tauri repo for guidelines.
- Check `cargo clippy` passes on your changes.

### Solution

1. Fork and clone:
   ```bash
   gh repo fork tauri-apps/tauri --clone
   cd tauri
   git checkout -b my-improvement
   ```
2. Example: improve a doc comment in `crates/tauri/src/app.rs`:
   ```rust
   // Before:
   /// Builds the app.
   pub fn build(self) -> Result<App<R>> {

   // After:
   /// Builds and finalizes the Tauri application.
   ///
   /// This consumes the builder, initializes all registered plugins,
   /// sets up the IPC handler, and creates the initial window(s)
   /// as defined in `tauri.conf.json`.
   pub fn build(self) -> Result<App<R>> {
   ```
3. Verify:
   ```bash
   cd crates/tauri
   cargo clippy
   cargo test
   ```
4. Commit and push:
   ```bash
   git add -A
   git commit -m "docs(tauri): improve Builder::build doc comment"
   git push origin my-improvement
   ```
5. Create PR via GitHub (or `gh pr create`).

---

# Congratulations!

You've completed Phase 8.4 and the entire Phase 8: Expert Topics! You now understand:

- **Tauri's architecture stack**: `tauri` -> `tauri-runtime-wry` -> `wry` -> `tao`
- **WRY internals**: webview creation, IPC mechanism, custom protocols, platform backends
- **TAO internals**: window management, event loops, system tray, global shortcuts
- **Building from primitives**: creating a webview app without Tauri to appreciate the framework
- **Bidirectional IPC** at the lowest level
- **What Tauri provides** on top of WRY + TAO (and why it matters)
- **Contributing** to the Tauri open-source ecosystem

You are now a Tauri expert. You understand not just how to use Tauri, but how it works internally — from the event loop to the IPC bridge to the platform-specific webview backends.
