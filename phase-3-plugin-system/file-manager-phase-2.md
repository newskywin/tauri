In Phase 2, you'll add persistent user preferences with the Store plugin, implement Tauri's access control system (permissions, scopes, capabilities), read file contents, and polish the File Manager into a complete, well-styled application.

# Task 0: Add the Store Plugin

### Task

Install `tauri-plugin-store` to persist user preferences (like the last opened directory) across app restarts.

- Add the plugin (Rust crate + JS bindings).
- Register it in the Tauri builder.
- Add the required permission.
- Save the current directory path whenever the user navigates, and restore it on app launch instead of always starting at the home directory.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The Rust crate is `tauri-plugin-store`, npm package is `@tauri-apps/plugin-store`.
- Use `new Store("settings.json")` or `load("settings.json")` to create/open a store.
- Call `store.set("key", value)` to save and `store.get("key")` to retrieve.
- You need `"store:allow-get"`, `"store:allow-set"`, `"store:allow-save"`, and `"store:allow-load"` permissions.

### Solution

1. Add the Rust crate (from `src-tauri/`):
   ```bash
   cargo add tauri-plugin-store
   ```

2. Register in `src-tauri/src/lib.rs`:
   ```rust
   .plugin(tauri_plugin_store::Builder::new().build())
   ```

3. Install JS bindings:
   ```bash
   npm add @tauri-apps/plugin-store
   ```

4. Add permissions in `src-tauri/capabilities/default.json`:
   ```json
   "store:allow-get",
   "store:allow-set",
   "store:allow-save",
   "store:allow-load"
   ```

5. In `src/App.tsx`, import the Store:
   ```tsx
   import { load } from "@tauri-apps/plugin-store";
   ```

6. Update the `navigateTo` function to save the path:
   ```tsx
   async function navigateTo(path: string) {
     try {
       const items = await readDir(path);
       setCurrentPath(path);
       setEntries(items);
       // Persist last directory
       const store = await load("settings.json", { autoSave: true });
       await store.set("lastDirectory", path);
     } catch (err) {
       console.error("Cannot access directory:", err);
     }
   }
   ```

7. Update the `useEffect` to restore the saved path:
   ```tsx
   useEffect(() => {
     async function loadInitialDir() {
       const store = await load("settings.json", { autoSave: true });
       const savedPath = await store.get<string>("lastDirectory");
       const startPath = savedPath || (await homeDir());
       setCurrentPath(startPath);
       try {
         const items = await readDir(startPath);
         setEntries(items);
       } catch {
         // Fallback to home if saved path is invalid
         const home = await homeDir();
         const items = await readDir(home);
         setCurrentPath(home);
         setEntries(items);
       }
     }
     loadInitialDir();
   }, []);
   ```

---

# Task 1: Read and Preview File Contents

### Task

Allow users to preview the contents of text files. When a user clicks a non-directory entry, read the file and display its content in a preview panel.

- Use `readTextFile` from `@tauri-apps/plugin-fs` to read file contents.
- Add the `"fs:allow-read-text-file"` permission.
- Display the file content in a `<pre>` block below the file listing.
- Limit the preview to the first 5,000 characters to avoid loading huge files.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import `readTextFile` from `@tauri-apps/plugin-fs`.
- Build the full path using `join(currentPath, entry.name)`.
- Use `.slice(0, 5000)` to truncate long content.
- Wrap the read call in try/catch — binary files will throw an error.

### Solution

1. Add to `src-tauri/capabilities/default.json`:
   ```json
   "fs:allow-read-text-file"
   ```

2. Add the import in `src/App.tsx`:
   ```tsx
   import { readDir, readTextFile, DirEntry } from "@tauri-apps/plugin-fs";
   ```

3. Add state for the preview:
   ```tsx
   const [preview, setPreview] = useState<string | null>(null);
   const [previewName, setPreviewName] = useState("");
   ```

4. Update `handleEntryClick` to handle files:
   ```tsx
   async function handleEntryClick(entry: DirEntry) {
     if (entry.isDirectory) {
       const newPath = await join(currentPath, entry.name);
       navigateTo(newPath);
       setPreview(null);
     } else {
       try {
         const fullPath = await join(currentPath, entry.name);
         const content = await readTextFile(fullPath);
         setPreview(content.slice(0, 5000));
         setPreviewName(entry.name);
       } catch {
         setPreview("(Unable to read file — may be binary)");
         setPreviewName(entry.name);
       }
     }
   }
   ```

