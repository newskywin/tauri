# Tauri Learning Plan: Beginner to Expert

## Context
You already have strong Rust and React/Next.js skills. This plan focuses purely on Tauri-specific knowledge, leveraging your existing strengths. The current stable version is **Tauri 2.x** (latest: v2.10.3). All projects will use Tauri 2 + React (TypeScript).

---

## Phase 1: Foundations (Week 1-2)

### 1.1 Core Concepts & Setup
- Install Tauri CLI and prerequisites (`cargo install create-tauri-app`)
- Understand Tauri's **Core-Shell architecture**: Rust backend (core) + Web frontend (shell)
- Learn the IPC bridge: how frontend talks to backend via **commands** and **events**
- Understand the **security model**: permissions, scopes, capabilities
- Read: [Tauri Architecture](https://v2.tauri.app/concept/architecture/), [What is Tauri](https://v2.tauri.app/start/)

### 1.2 Project: Hello Tauri
- Scaffold a Tauri + React + TypeScript app
- Create a simple Rust command that the frontend calls (e.g., greet with name)
- Explore the generated project structure: `src-tauri/`, `tauri.conf.json`, `Cargo.toml`
- Learn `tauri.conf.json` configuration (window settings, app metadata, bundle config)
- Build and run on desktop

### 1.3 Key Files to Understand
- `src-tauri/src/main.rs` or `lib.rs` - Rust entry point
- `src-tauri/tauri.conf.json` - app configuration
- `src-tauri/capabilities/` - permission definitions
- `src-tauri/Cargo.toml` - Rust dependencies

---

## Phase 2: Core APIs & Communication (Week 3-4)

### 2.1 Commands (Frontend -> Backend)
- Define Rust commands with `#[tauri::command]`
- Pass arguments and return values (serialization with serde)
- Handle errors in commands (Result types, custom error types)
- Async commands
- Register commands with `.invoke_handler(tauri::generate_handler![...])`

### 2.2 Events (Bidirectional Communication)
- Frontend-to-backend events (`emit`, `listen`)
- Backend-to-frontend events (`app.emit()`, `window.emit()`)
- Global vs window-specific events
- Event payloads and typing

### 2.3 State Management
- `tauri::State<T>` for sharing state across commands
- Managing state with `Mutex`/`RwLock` for thread safety
- When to use Tauri state vs frontend state (React)

### 2.4 Project: Notes App
- CRUD operations via Tauri commands
- File system access using `tauri-plugin-fs`
- State management for in-memory data
- Event-driven UI updates from backend

---

## Phase 3: Plugin System (Week 5-6)

### 3.1 Using Official Plugins
Tauri 2 moved most APIs to plugins. Learn the key ones:
- **fs** - File system access
- **dialog** - Native file/folder dialogs
- **shell** - Run external commands
- **store** - Persistent key-value storage
- **notification** - System notifications
- **updater** - Auto-updates
- **sql** - SQLite/MySQL/PostgreSQL via plugin
- **http** - HTTP client
- **clipboard** - Clipboard access
- **window-state** - Save/restore window position and size
- Read: [Official Plugins](https://v2.tauri.app/plugin/)

### 3.2 Access Control System
- Permissions: on/off toggles for Tauri commands
- Scopes: parameter validation (e.g., restrict file access to certain directories)
- Capabilities: attach permissions and scopes to specific windows/webviews
- Writing capability files in `src-tauri/capabilities/`

### 3.3 Project: File Manager
- Browse directories with `tauri-plugin-fs`
- Open files with native dialogs (`tauri-plugin-dialog`)
- Copy file paths to clipboard (`tauri-plugin-clipboard`)
- Persist preferences with `tauri-plugin-store`
- Implement proper permission scoping

---

## Phase 4: Writing Custom Plugins (Week 7-8)

### 4.1 Plugin Architecture
- Plugin structure: Rust backend + JS API + permissions
- The `Builder` pattern for plugins
- Plugin lifecycle hooks (`setup`, `on_event`, etc.)
- Read: [Plugin Development](https://v2.tauri.app/develop/plugins/)

### 4.2 Building a Plugin
- Create a plugin with `tauri plugin init`
- Define commands, state, and events within a plugin
- Expose a JavaScript API (`guest-js/`)
- Define default permissions for your plugin

### 4.3 Project: Custom Plugin
- Build a reusable plugin (e.g., system-info plugin that exposes CPU/memory/disk info)
- Package it as a separate crate
- Publish to crates.io (optional)

---

## Phase 5: Advanced Patterns (Week 9-10)

### 5.1 Multi-Window & WebView
- Creating and managing multiple windows
- Window-specific events and communication
- Webview management
- Splashscreen patterns

### 5.2 System Tray
- Creating system tray with menu
- Tray events and click handlers
- Showing/hiding windows from tray

### 5.3 Menus
- Application menus (macOS menu bar, Windows/Linux top menu)
- Context menus
- Dynamic menu updates

### 5.4 Advanced IPC Patterns
- Streaming data from Rust to frontend (channels)
- Long-running background tasks
- Progress reporting

### 5.5 Project: System Monitor Dashboard
- System tray app with multi-window support
- Real-time CPU/memory charts (streaming data from Rust)
- Custom menus and context menus
- Background monitoring with notifications

---

## Phase 6: Mobile Development (Week 11-12)

### 6.1 Mobile Setup
- iOS setup (Xcode, simulators)
- Android setup (Android Studio, SDK)
- `tauri android init` / `tauri ios init`

### 6.2 Mobile-Specific APIs
- Swift bindings for iOS plugins
- Kotlin bindings for Android plugins
- Platform-specific code with `#[cfg(target_os = "...")]`
- Responsive UI considerations

### 6.3 Project: Cross-Platform Todo App
- Single codebase running on macOS, Windows, Linux, iOS, Android
- SQLite storage via `tauri-plugin-sql`
- Platform-adaptive UI
- Build and test on simulator/device

---

## Phase 7: Testing, Security & Production (Week 13-14)

### 7.1 Testing
- Unit testing Rust commands
- Integration testing with `tauri-driver` (WebDriver)
- Mocking Tauri APIs in frontend tests
- End-to-end testing strategies

### 7.2 Security Deep Dive
- Content Security Policy (CSP) configuration
- IPC security: why permissions matter
- Scope restrictions for file/network access
- Handling sensitive data (keychain integration)
- Audit your app's attack surface

### 7.3 Building & Distribution
- `tauri build` for all platforms
- Code signing (macOS notarization, Windows signing)
- Auto-updates with `tauri-plugin-updater`
- CI/CD with GitHub Actions (build for all platforms)
- App Store distribution (macOS, iOS, Android)

### 7.4 Performance
- Bundle size optimization
- Frontend framework SSG for faster initial load
- Lazy loading webviews
- Profiling Rust backend

### 7.5 Project: Production-Ready App
- Pick a real-world app idea and build it end-to-end
- Implement auto-updates
- Set up CI/CD pipeline
- Code signing and distribution
- Write tests (unit + integration + e2e)

---

## Phase 8: Expert Topics (Week 15+)

### 8.1 Embedding & Custom Protocols
- Custom URI schemes (`tauri://`, `asset://`)
- Embedding binary resources
- Custom protocol handlers for serving local content

### 8.2 Deep OS Integration
- Native drag and drop
- Deep links / URL schemes
- Global shortcuts
- Accessibility

### 8.3 Advanced Plugin Patterns
- Plugins with platform-specific code (Swift/Kotlin)
- Plugin composition and dependencies
- Contributing to official Tauri plugins

### 8.4 Tauri Internals
- Read Tauri source code on GitHub
- Understand WRY (webview library) and TAO (window management)
- Contribute to the Tauri ecosystem
- Explore: [tauri-apps/tauri](https://github.com/tauri-apps/tauri), [awesome-tauri](https://github.com/tauri-apps/awesome-tauri)

---

## Key Resources

| Resource | URL |
|----------|-----|
| Official Docs | https://v2.tauri.app/ |
| Learn Section | https://v2.tauri.app/learn/ |
| Plugin Docs | https://v2.tauri.app/plugin/ |
| Architecture | https://v2.tauri.app/concept/architecture/ |
| Plugin Development | https://v2.tauri.app/develop/plugins/ |
| GitHub | https://github.com/tauri-apps/tauri |
| Awesome Tauri | https://github.com/tauri-apps/awesome-tauri |
| Tauri Tutorials | https://tauritutorials.com/ |
| Releases | https://v2.tauri.app/release/ |

---

## Learning Principles

1. **Build projects at every phase** - theory without practice won't stick
2. **Leverage your Rust knowledge** - Tauri's backend is pure Rust, you have a head start
3. **Leverage your React knowledge** - the frontend is just a React app, focus on the Tauri bridge
4. **Read Tauri source code** - it's well-written Rust, and understanding internals makes you an expert
5. **Start desktop, then go mobile** - desktop is more mature and simpler to debug
6. **Security first** - Tauri's permission model is a key differentiator, understand it deeply
