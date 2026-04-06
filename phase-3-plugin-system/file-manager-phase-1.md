Build a desktop File Manager using Tauri 2 plugins. In Phase 1, you'll learn the official plugin system, install and use core plugins (`fs`, `dialog`, `clipboard-manager`, `store`), and master Tauri's access control model (permissions, scopes, capabilities).

# Task 0: Project Setup

### Task

Scaffold a new Tauri 2 + React + TypeScript project that will become your File Manager app.

1. Create the project using `create-tauri-app`:
   ```bash
   cargo create-tauri-app file-manager --template react-ts
   ```
2. Navigate into the project and install dependencies:
   ```bash
   cd file-manager
   npm install
   ```
3. Verify it runs with `cargo tauri dev`.
4. Open the project and familiarize yourself with the structure — especially `src-tauri/`, `src-tauri/capabilities/`, and `src-tauri/tauri.conf.json`.

### Hint

- `create-tauri-app` scaffolds everything — Rust backend, React frontend, and config files.
- The `capabilities/` folder defines what your app is allowed to do. You'll modify this heavily in later tasks.
- Run `cargo tauri dev` from the project root (not from `src-tauri/`).

### Solution

1. Run the scaffolding command:
   ```bash
   cargo create-tauri-app file-manager --template react-ts
   ```
2. Install frontend dependencies:
   ```bash
   cd file-manager
   npm install
   ```
3. Start the dev server:
   ```bash
   cargo tauri dev
   ```
4. You should see a Tauri window with the default React template. Key files to note:
   - `src-tauri/src/lib.rs` — Rust entry point where commands are registered
   - `src-tauri/tauri.conf.json` — app configuration
   - `src-tauri/capabilities/default.json` — default permissions
   - `src-tauri/Cargo.toml` — Rust dependencies

---

# Task 1: Add the File System Plugin

### Task

Install and configure `tauri-plugin-fs` so your app can read the file system.

- Add the Rust crate to `src-tauri/Cargo.toml`.
- Register the plugin in `src-tauri/src/lib.rs`.
- Install the JavaScript bindings via npm.
- Add the required permissions in your capability file.
- Create a simple React component that reads and displays the contents of your **home directory** using `readDir` from `@tauri-apps/plugin-fs`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Add the crate with `cargo add tauri-plugin-fs` inside `src-tauri/`.
- Register with `.plugin(tauri_plugin_fs::init())` in your Tauri builder.
- Install JS bindings: `npm add @tauri-apps/plugin-fs`.
- You'll need `fs:allow-read-dir` and a scope for the home directory in your capability file.
- Use `readDir` from the plugin, and `homeDir` from `@tauri-apps/api/path` to get the home path.

### Solution

1. Add the Rust dependency (run from `src-tauri/`):
   ```bash
   cargo add tauri-plugin-fs
   ```

2. In `src-tauri/src/lib.rs`, register the plugin inside the `run()` function:
   ```rust
   .plugin(tauri_plugin_fs::init())
   ```

3. Install the JS bindings (run from project root):
   ```bash
   npm add @tauri-apps/plugin-fs
   ```

4. Update `src-tauri/capabilities/default.json` — add fs permissions to the `permissions` array:
   ```json
   "fs:allow-read-dir",
   "fs:scope-home"
   ```

5. Replace the contents of `src/App.tsx` with a component that lists the home directory:
   ```tsx
   import { useEffect, useState } from "react";
   import { readDir, DirEntry } from "@tauri-apps/plugin-fs";
   import { homeDir } from "@tauri-apps/api/path";

   function App() {
     const [entries, setEntries] = useState<DirEntry[]>([]);
     const [currentPath, setCurrentPath] = useState("");

     useEffect(() => {
       async function loadHome() {
         const home = await homeDir();
         setCurrentPath(home);
         const items = await readDir(home);
         setEntries(items);
       }
       loadHome();
     }, []);

     return (
       <div>
         <h1>File Manager</h1>
         <p>Current: {currentPath}</p>
         <ul>
           {entries.map((entry) => (
             <li key={entry.name}>
               {entry.isDirectory ? "📁" : "📄"} {entry.name}
             </li>
           ))}
         </ul>
       </div>
     );
   }

   export default App;
   ```

6. Run `cargo tauri dev` to see the home directory listing.

---

# Task 2: Navigate Directories

### Task

Make the file listing interactive — clicking a folder should navigate into it, and there should be a way to go back to the parent directory.