5. Add the preview panel in the JSX, after the `<ul>`:
   ```tsx
   {preview !== null && (
     <div style={{ marginTop: 16, borderTop: "1px solid #ccc", paddingTop: 12 }}>
       <h3>Preview: {previewName}</h3>
       <button onClick={() => setPreview(null)}>✕ Close</button>
       <pre style={{ maxHeight: 300, overflow: "auto", background: "#f5f5f5", padding: 12 }}>
         {preview}
       </pre>
     </div>
   )}
   ```

---

# Task 2: Understand Permissions and Scopes

### Task

Tauri 2's **access control system** is one of its key security features. In this task, you'll learn how it works by experimenting with scopes.

Currently, your app has `fs:scope-home`, which grants access to the home directory and its subdirectories. Your task:

1. **Test the restriction**: Try navigating to `/` (root) using the "Open Folder" dialog — observe the error.
2. **Create a custom scope** that allows access to a specific additional directory (e.g., `/tmp` or any directory outside home).
3. **Understand the three layers**:
   - **Permissions** — on/off toggles for specific commands (e.g., `fs:allow-read-dir`)
   - **Scopes** — restrict *where* a permission applies (e.g., only `$HOME/**`)
   - **Capabilities** — group permissions + scopes and assign them to specific windows

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Scopes in the `fs` plugin use glob patterns. `$HOME/**` means all files/dirs under the home directory.
- You can add custom scopes inline in `default.json` using object syntax instead of string syntax.
- The permission entry can be an object with `identifier` and `allow` fields to define a custom scope.

### Solution

1. First, try navigating to `/` with the folder picker. You should see an error in the console because `/` is outside the `fs:scope-home` scope.

2. To add access to an additional directory, replace the simple string scope with an object in `src-tauri/capabilities/default.json`. For example, to add `/tmp`:
   ```json
   {
     "identifier": "fs:scope",
     "allow": [
       { "path": "$HOME/**" },
       { "path": "/tmp/**" }
     ]
   }
   ```

3. Your full permissions array should now look like:
   ```json
   "permissions": [
     "core:default",
     "fs:allow-read-dir",
     "fs:allow-read-text-file",
     "fs:allow-stat",
     {
       "identifier": "fs:scope",
       "allow": [
         { "path": "$HOME/**" },
         { "path": "/tmp/**" }
       ]
     },
     "dialog:allow-open",
     "clipboard-manager:allow-write-text",
     "store:allow-get",
     "store:allow-set",
     "store:allow-save",
     "store:allow-load"
   ]
   ```

4. Restart the app with `cargo tauri dev` and verify you can now browse both `$HOME` and `/tmp`, but other directories like `/usr` still fail.

**Key takeaway**: Tauri's scope system ensures your app can only access what you explicitly allow — even if the user navigates to a restricted path via the dialog, the `readDir` call will be blocked by the scope.

---

# Task 3: Create a Separate Capability File

### Task

As your app grows, stuffing all permissions into `default.json` becomes unwieldy. Tauri supports **multiple capability files**. Your task:

1. Create a new capability file `src-tauri/capabilities/filesystem.json` that handles all fs-related permissions and scopes.
2. Move the fs permissions out of `default.json` into the new file.
3. Keep non-fs permissions (dialog, clipboard, store) in `default.json`.
4. Verify the app still works correctly.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Each capability file is a JSON object with `identifier`, `description`, `windows`, and `permissions`.
- Multiple capability files are automatically merged by Tauri — just place them in the `capabilities/` directory.
- The `windows` field specifies which windows receive these permissions (use `["main"]`).

### Solution

