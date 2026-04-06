# Phase 1: Foundations — Hello Tauri

Build your first Tauri 2 desktop app with React + TypeScript, learning the core architecture, IPC commands, project structure, permissions, and configuration.

---

# Task 0: Setup & Prerequisites

### Task

Before building anything, you need the Tauri development environment ready. Install the following:

1. Ensure you have **Rust** installed (you already do) and it's up to date:
   ```bash
   rustup update
   ```
2. Install **Node.js** (v18+) if you don't have it.
3. Install the **Tauri CLI** globally:
   ```bash
   cargo install create-tauri-app
   ```
4. Verify everything is ready:
   ```bash
   cargo tauri --version
   ```

On macOS, you also need **Xcode Command Line Tools** (`xcode-select --install`).

Read the official prerequisites: https://v2.tauri.app/start/prerequisites/

### Hint

- `create-tauri-app` is the scaffolding tool. The actual CLI (`tauri-cli`) gets added as a cargo dependency in your project.
- If `cargo tauri` doesn't work yet, don't worry — it becomes available after scaffolding your first project.

### Solution

1. Update Rust:
   ```bash
   rustup update
   ```
2. Install the scaffolding tool:
   ```bash
   cargo install create-tauri-app
   ```
3. Verify Node.js:
   ```bash
   node --version   # Should be v18+
   npm --version
   ```
4. On macOS, ensure Xcode tools are installed:
   ```bash
   xcode-select --install
   ```

You're now ready to scaffold your first Tauri app.

---

# Task 1: Scaffold a Tauri + React + TypeScript App

### Task

Create a new Tauri 2 project using the scaffolding tool. Your project should use:

- **React** as the frontend framework
- **TypeScript** as the language
- **npm** as the package manager

Run the scaffolding command and name your project `hello-tauri`. After scaffolding, install dependencies and do a quick dev run to confirm everything works.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `cargo create-tauri-app` and follow the interactive prompts.
- Choose the **React** template with **TypeScript**.
- After scaffolding, `cd` into the project, run `npm install`, then `npm run tauri dev`.

### Solution

1. Run the scaffolding tool:
   ```bash
   cargo create-tauri-app hello-tauri
   ```
2. When prompted, select:
   - Package manager: **npm**
   - UI template: **React**
   - Language: **TypeScript**
3. Navigate into the project and install dependencies:
   ```bash
   cd hello-tauri
   npm install
   ```
4. Start the development server:
   ```bash
   npm run tauri dev
   ```
5. A native desktop window should open displaying the default Tauri + React welcome page. The Rust backend compiles on first run (this takes a minute).

---

# Task 2: Explore the Project Structure

### Task

Before writing any code, understand what was generated. Open the `hello-tauri` project and examine its structure. Identify and understand the purpose of each key file/folder listed below:

- `src/` — the React frontend code
- `src-tauri/src/main.rs` (or `lib.rs`) — the Rust entry point
- `src-tauri/tauri.conf.json` — app configuration
- `src-tauri/capabilities/` — permission definitions
- `src-tauri/Cargo.toml` — Rust dependencies

Your task: Open each of these files and write down (mentally or in notes) what each one does. Pay special attention to:

- How `main.rs` / `lib.rs` sets up the Tauri application
- What sections exist in `tauri.conf.json`
- What the default capability file permits

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The Rust entry point calls `tauri::Builder` to configure and run the app.
- `tauri.conf.json` has sections for `app` (windows), `build` (dev/build commands), `bundle` (packaging), and `identifier`.
- The `capabilities/` folder contains JSON files that define what the frontend is allowed to do.

### Solution

1. Open `src-tauri/src/lib.rs` (Tauri 2 uses `lib.rs` by default). You'll see:
   ```rust
   #[tauri::command]
   fn greet(name: &str) -> String {
       format!("Hello, {}! You've been greeted from Rust!", name)
   }

   #[cfg_attr(mobile, tauri::mobile_entry_point)]
   pub fn run() {
       tauri::Builder::default()
           .plugin(tauri_plugin_opener::init())
           .invoke_handler(tauri::generate_handler![greet])
           .run(tauri::generate_context!())
           .expect("error while running tauri application");
   }
   ```
   - `#[tauri::command]` marks a function as callable from the frontend.
   - `invoke_handler` registers commands so the frontend can invoke them.
   - `tauri::generate_context!()` reads `tauri.conf.json` at compile time.