- Clicking a directory entry should read its contents and update the listing.
- Add a **"Go Up"** button that navigates to the parent directory.
- Handle errors gracefully (e.g., permission-denied directories).
- You'll need `fs:allow-stat` permission to check entry types within subdirectories.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Build the full path by joining `currentPath` and the entry's `name` with `/` (or use `join` from `@tauri-apps/api/path`).
- For "Go Up", you can use the `dirname` function from `@tauri-apps/api/path` or split the path string.
- Wrap `readDir` in a try/catch to handle permission errors.
- Add `"fs:allow-stat"` to your capabilities to allow checking file metadata.

### Solution

1. Add to `src-tauri/capabilities/default.json`:
   ```json
   "fs:allow-stat"
   ```

2. Add the `join` import and a navigation function in `src/App.tsx`:
   ```tsx
   import { join } from "@tauri-apps/api/path";
   ```

3. Add a `navigateTo` function inside the `App` component:
   ```tsx
   async function navigateTo(path: string) {
     try {
       const items = await readDir(path);
       setCurrentPath(path);
       setEntries(items);
     } catch (err) {
       console.error("Cannot access directory:", err);
     }
   }
   ```

4. Add a handler for clicking directory entries:
   ```tsx
   async function handleEntryClick(entry: DirEntry) {
     if (entry.isDirectory) {
       const newPath = await join(currentPath, entry.name);
       navigateTo(newPath);
     }
   }
   ```

5. Add a "Go Up" handler:
   ```tsx
   async function goUp() {
     const parts = currentPath.split("/").filter(Boolean);
     if (parts.length > 1) {
       parts.pop();
       const parentPath = "/" + parts.join("/");
       navigateTo(parentPath);
     }
   }
   ```

6. Update the JSX to wire up the click handlers:
   ```tsx
   <button onClick={goUp}>⬆ Go Up</button>
   <ul>
     {entries.map((entry) => (
       <li
         key={entry.name}
         onClick={() => handleEntryClick(entry)}
         style={{ cursor: entry.isDirectory ? "pointer" : "default" }}
       >
         {entry.isDirectory ? "📁" : "📄"} {entry.name}
       </li>
     ))}
   </ul>
   ```

---

# Task 3: Add the Dialog Plugin

### Task

Install `tauri-plugin-dialog` and use it to let users pick a folder to browse via a native OS folder picker dialog.

- Add the plugin (Rust crate + JS bindings).
- Register it in the Tauri builder.
- Add the appropriate permission to your capability file.
- Add an **"Open Folder"** button that opens a native folder picker and navigates to the selected folder.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- `cargo add tauri-plugin-dialog` in `src-tauri/`.
- `npm add @tauri-apps/plugin-dialog` for the JS API.
- The `open` function from the dialog plugin with `directory: true` opens a folder picker.
- You'll need `"dialog:allow-open"` permission.

### Solution

1. Add the Rust crate (from `src-tauri/`):
   ```bash
   cargo add tauri-plugin-dialog
   ```

2. Register in `src-tauri/src/lib.rs`:
   ```rust
   .plugin(tauri_plugin_dialog::init())
   ```

3. Install JS bindings:
   ```bash
   npm add @tauri-apps/plugin-dialog
   ```

4. Add the permission in `src-tauri/capabilities/default.json`:
   ```json
   "dialog:allow-open"
   ```

5. In `src/App.tsx`, import the dialog function:
   ```tsx
   import { open } from "@tauri-apps/plugin-dialog";
   ```

6. Add the open folder handler:
   ```tsx
   async function openFolder() {
     const selected = await open({ directory: true });
     if (selected) {
       navigateTo(selected as string);
     }
   }
   ```

7. Add the button to the JSX (next to the "Go Up" button):
   ```tsx
   <button onClick={openFolder}>📂 Open Folder</button>
   ```

---

# Task 4: Add the Clipboard Plugin

### Task

Install `tauri-plugin-clipboard-manager` so users can copy a file or folder's full path to the clipboard.

- Add the plugin (Rust + JS).
- Register it and add the permission.
- Add a **"Copy Path"** button (or click action) next to each entry that copies its absolute path to the clipboard.
- Show a brief "Copied!" feedback message.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The plugin crate is `tauri-plugin-clipboard-manager`, and the npm package is `@tauri-apps/plugin-clipboard-manager`.
- Use `writeText` from the clipboard plugin to write a string to the clipboard.
- You need `"clipboard-manager:allow-write-text"` permission.
- Use a simple state variable with a `setTimeout` to show/hide the "Copied!" feedback.

### Solution

1. Add the Rust crate (from `src-tauri/`):
   ```bash
   cargo add tauri-plugin-clipboard-manager
   ```

2. Register in `src-tauri/src/lib.rs`:
   ```rust
   .plugin(tauri_plugin_clipboard_manager::init())
   ```

3. Install JS bindings:
   ```bash
   npm add @tauri-apps/plugin-clipboard-manager
   ```