1. Create `src-tauri/capabilities/filesystem.json`:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "filesystem",
     "description": "File system access for the File Manager",
     "windows": ["main"],
     "permissions": [
       "fs:allow-read-dir",
       "fs:allow-read-text-file",
       "fs:allow-stat",
       {
         "identifier": "fs:scope",
         "allow": [
           { "path": "$HOME/**" },
           { "path": "/tmp/**" }
         ]
       }
     ]
   }
   ```

2. Update `src-tauri/capabilities/default.json` to only keep non-fs permissions:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "default",
     "description": "Default capabilities for the main window",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "dialog:allow-open",
       "clipboard-manager:allow-write-text",
       "store:allow-get",
       "store:allow-set",
       "store:allow-save",
       "store:allow-load"
     ]
   }
   ```

3. Run `cargo tauri dev` — behavior should be identical. Tauri automatically discovers and merges all `.json` files in the `capabilities/` directory.

---

# Task 4: Add Sorting and Hidden File Toggle

### Task

Add user preferences using the Store plugin — let users sort entries (by name or directories-first) and toggle visibility of hidden files (files starting with `.`).

- Add a **"Show Hidden Files"** toggle that's persisted to the store.
- Sort entries so directories appear before files.
- Sort alphabetically within each group (directories and files).
- Persist the hidden-files preference so it survives app restarts.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `store.get` / `store.set` to persist the `showHidden` boolean.
- Filter entries with `.filter(e => showHidden || !e.name.startsWith("."))`.
- Sort with `.sort()` — compare `isDirectory` first, then `name`.
- Use `useMemo` or compute the sorted/filtered list in a derived variable.

### Solution

1. Add a state variable and load the preference in `src/App.tsx`:
   ```tsx
   const [showHidden, setShowHidden] = useState(false);
   ```

2. Load the preference in your `useEffect`:
   ```tsx
   const showHiddenPref = await store.get<boolean>("showHidden");
   if (showHiddenPref !== null && showHiddenPref !== undefined) {
     setShowHidden(showHiddenPref);
   }
   ```

3. Add a toggle handler:
   ```tsx
   async function toggleHidden() {
     const newValue = !showHidden;
     setShowHidden(newValue);
     const store = await load("settings.json", { autoSave: true });
     await store.set("showHidden", newValue);
   }
   ```

4. Compute the display list:
   ```tsx
   const displayEntries = entries
     .filter((e) => showHidden || !e.name.startsWith("."))
     .sort((a, b) => {
       if (a.isDirectory && !b.isDirectory) return -1;
       if (!a.isDirectory && b.isDirectory) return 1;
       return a.name.localeCompare(b.name);
     });
   ```

5. Add the toggle button in the toolbar area:
   ```tsx
   <button onClick={toggleHidden}>
     {showHidden ? "🙈 Hide Hidden" : "👁 Show Hidden"}
   </button>
   ```

6. Update the `<ul>` to use `displayEntries` instead of `entries`:
   ```tsx
   {displayEntries.map((entry) => (
     // ... same as before
   ))}
   ```

---

# Task 5: Style the File Manager

### Task

Give the File Manager a clean, native-feeling look. Replace the default styles with a minimal, functional layout.

- Create a toolbar at the top with the path and action buttons.
- Style the file list as a clean table or list with hover effects.
- Style the preview panel with a monospace font and a proper scrollable area.
- Keep it simple — no CSS framework needed, just clean CSS.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Replace `src/styles.css` (or `src/App.css`) with your custom styles.
- Use CSS variables for colors to keep it maintainable.
- A `display: flex` layout works well — sidebar or stacked layout.
- Use `user-select: none` on the file list for a native feel.

### Solution