2. Open `src-tauri/tauri.conf.json`. Key sections:
   - **`productName`** / **`identifier`** — app name and unique bundle ID
   - **`build`** — `devUrl` (frontend dev server) and `frontendDist` (production build output)
   - **`app.windows`** — default window configuration (title, size)
   - **`bundle`** — packaging settings for each platform

3. Open `src-tauri/capabilities/default.json`. It defines what the default window is **permitted** to do — this is Tauri's security model in action. By default it includes core permissions and any plugin permissions.

4. Open `src-tauri/Cargo.toml`. Note the `tauri` and `tauri-build` dependencies, plus any plugins like `tauri-plugin-opener`.

---

# Task 3: Understand the Core-Shell Architecture

### Task

Tauri uses a **Core-Shell architecture**. Before going further, make sure you understand these concepts:

- **Core** (Rust backend): runs natively, has full OS access, handles business logic
- **Shell** (Web frontend): runs in a webview, handles UI, communicates with Core via **IPC**
- **IPC Bridge**: the mechanism connecting frontend and backend — primarily through **commands** (frontend calls Rust) and **events** (bidirectional messaging)

Your task: Look at the scaffolded app's frontend code in `src/App.tsx`. Find where it calls the Rust `greet` command. Trace the full request flow:

1. Frontend calls `invoke("greet", { name: "..." })`
2. Tauri's IPC layer routes it to the Rust function tagged `#[tauri::command]`
3. Rust function returns a value
4. Frontend receives the response as a Promise

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- In `src/App.tsx`, look for an `import` from `@tauri-apps/api/core`.
- The `invoke` function is the primary way to call Rust commands from JavaScript.
- The first argument to `invoke` is the command name (matching the Rust function name), and the second is an object of arguments.

### Solution

1. Open `src/App.tsx`. Find the import:
   ```typescript
   import { invoke } from "@tauri-apps/api/core";
   ```
2. Find the function that calls the backend:
   ```typescript
   async function greet() {
     setGreetMsg(await invoke("greet", { name }));
   }
   ```
3. This maps to the Rust side in `src-tauri/src/lib.rs`:
   ```rust
   #[tauri::command]
   fn greet(name: &str) -> String {
       format!("Hello, {}! You've been greeted from Rust!", name)
   }
   ```
4. The flow:
   - **Frontend**: `invoke("greet", { name: "World" })` sends a JSON-serialized IPC message
   - **Tauri IPC**: deserializes arguments, finds the matching `#[tauri::command]` function
   - **Rust**: `greet("World")` runs and returns `"Hello, World! You've been greeted from Rust!"`
   - **Frontend**: the Promise resolves with the returned string

Key takeaway: `invoke` is your primary frontend-to-backend bridge. Arguments and return values are automatically serialized/deserialized via **serde**.

---

# Task 4: Create Your Own Command

### Task

Now it's your turn. Create a new Rust command called `calculate` that takes two numbers and an operation string, then returns the result. Requirements:

- Accept parameters: `a: f64`, `b: f64`, `operation: &str`
- Support operations: `"add"`, `"subtract"`, `"multiply"`, `"divide"`
- Return a `String` with the result (e.g., `"Result: 15"`)
- Handle division by zero gracefully
- Register the command in the Tauri builder

Then call this command from the frontend:
- Add a simple form in `src/App.tsx` with two number inputs, an operation selector, and a button
- Display the result returned from Rust

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Define the function with `#[tauri::command]` in `lib.rs`.
- Use a `match` expression on the operation string.
- Add the command to `tauri::generate_handler![greet, calculate]`.
- On the frontend, call `invoke("calculate", { a: 10, b: 5, operation: "add" })`.

### Solution