4. Add the permission in `src-tauri/capabilities/default.json`:
   ```json
   "clipboard-manager:allow-write-text"
   ```

5. In `src/App.tsx`, import the clipboard function:
   ```tsx
   import { writeText } from "@tauri-apps/plugin-clipboard-manager";
   ```

6. Add a state variable for feedback and a copy handler:
   ```tsx
   const [copiedName, setCopiedName] = useState<string | null>(null);

   async function copyPath(entryName: string) {
     const fullPath = await join(currentPath, entryName);
     await writeText(fullPath);
     setCopiedName(entryName);
     setTimeout(() => setCopiedName(null), 1500);
   }
   ```

7. Add a copy button next to each entry in the JSX:
   ```tsx
   <li key={entry.name}>
     <span onClick={() => handleEntryClick(entry)}
           style={{ cursor: entry.isDirectory ? "pointer" : "default" }}>
       {entry.isDirectory ? "📁" : "📄"} {entry.name}
     </span>
     <button onClick={() => copyPath(entry.name)} style={{ marginLeft: 8 }}>
       {copiedName === entry.name ? "✓ Copied!" : "📋"}
     </button>
   </li>
   ```

---

# Task 5: Phase Summary — Checkpoint

### Task

You've installed and used four Tauri plugins: **fs**, **dialog**, **clipboard-manager**, and configured their permissions. Review the key files below to verify your progress.

### Solution

**`src-tauri/capabilities/default.json`** — your permissions array should include:
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "Capability for the main window",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "fs:allow-read-dir",
    "fs:allow-stat",
    "fs:scope-home",
    "dialog:allow-open",
    "clipboard-manager:allow-write-text"
  ]
}
```

**`src-tauri/src/lib.rs`** — plugins registered:
```rust
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_opener::init())
        .plugin(tauri_plugin_fs::init())
        .plugin(tauri_plugin_dialog::init())
        .plugin(tauri_plugin_clipboard_manager::init())
        .invoke_handler(tauri::generate_handler![])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`** — full file:
```tsx
import { useEffect, useState } from "react";
import { readDir, DirEntry } from "@tauri-apps/plugin-fs";
import { homeDir, join } from "@tauri-apps/api/path";
import { open } from "@tauri-apps/plugin-dialog";
import { writeText } from "@tauri-apps/plugin-clipboard-manager";

function App() {
  const [entries, setEntries] = useState<DirEntry[]>([]);
  const [currentPath, setCurrentPath] = useState("");
  const [copiedName, setCopiedName] = useState<string | null>(null);

  useEffect(() => {
    async function loadHome() {
      const home = await homeDir();
      setCurrentPath(home);
      const items = await readDir(home);
      setEntries(items);
    }
    loadHome();
  }, []);

  async function navigateTo(path: string) {
    try {
      const items = await readDir(path);
      setCurrentPath(path);
      setEntries(items);
    } catch (err) {
      console.error("Cannot access directory:", err);
    }
  }

  async function handleEntryClick(entry: DirEntry) {
    if (entry.isDirectory) {
      const newPath = await join(currentPath, entry.name);
      navigateTo(newPath);
    }
  }

  async function goUp() {
    const parts = currentPath.split("/").filter(Boolean);
    if (parts.length > 1) {
      parts.pop();
      const parentPath = "/" + parts.join("/");
      navigateTo(parentPath);
    }
  }

  async function openFolder() {
    const selected = await open({ directory: true });
    if (selected) {
      navigateTo(selected as string);
    }
  }

  async function copyPath(entryName: string) {
    const fullPath = await join(currentPath, entryName);
    await writeText(fullPath);
    setCopiedName(entryName);
    setTimeout(() => setCopiedName(null), 1500);
  }

  return (
    <div>
      <h1>File Manager</h1>
      <p>Current: {currentPath}</p>
      <div>
        <button onClick={goUp}>⬆ Go Up</button>
        <button onClick={openFolder}>📂 Open Folder</button>
      </div>
      <ul>
        {entries.map((entry) => (
          <li key={entry.name}>
            <span
              onClick={() => handleEntryClick(entry)}
              style={{ cursor: entry.isDirectory ? "pointer" : "default" }}
            >
              {entry.isDirectory ? "📁" : "📄"} {entry.name}
            </span>
            <button onClick={() => copyPath(entry.name)} style={{ marginLeft: 8 }}>
              {copiedName === entry.name ? "✓ Copied!" : "📋"}
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;
```

---

# Congratulations on completing Phase 1!

You've learned how to install, register, and use Tauri 2 plugins — the foundation of Tauri's modular architecture. You can now read the file system, open native dialogs, and interact with the clipboard. In Phase 2, you'll add persistent preferences with the Store plugin, implement Tauri's scoped access control system, and polish the File Manager into a complete application.