1. Replace the contents of `src/styles.css` with:
   ```css
   :root {
     --bg: #1e1e2e;
     --surface: #282840;
     --text: #cdd6f4;
     --text-muted: #6c7086;
     --accent: #89b4fa;
     --hover: #313244;
     --border: #45475a;
   }

   * { margin: 0; padding: 0; box-sizing: border-box; }

   body {
     font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
     background: var(--bg);
     color: var(--text);
   }

   .toolbar {
     display: flex;
     align-items: center;
     gap: 8px;
     padding: 8px 12px;
     background: var(--surface);
     border-bottom: 1px solid var(--border);
   }

   .toolbar .path {
     flex: 1;
     font-size: 13px;
     color: var(--text-muted);
     overflow: hidden;
     text-overflow: ellipsis;
     white-space: nowrap;
   }

   .toolbar button {
     background: transparent;
     border: 1px solid var(--border);
     color: var(--text);
     padding: 4px 10px;
     border-radius: 4px;
     cursor: pointer;
     font-size: 13px;
   }

   .toolbar button:hover { background: var(--hover); }

   .file-list {
     list-style: none;
     padding: 4px 0;
   }

   .file-list li {
     display: flex;
     align-items: center;
     padding: 6px 12px;
     font-size: 14px;
     cursor: default;
     user-select: none;
   }

   .file-list li:hover { background: var(--hover); }

   .file-list li .name {
     flex: 1;
     cursor: pointer;
   }

   .file-list li .name.dir { color: var(--accent); }

   .file-list li .copy-btn {
     opacity: 0;
     background: none;
     border: none;
     color: var(--text-muted);
     cursor: pointer;
     font-size: 14px;
   }

   .file-list li:hover .copy-btn { opacity: 1; }

   .preview-panel {
     margin: 0 12px 12px;
     border: 1px solid var(--border);
     border-radius: 6px;
     overflow: hidden;
   }

   .preview-panel .preview-header {
     display: flex;
     justify-content: space-between;
     align-items: center;
     padding: 8px 12px;
     background: var(--surface);
     font-size: 13px;
   }

   .preview-panel pre {
     padding: 12px;
     font-family: "SF Mono", "Fira Code", monospace;
     font-size: 12px;
     max-height: 300px;
     overflow: auto;
     background: var(--bg);
     color: var(--text-muted);
   }
   ```

2. Update the JSX in `src/App.tsx` to use the new class names:
   ```tsx
   return (
     <div>
       <div className="toolbar">
         <button onClick={goUp}>⬆</button>
         <button onClick={openFolder}>📂 Open</button>
         <button onClick={toggleHidden}>
           {showHidden ? "🙈" : "👁"}
         </button>
         <span className="path">{currentPath}</span>
       </div>
       <ul className="file-list">
         {displayEntries.map((entry) => (
           <li key={entry.name}>
             <span
               className={`name ${entry.isDirectory ? "dir" : ""}`}
               onClick={() => handleEntryClick(entry)}
             >
               {entry.isDirectory ? "📁" : "📄"} {entry.name}
             </span>
             <button className="copy-btn" onClick={() => copyPath(entry.name)}>
               {copiedName === entry.name ? "✓" : "📋"}
             </button>
           </li>
         ))}
       </ul>
       {preview !== null && (
         <div className="preview-panel">
           <div className="preview-header">
             <span>{previewName}</span>
             <button onClick={() => setPreview(null)}>✕</button>
           </div>
           <pre>{preview}</pre>
         </div>
       )}
     </div>
   );
   ```

---

# Task 6: Final Phase Summary — Full Review

### Task

You've completed the File Manager! Review all key files below to verify your final implementation.

### Solution

**`src-tauri/capabilities/default.json`**:
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "Default capabilities for the main window",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:allow-open",
    "clipboard-manager:allow-write-text",
    "store:allow-get",
    "store:allow-set",
    "store:allow-save",
    "store:allow-load"
  ]
}
```

**`src-tauri/capabilities/filesystem.json`**:
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "filesystem",
  "description": "File system access for the File Manager",
  "windows": ["main"],
  "permissions": [
    "fs:allow-read-dir",
    "fs:allow-read-text-file",
    "fs:allow-stat",
    {
      "identifier": "fs:scope",
      "allow": [
        { "path": "$HOME/**" },
        { "path": "/tmp/**" }
      ]
    }
  ]
}
```

**`src-tauri/src/lib.rs`**:
```rust
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_opener::init())
        .plugin(tauri_plugin_fs::init())
        .plugin(tauri_plugin_dialog::init())
        .plugin(tauri_plugin_clipboard_manager::init())
        .plugin(tauri_plugin_store::Builder::new().build())
        .invoke_handler(tauri::generate_handler![])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`**:
```tsx
import { useEffect, useState } from "react";
import { readDir, readTextFile, DirEntry } from "@tauri-apps/plugin-fs";
import { homeDir, join } from "@tauri-apps/api/path";
import { open } from "@tauri-apps/plugin-dialog";
import { writeText } from "@tauri-apps/plugin-clipboard-manager";
import { load } from "@tauri-apps/plugin-store";

function App() {
  const [entries, setEntries] = useState<DirEntry[]>([]);
  const [currentPath, setCurrentPath] = useState("");
  const [copiedName, setCopiedName] = useState<string | null>(null);
  const [preview, setPreview] = useState<string | null>(null);
  const [previewName, setPreviewName] = useState("");
  const [showHidden, setShowHidden] = useState(false);

  useEffect(() => {
    async function loadInitialDir() {
      const store = await load("settings.json", { autoSave: true });
      const savedPath = await store.get<string>("lastDirectory");
      const showHiddenPref = await store.get<boolean>("showHidden");
      if (showHiddenPref !== null && showHiddenPref !== undefined) {
        setShowHidden(showHiddenPref);
      }
      const startPath = savedPath || (await homeDir());
      try {
        const items = await readDir(startPath);
        setCurrentPath(startPath);
        setEntries(items);
      } catch {
        const home = await homeDir();
        const items = await readDir(home);
        setCurrentPath(home);
        setEntries(items);
      }
    }
    loadInitialDir();
  }, []);

  async function navigateTo(path: string) {
    try {
      const items = await readDir(path);
      setCurrentPath(path);
      setEntries(items);
      setPreview(null);
      const store = await load("settings.json", { autoSave: true });
      await store.set("lastDirectory", path);
    } catch (err) {
      console.error("Cannot access directory:", err);
    }
  }

  async function handleEntryClick(entry: DirEntry) {
    if (entry.isDirectory) {
      const newPath = await join(currentPath, entry.name);
      navigateTo(newPath);
    } else {
      try {
        const fullPath = await join(currentPath, entry.name);
        const content = await readTextFile(fullPath);
        setPreview(content.slice(0, 5000));
        setPreviewName(entry.name);
      } catch {
        setPreview("(Unable to read file — may be binary)");
        setPreviewName(entry.name);
      }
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

  async function toggleHidden() {
    const newValue = !showHidden;
    setShowHidden(newValue);
    const store = await load("settings.json", { autoSave: true });
    await store.set("showHidden", newValue);
  }

  const displayEntries = entries
    .filter((e) => showHidden || !e.name.startsWith("."))
    .sort((a, b) => {
      if (a.isDirectory && !b.isDirectory) return -1;
      if (!a.isDirectory && b.isDirectory) return 1;
      return a.name.localeCompare(b.name);
    });

  return (
    <div>
      <div className="toolbar">
        <button onClick={goUp}>⬆</button>
        <button onClick={openFolder}>📂 Open</button>
        <button onClick={toggleHidden}>{showHidden ? "🙈" : "👁"}</button>
        <span className="path">{currentPath}</span>
      </div>
      <ul className="file-list">
        {displayEntries.map((entry) => (
          <li key={entry.name}>
            <span
              className={`name ${entry.isDirectory ? "dir" : ""}`}
              onClick={() => handleEntryClick(entry)}
            >
              {entry.isDirectory ? "📁" : "📄"} {entry.name}
            </span>
            <button className="copy-btn" onClick={() => copyPath(entry.name)}>
              {copiedName === entry.name ? "✓" : "📋"}
            </button>
          </li>
        ))}
      </ul>
      {preview !== null && (
        <div className="preview-panel">
          <div className="preview-header">
            <span>{previewName}</span>
            <button onClick={() => setPreview(null)}>✕</button>
          </div>
          <pre>{preview}</pre>
        </div>
      )}
    </div>
  );
}

export default App;
```

**`src/styles.css`** — use the full CSS from Task 5.

---

# Congratulations!

You've built a fully functional File Manager using Tauri 2 plugins. Here's what you've mastered:

- **tauri-plugin-fs** — Reading directories and text files with scoped access
- **tauri-plugin-dialog** — Native OS folder picker
- **tauri-plugin-clipboard-manager** — Copying text to the system clipboard
- **tauri-plugin-store** — Persisting user preferences across sessions
- **Access Control** — Permissions, scopes, and capabilities with separate capability files
- **Security Model** — Understanding how Tauri restricts plugin access by scope

You're now ready for **Phase 4: Writing Custom Plugins**!