1. Open `src-tauri/src/lib.rs`. Add a new command below `greet`:
   ```rust
   #[tauri::command]
   fn calculate(a: f64, b: f64, operation: &str) -> String {
       let result = match operation {
           "add" => a + b,
           "subtract" => a - b,
           "multiply" => a * b,
           "divide" => {
               if b == 0.0 {
                   return "Error: Division by zero".to_string();
               }
               a / b
           }
           _ => return format!("Error: Unknown operation '{}'", operation),
       };
       format!("Result: {}", result)
   }
   ```

2. Register it in the builder by updating the `invoke_handler` line:
   ```rust
   .invoke_handler(tauri::generate_handler![greet, calculate])
   ```

3. Open `src/App.tsx`. Add state variables and the invoke call. Below the existing greet section, add:
   ```typescript
   const [a, setA] = useState("");
   const [b, setB] = useState("");
   const [operation, setOperation] = useState("add");
   const [calcResult, setCalcResult] = useState("");

   async function calculate() {
     const result = await invoke("calculate", {
       a: parseFloat(a),
       b: parseFloat(b),
       operation,
     });
     setCalcResult(result as string);
   }
   ```

4. Add the JSX for the calculator form (below the greet form):
   ```tsx
   <div>
     <input type="number" value={a} onChange={(e) => setA(e.target.value)} placeholder="A" />
     <select value={operation} onChange={(e) => setOperation(e.target.value)}>
       <option value="add">Add</option>
       <option value="subtract">Subtract</option>
       <option value="multiply">Multiply</option>
       <option value="divide">Divide</option>
     </select>
     <input type="number" value={b} onChange={(e) => setB(e.target.value)} placeholder="B" />
     <button onClick={calculate}>Calculate</button>
     <p>{calcResult}</p>
   </div>
   ```

5. Run `npm run tauri dev` and test the calculator.

---

# Task 5: Handle Errors with Result Types

### Task

Returning plain strings for errors isn't ideal. Tauri commands can return `Result<T, E>` to properly signal errors to the frontend. Your task:

- Refactor `calculate` to return `Result<f64, String>` instead of `String`
- Return `Ok(result)` for successful calculations
- Return `Err(message)` for division by zero and unknown operations
- Update the frontend to handle both success and error cases using `.catch()`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Change the return type to `Result<f64, String>`.
- Tauri automatically serializes `Ok(value)` as the resolved value and `Err(message)` as a rejected Promise.
- On the frontend, use `invoke(...).then(...).catch(...)` or `try/catch` with `await`.

### Solution

1. Open `src-tauri/src/lib.rs`. Refactor the `calculate` command:
   ```rust
   #[tauri::command]
   fn calculate(a: f64, b: f64, operation: &str) -> Result<f64, String> {
       match operation {
           "add" => Ok(a + b),
           "subtract" => Ok(a - b),
           "multiply" => Ok(a * b),
           "divide" => {
               if b == 0.0 {
                   Err("Division by zero".to_string())
               } else {
                   Ok(a / b)
               }
           }
           _ => Err(format!("Unknown operation '{}'", operation)),
       }
   }
   ```

2. Open `src/App.tsx`. Update the `calculate` function to handle errors:
   ```typescript
   async function calculate() {
     try {
       const result = await invoke<number>("calculate", {
         a: parseFloat(a),
         b: parseFloat(b),
         operation,
       });
       setCalcResult(`Result: ${result}`);
     } catch (error) {
       setCalcResult(`Error: ${error}`);
     }
   }
   ```

   Note the generic `invoke<number>` — this tells TypeScript the expected return type.

3. Run the app and test division by zero. You should see the error message displayed instead of a crash.

Key takeaway: Always use `Result<T, String>` (or a custom error type) for commands that can fail. Tauri maps `Ok` to a resolved Promise and `Err` to a rejected one.

---

# Task 6: Configure the Window & App Metadata

### Task

Customize your app by editing `src-tauri/tauri.conf.json`. Make the following changes:

- Set `productName` to `"Hello Tauri Calculator"`
- Set `identifier` to a reverse-domain format (e.g., `"com.yourname.hello-tauri"`)
- Change the default window:
  - **title**: `"My First Tauri App"`
  - **width**: `900`
  - **height**: `700`
  - **resizable**: `true`
  - **center**: `true` (window opens centered on screen)

After saving, restart `npm run tauri dev` and verify the window reflects your changes.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Window configuration lives under `app.windows[0]` in `tauri.conf.json`.
- The `center` property is a boolean.
- You must restart the dev server for config changes to take effect (Rust recompiles).

### Solution

1. Open `src-tauri/tauri.conf.json`.

2. Update the top-level fields:
   ```json
   "productName": "Hello Tauri Calculator",
   "identifier": "com.yourname.hello-tauri",
   ```

3. Update the `app.windows` array:
   ```json
   "app": {
     "windows": [
       {
         "title": "My First Tauri App",
         "width": 900,
         "height": 700,
         "resizable": true,
         "center": true
       }
     ]
   }
   ```

4. Save and restart:
   ```bash
   npm run tauri dev
   ```

5. The window should now open centered, at 900x700, with the title "My First Tauri App".

---

# Task 7: Explore Capabilities & Permissions

### Task

Tauri 2's **security model** is built on three concepts:

- **Permissions**: on/off toggles for specific commands or plugin features
- **Scopes**: parameter-level restrictions (e.g., only allow reading from certain directories)
- **Capabilities**: bundles of permissions assigned to specific windows

Your task:

1. Open `src-tauri/capabilities/default.json` and examine its structure
2. Note which permissions are currently granted
3. Try removing the `"core:default"` permission, save, and rebuild — observe what breaks
4. Restore it and add a comment in your notes about why capabilities matter

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The capability file is a JSON object with `identifier`, `windows`, and `permissions` fields.
- `"core:default"` grants basic permissions needed for `invoke` to work at all.
- Plugin permissions follow the pattern `"plugin-name:default"` or `"plugin-name:allow-command"`.

### Solution

1. Open `src-tauri/capabilities/default.json`. It looks something like:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "default",
     "description": "Capability for the main window",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "opener:default"
     ]
   }
   ```

2. Key fields:
   - **`identifier`**: unique name for this capability
   - **`windows`**: which windows this capability applies to (here, `"main"`)
   - **`permissions`**: list of granted permissions

3. If you remove `"core:default"`, the `invoke` IPC bridge won't have permission to call commands — your `greet` and `calculate` commands will fail with a permission error in the frontend console.

4. Restore `"core:default"` and save.

Key takeaway: Tauri 2 is **secure by default**. Every command and plugin feature requires an explicit permission grant. This prevents accidental exposure of powerful OS APIs to the webview.

---

# Task 8: Build for Production

### Task

You've been running in dev mode. Now build a production binary:

1. Run the Tauri build command
2. Find the generated binary/app bundle in the output directory
3. Launch the built application directly (not through `npm run tauri dev`)
4. Note the difference in bundle size and startup speed compared to dev mode

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `npm run tauri build` to create a production build.
- The output goes to `src-tauri/target/release/bundle/`.
- On macOS, you'll find a `.app` bundle and a `.dmg` installer.

### Solution

1. Run the production build:
   ```bash
   npm run tauri build
   ```
   This compiles the React frontend in production mode and the Rust backend in release mode.

2. Find your built app:
   - **macOS**: `src-tauri/target/release/bundle/macos/Hello Tauri Calculator.app`
   - **macOS DMG**: `src-tauri/target/release/bundle/dmg/Hello Tauri Calculator_0.1.0_aarch64.dmg`
   - **Windows**: `src-tauri/target/release/bundle/msi/` or `nsis/`
   - **Linux**: `src-tauri/target/release/bundle/deb/` or `appimage/`

3. Launch the app directly:
   ```bash
   open "src-tauri/target/release/bundle/macos/Hello Tauri Calculator.app"
   ```

4. Notice:
   - The app starts **instantly** (no dev server needed — frontend is embedded in the binary)
   - The bundle size is **small** (typically 5-15 MB) compared to Electron apps
   - This is because Tauri uses the **system webview** instead of bundling Chromium

---

# Task 9: Phase Summary — Full Code Review

### Task

You've completed Phase 1! Review the complete files below to verify your project matches. This is your checkpoint before moving to Phase 2.

### Solution

**`src-tauri/src/lib.rs`**:
```rust
#[tauri::command]
fn greet(name: &str) -> String {
    format!("Hello, {}! You've been greeted from Rust!", name)
}

#[tauri::command]
fn calculate(a: f64, b: f64, operation: &str) -> Result<f64, String> {
    match operation {
        "add" => Ok(a + b),
        "subtract" => Ok(a - b),
        "multiply" => Ok(a * b),
        "divide" => {
            if b == 0.0 {
                Err("Division by zero".to_string())
            } else {
                Ok(a / b)
            }
        }
        _ => Err(format!("Unknown operation '{}'", operation)),
    }
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_opener::init())
        .invoke_handler(tauri::generate_handler![greet, calculate])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src-tauri/tauri.conf.json`** (key sections):
```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "Hello Tauri Calculator",
  "identifier": "com.yourname.hello-tauri",
  "build": {
    "devUrl": "http://localhost:1420",
    "frontendDist": "../dist"
  },
  "app": {
    "windows": [
      {
        "title": "My First Tauri App",
        "width": 900,
        "height": 700,
        "resizable": true,
        "center": true
      }
    ]
  }
}
```

**`src/App.tsx`** (complete):
```tsx
import { useState } from "react";
import { invoke } from "@tauri-apps/api/core";
import "./App.css";

function App() {
  // Greet state
  const [name, setName] = useState("");
  const [greetMsg, setGreetMsg] = useState("");

  // Calculator state
  const [a, setA] = useState("");
  const [b, setB] = useState("");
  const [operation, setOperation] = useState("add");
  const [calcResult, setCalcResult] = useState("");

  async function greet() {
    setGreetMsg(await invoke("greet", { name }));
  }

  async function calculate() {
    try {
      const result = await invoke<number>("calculate", {
        a: parseFloat(a),
        b: parseFloat(b),
        operation,
      });
      setCalcResult(`Result: ${result}`);
    } catch (error) {
      setCalcResult(`Error: ${error}`);
    }
  }

  return (
    <main className="container">
      <h1>Hello Tauri!</h1>

      <div>
        <input
          onChange={(e) => setName(e.currentTarget.value)}
          placeholder="Enter a name..."
        />
        <button onClick={greet}>Greet</button>
        <p>{greetMsg}</p>
      </div>

      <h2>Calculator</h2>
      <div>
        <input
          type="number"
          value={a}
          onChange={(e) => setA(e.target.value)}
          placeholder="A"
        />
        <select value={operation} onChange={(e) => setOperation(e.target.value)}>
          <option value="add">Add</option>
          <option value="subtract">Subtract</option>
          <option value="multiply">Multiply</option>
          <option value="divide">Divide</option>
        </select>
        <input
          type="number"
          value={b}
          onChange={(e) => setB(e.target.value)}
          placeholder="B"
        />
        <button onClick={calculate}>Calculate</button>
        <p>{calcResult}</p>
      </div>
    </main>
  );
}

export default App;
```

**`src-tauri/capabilities/default.json`**:
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "Capability for the main window",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "opener:default"
  ]
}
```

---

# Congratulations!

You've completed **Phase 1: Foundations**! Here's what you learned:

- **Tauri's Core-Shell architecture** — Rust backend + Web frontend connected via IPC
- **Scaffolding** a Tauri 2 + React + TypeScript project
- **Project structure** — `src-tauri/`, `tauri.conf.json`, capabilities, Cargo.toml
- **Commands** — defining `#[tauri::command]` functions and calling them with `invoke()`
- **Error handling** — using `Result<T, String>` in commands
- **Configuration** — customizing windows, app metadata in `tauri.conf.json`
- **Security model** — permissions, scopes, and capabilities
- **Building** — production builds and app bundles

Next up: **Phase 2 — Core APIs & Communication** (Commands, Events, State Management, and a Notes App project).
