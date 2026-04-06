# Phase 2-2: Events & Frontend Integration — Notes App Complete

Wire up the React frontend to the Rust backend, add bidirectional event communication, and persist notes to the file system using `tauri-plugin-fs`.

---

# Task 0: React Frontend Setup

### Task

Build the React UI for the Notes App. You'll create a simple interface with a note list, a form to create/edit notes, and basic styling.

In `src/App.tsx`, create a layout with:
- A sidebar showing a list of note titles
- A main area with a form (title input + content textarea)
- A "New Note" button, a "Save" button, and a "Delete" button
- Basic CSS styling in `src/App.css`

Define a TypeScript `Note` interface matching the Rust struct:
```typescript
interface Note {
  id: string;
  title: string;
  content: string;
  created_at: string;
}
```

Don't connect to the backend yet — just build the UI with local React state.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `useState` for: `notes: Note[]`, `selectedNote: Note | null`, `title: string`, `content: string`
- The sidebar should map over `notes` and render clickable items
- When a note is selected, populate the title and content inputs
- Use CSS Grid or Flexbox for the sidebar + main layout

### Solution

1. Replace `src/App.css` with:
   ```css
   .app {
     display: flex;
     height: 100vh;
     font-family: system-ui, sans-serif;
   }

   .sidebar {
     width: 240px;
     background: #f0f0f0;
     border-right: 1px solid #ddd;
     display: flex;
     flex-direction: column;
   }

   .sidebar h2 {
     padding: 16px;
     margin: 0;
     font-size: 18px;
   }

   .sidebar button {
     margin: 0 16px 12px;
     padding: 8px;
     cursor: pointer;
   }

   .note-list {
     flex: 1;
     overflow-y: auto;
   }

   .note-item {
     padding: 10px 16px;
     cursor: pointer;
     border-bottom: 1px solid #ddd;
   }

   .note-item:hover {
     background: #e0e0e0;
   }

   .note-item.active {
     background: #d0d0ff;
   }

   .editor {
     flex: 1;
     display: flex;
     flex-direction: column;
     padding: 16px;
   }

   .editor input {
     font-size: 20px;
     padding: 8px;
     margin-bottom: 12px;
     border: 1px solid #ddd;
     border-radius: 4px;
   }

   .editor textarea {
     flex: 1;
     padding: 8px;
     font-size: 14px;
     border: 1px solid #ddd;
     border-radius: 4px;
     resize: none;
   }

   .editor-actions {
     display: flex;
     gap: 8px;
     margin-top: 12px;
   }

   .editor-actions button {
     padding: 8px 16px;
     cursor: pointer;
   }
   ```

2. Replace `src/App.tsx` with:
   ```tsx
   import { useState } from "react";
   import "./App.css";

   interface Note {
     id: string;
     title: string;
     content: string;
     created_at: string;
   }

   function App() {
     const [notes, setNotes] = useState<Note[]>([]);
     const [selectedId, setSelectedId] = useState<string | null>(null);
     const [title, setTitle] = useState("");
     const [content, setContent] = useState("");

     const selectedNote = notes.find((n) => n.id === selectedId) ?? null;

     function handleSelect(note: Note) {
       setSelectedId(note.id);
       setTitle(note.title);
       setContent(note.content);
     }

     function handleNew() {
       setSelectedId(null);
       setTitle("");
       setContent("");
     }

     return (
       <div className="app">
         <div className="sidebar">
           <h2>Notes</h2>
           <button onClick={handleNew}>+ New Note</button>
           <div className="note-list">
             {notes.map((note) => (
               <div
                 key={note.id}
                 className={`note-item ${note.id === selectedId ? "active" : ""}`}
                 onClick={() => handleSelect(note)}
               >
                 {note.title || "Untitled"}
               </div>
             ))}
           </div>
         </div>
         <div className="editor">
           <input
             value={title}
             onChange={(e) => setTitle(e.target.value)}
             placeholder="Note title"
           />
           <textarea
             value={content}
             onChange={(e) => setContent(e.target.value)}
             placeholder="Start writing..."
           />
           <div className="editor-actions">
             <button onClick={() => {}}>Save</button>
             {selectedNote && <button onClick={() => {}}>Delete</button>}
           </div>
         </div>
       </div>
     );
   }

   export default App;
   ```

---

# Task 1: Invoke Commands from React

### Task

Connect the React frontend to the Rust backend by invoking the CRUD commands you built in Phase 2-1.

In `src/App.tsx`:
- Import `invoke` from `@tauri-apps/api/core`
- On app mount, call `list_notes` to load existing notes
- Wire the "Save" button to call `create_note` (new) or `update_note` (editing)
- Wire the "Delete" button to call `delete_note`
- After each mutation, refresh the note list

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import: `import { invoke } from "@tauri-apps/api/core";`
- Use `useEffect` with an empty dependency array to load notes on mount
- `invoke<Note>("create_note", { title, content })` — the generic type parameter tells TypeScript what to expect back
- The `invoke` function throws on error (when the Rust command returns `Err`) — wrap calls in try/catch
- After create/update/delete, call a `loadNotes` function to refresh the list

### Solution

1. Add the import at the top of `src/App.tsx`:
   ```tsx
   import { useState, useEffect } from "react";
   import { invoke } from "@tauri-apps/api/core";
   ```

2. Add a `loadNotes` function inside the `App` component:
   ```tsx
   async function loadNotes() {
     const result = await invoke<Note[]>("list_notes");
     setNotes(result);
   }
   ```

3. Load notes on mount with `useEffect`:
   ```tsx
   useEffect(() => {
     loadNotes();
   }, []);
   ```

4. Add the `handleSave` function:
   ```tsx
   async function handleSave() {
     if (!title.trim()) return;

     try {
       if (selectedId) {
         await invoke("update_note", { id: selectedId, title, content });
       } else {
         const note = await invoke<Note>("create_note", { title, content });
         setSelectedId(note.id);
       }
       await loadNotes();
     } catch (err) {
       console.error("Save failed:", err);
     }
   }
   ```

5. Add the `handleDelete` function:
   ```tsx
   async function handleDelete() {
     if (!selectedId) return;

     try {
       await invoke("delete_note", { id: selectedId });
       handleNew();
       await loadNotes();
     } catch (err) {
       console.error("Delete failed:", err);
     }
   }
   ```

6. Wire the buttons:
   ```tsx
   <button onClick={handleSave}>Save</button>
   {selectedNote && <button onClick={handleDelete}>Delete</button>}
   ```

7. Run `npm run tauri dev` and test creating, editing, and deleting notes.

---

# Task 2: Backend-to-Frontend Events

### Task

Add **backend-to-frontend events** so the Rust backend can notify the frontend whenever notes change. This is essential for multi-window apps or when background tasks modify data.

In `src-tauri/src/lib.rs`:
- Accept `tauri::AppHandle` in your mutation commands (`create_note`, `update_note`, `delete_note`)
- After each mutation, emit an event (e.g., `"notes-changed"`) with the updated notes list as the payload

In `src/App.tsx`:
- Listen for the `"notes-changed"` event on mount
- When received, update the notes state from the event payload — replacing the manual `loadNotes()` calls after mutations

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- In Rust, add `app: tauri::AppHandle` as a parameter to commands — Tauri injects it automatically
- Emit with: `app.emit("notes-changed", &notes_vec).unwrap();` (the payload must be `Serialize`)
- On the frontend, import `listen` from `@tauri-apps/api/event`
- `listen` returns an unlisten function: `const unlisten = await listen("notes-changed", (event) => { ... })`
- Clean up the listener in the `useEffect` return function
- Access the payload with `event.payload` — type it with a generic: `listen<Note[]>(...)`

### Solution

1. In `src-tauri/src/lib.rs`, update `create_note` to emit an event:
   ```rust
   #[tauri::command]
   async fn create_note(
       title: String,
       content: String,
       state: State<'_, AppState>,
       app: tauri::AppHandle,
   ) -> Result<Note, Error> {
       let timestamp = SystemTime::now()
           .duration_since(UNIX_EPOCH)
           .unwrap()
           .as_millis();

       let note = Note {
           id: timestamp.to_string(),
           title,
           content,
           created_at: timestamp.to_string(),
       };

       let notes = {
           let mut notes = state.notes.lock().unwrap();
           notes.push(note.clone());
           notes.clone()
       };

       app.emit("notes-changed", &notes).unwrap();
       Ok(note)
   }
   ```

2. Apply the same pattern to `update_note` and `delete_note` — after modifying the state, emit the full notes list:
   ```rust
   // At the end of update_note, after modifying:
   let all_notes = state.notes.lock().unwrap().clone();
   app.emit("notes-changed", &all_notes).unwrap();

   // At the end of delete_note, after removing:
   let all_notes = state.notes.lock().unwrap().clone();
   app.emit("notes-changed", &all_notes).unwrap();
   ```
   Don't forget to add `app: tauri::AppHandle` to both function signatures.

3. On the frontend in `src/App.tsx`, import `listen`:
   ```tsx
   import { listen } from "@tauri-apps/api/event";
   ```

4. Update the `useEffect` to listen for events:
   ```tsx
   useEffect(() => {
     loadNotes();

     const unlisten = listen<Note[]>("notes-changed", (event) => {
       setNotes(event.payload);
     });

     return () => {
       unlisten.then((fn) => fn());
     };
   }, []);
   ```

5. Now you can remove the `await loadNotes()` calls from `handleSave` and `handleDelete` — the event listener handles the refresh automatically.

---

# Task 3: Frontend-to-Backend Events

### Task

Add **frontend-to-backend events** for actions that don't need a direct response. You'll implement a "note-viewed" analytics event that the frontend emits whenever the user selects a note, and the Rust backend listens and logs it.

In `src/App.tsx`:
- Import `emit` from `@tauri-apps/api/event`
- When a note is selected, emit a `"note-viewed"` event with the note ID as payload

In `src-tauri/src/lib.rs`:
- In the `run` function, use the `setup` hook to register a listener for `"note-viewed"`
- Log the received note ID to the console

This demonstrates the **event** pattern vs the **command** pattern — events are fire-and-forget (no return value), while commands are request-response.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Frontend emit: `emit("note-viewed", { id: note.id })`
- In Rust, use the `setup` closure on the Builder: `.setup(|app| { ... Ok(()) })`
- Inside setup, use `app.listen("note-viewed", |event| { ... })` to listen for frontend events
- Access the payload string with `event.payload()` — it arrives as a JSON string
- Use `println!` to log — output appears in the terminal where `tauri dev` runs

### Solution

1. In `src/App.tsx`, import `emit`:
   ```tsx
   import { emit, listen } from "@tauri-apps/api/event";
   ```

2. Update `handleSelect` to emit the event:
   ```tsx
   function handleSelect(note: Note) {
     setSelectedId(note.id);
     setTitle(note.title);
     setContent(note.content);
     emit("note-viewed", { id: note.id });
   }
   ```

3. In `src-tauri/src/lib.rs`, add a `setup` hook to the Builder (before `.invoke_handler`):
   ```rust
   .setup(|app| {
       let handle = app.handle().clone();
       handle.listen("note-viewed", |event| {
           println!("Note viewed: {}", event.payload());
       });
       Ok(())
   })
   ```

4. Run `npm run tauri dev` and click on different notes. You should see log messages in your terminal like:
   ```
   Note viewed: {"id":"1712345678901"}
   ```

---

# Task 4: File Persistence with `tauri-plugin-fs`

### Task

Notes disappear when the app restarts because they only live in memory. Add **file persistence** using `tauri-plugin-fs` to save notes as a JSON file in the app's data directory.

Setup:
- Install the plugin: `cargo add tauri-plugin-fs` (in `src-tauri/`)
- Install the JS bindings: `npm add @tauri-apps/plugin-fs`
- Register the plugin in `src-tauri/src/lib.rs`
- Add required permissions to `src-tauri/capabilities/default.json`

In `src-tauri/src/lib.rs`:
- Add a helper function `save_notes_to_file` that serializes the notes vector to JSON and writes it to the app data directory
- Add a helper function `load_notes_from_file` that reads and deserializes the JSON file
- Call `load_notes_from_file` during app setup to restore notes
- Call `save_notes_to_file` after every mutation (create, update, delete)

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Register the plugin: `.plugin(tauri_plugin_fs::init())`
- Use `app.path().app_data_dir()` to get the app's data directory path
- Use `std::fs::create_dir_all` to ensure the directory exists
- Use `std::fs::write` and `std::fs::read_to_string` for file I/O — this is Rust-side file access, not the JS plugin API
- Store notes as `notes.json` in the app data directory
- In the `setup` hook, load existing notes and populate the managed state
- Add `serde_json` for serialization: `cargo add serde_json` (in `src-tauri/`)
- Add permissions in `capabilities/default.json`: `"fs:default"`, `"core:default"`

### Solution

1. Install dependencies:
   ```bash
   cd src-tauri && cargo add tauri-plugin-fs serde_json && cd ..
   npm add @tauri-apps/plugin-fs
   ```

2. Update `src-tauri/capabilities/default.json` to include fs permissions:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "default",
     "description": "Capability for the main window",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "shell:allow-open",
       "fs:default"
     ]
   }
   ```

3. In `src-tauri/src/lib.rs`, add the helper functions:
   ```rust
   use std::path::PathBuf;

   fn notes_file_path(app: &tauri::AppHandle) -> PathBuf {
       let dir = app.path().app_data_dir().expect("failed to get app data dir");
       std::fs::create_dir_all(&dir).ok();
       dir.join("notes.json")
   }

   fn save_notes_to_file(app: &tauri::AppHandle, notes: &[Note]) {
       let path = notes_file_path(app);
       let json = serde_json::to_string_pretty(notes).unwrap();
       std::fs::write(path, json).ok();
   }

   fn load_notes_from_file(app: &tauri::AppHandle) -> Vec<Note> {
       let path = notes_file_path(app);
       match std::fs::read_to_string(path) {
           Ok(json) => serde_json::from_str(&json).unwrap_or_default(),
           Err(_) => vec![],
       }
   }
   ```

4. Update the `setup` hook to load notes on startup:
   ```rust
   .setup(|app| {
       // Load persisted notes into state
       let saved_notes = load_notes_from_file(app.handle());
       let state = app.state::<AppState>();
       *state.notes.lock().unwrap() = saved_notes;

       let handle = app.handle().clone();
       handle.listen("note-viewed", |event| {
           println!("Note viewed: {}", event.payload());
       });

       Ok(())
   })
   ```

5. Update mutation commands to save after changes. Add this line at the end of `create_note`, `update_note`, and `delete_note` (right before the `app.emit` call):
   ```rust
   save_notes_to_file(&app, &notes);
   ```
   Where `notes` is the cloned `Vec<Note>` after the mutation.

6. Register the fs plugin in the Builder:
   ```rust
   .plugin(tauri_plugin_fs::init())
   ```

7. Restart the app with `npm run tauri dev`. Create some notes, close the app, and reopen — your notes should persist.

---

# Task 5: Global vs Window-Specific Events

### Task

Learn the difference between **global events** and **window-specific events**. Modify the app to emit window-targeted events when appropriate.

In `src-tauri/src/lib.rs`:
- Add a `"note-count"` event that emits only to the main window (not globally) whenever notes change
- The payload should be just the count (a number)

In `src/App.tsx`:
- Listen for the `"note-count"` event and display the count in the sidebar header

Key concepts:
- `app.emit("event", payload)` — emits to **all** windows (global)
- `webview.emit("event", payload)` — emits to a **specific** webview only
- Use global events for app-wide notifications, window events for targeted updates

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- To emit to a specific window, first get it: `app.get_webview_window("main")`
- Then emit on the window: `window.emit("note-count", count).unwrap()`
- Import `tauri::Manager` to access `get_webview_window` on the AppHandle
- On the frontend, listen the same way — `listen("note-count", ...)` catches both global and window-targeted events
- The window label `"main"` is defined in `tauri.conf.json`

### Solution

1. In `src-tauri/src/lib.rs`, add the import:
   ```rust
   use tauri::Manager;
   ```

2. In the mutation commands (after emitting `"notes-changed"`), add the window-specific event:
   ```rust
   if let Some(window) = app.get_webview_window("main") {
       window.emit("note-count", notes.len()).unwrap();
   }
   ```

3. In `src/App.tsx`, add state for the count:
   ```tsx
   const [noteCount, setNoteCount] = useState(0);
   ```

4. Add a listener in the `useEffect`:
   ```tsx
   const unlistenCount = listen<number>("note-count", (event) => {
     setNoteCount(event.payload);
   });
   ```

5. Clean it up in the return:
   ```tsx
   return () => {
     unlisten.then((fn) => fn());
     unlistenCount.then((fn) => fn());
   };
   ```

6. Display the count in the sidebar:
   ```tsx
   <h2>Notes ({noteCount})</h2>
   ```

---

# Task 6: Phase Summary — Full App Review

### Task

You've built a complete Notes App with commands, events, state management, and file persistence! Review the full source files below to verify your implementation.

### Solution

**`src-tauri/src/lib.rs`**:
```rust
use serde::{Deserialize, Serialize};
use std::path::PathBuf;
use std::sync::Mutex;
use std::time::{SystemTime, UNIX_EPOCH};
use tauri::{Manager, State};

#[derive(Debug, Clone, Serialize, Deserialize)]
struct Note {
    id: String,
    title: String,
    content: String,
    created_at: String,
}

struct AppState {
    notes: Mutex<Vec<Note>>,
}

#[derive(Debug, thiserror::Error)]
enum Error {
    #[error("Note not found: {0}")]
    NotFound(String),
}

impl Serialize for Error {
    fn serialize<S>(&self, serializer: S) -> std::result::Result<S::Ok, S::Error>
    where
        S: serde::Serializer,
    {
        serializer.serialize_str(self.to_string().as_str())
    }
}

fn notes_file_path(app: &tauri::AppHandle) -> PathBuf {
    let dir = app.path().app_data_dir().expect("failed to get app data dir");
    std::fs::create_dir_all(&dir).ok();
    dir.join("notes.json")
}

fn save_notes_to_file(app: &tauri::AppHandle, notes: &[Note]) {
    let path = notes_file_path(app);
    let json = serde_json::to_string_pretty(notes).unwrap();
    std::fs::write(path, json).ok();
}

fn load_notes_from_file(app: &tauri::AppHandle) -> Vec<Note> {
    let path = notes_file_path(app);
    match std::fs::read_to_string(path) {
        Ok(json) => serde_json::from_str(&json).unwrap_or_default(),
        Err(_) => vec![],
    }
}

#[tauri::command]
fn greet(name: &str) -> String {
    format!("Hello, {}! Welcome to Notes App.", name)
}

#[tauri::command]
async fn create_note(
    title: String,
    content: String,
    state: State<'_, AppState>,
    app: tauri::AppHandle,
) -> Result<Note, Error> {
    let timestamp = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .unwrap()
        .as_millis();

    let note = Note {
        id: timestamp.to_string(),
        title,
        content,
        created_at: timestamp.to_string(),
    };

    let notes = {
        let mut notes = state.notes.lock().unwrap();
        notes.push(note.clone());
        notes.clone()
    };

    save_notes_to_file(&app, &notes);
    app.emit("notes-changed", &notes).unwrap();
    if let Some(window) = app.get_webview_window("main") {
        window.emit("note-count", notes.len()).unwrap();
    }

    Ok(note)
}

#[tauri::command]
async fn list_notes(state: State<'_, AppState>) -> Result<Vec<Note>, Error> {
    let notes = state.notes.lock().unwrap().clone();
    Ok(notes)
}

#[tauri::command]
async fn get_note(id: String, state: State<'_, AppState>) -> Result<Note, Error> {
    let notes = state.notes.lock().unwrap();
    notes
        .iter()
        .find(|n| n.id == id)
        .cloned()
        .ok_or(Error::NotFound(id))
}

#[tauri::command]
async fn update_note(
    id: String,
    title: String,
    content: String,
    state: State<'_, AppState>,
    app: tauri::AppHandle,
) -> Result<Note, Error> {
    let (updated, all_notes) = {
        let mut notes = state.notes.lock().unwrap();
        let note = notes
            .iter_mut()
            .find(|n| n.id == id)
            .ok_or(Error::NotFound(id))?;

        note.title = title;
        note.content = content;
        (note.clone(), notes.clone())
    };

    save_notes_to_file(&app, &all_notes);
    app.emit("notes-changed", &all_notes).unwrap();
    if let Some(window) = app.get_webview_window("main") {
        window.emit("note-count", all_notes.len()).unwrap();
    }

    Ok(updated)
}

#[tauri::command]
async fn delete_note(
    id: String,
    state: State<'_, AppState>,
    app: tauri::AppHandle,
) -> Result<(), Error> {
    let all_notes = {
        let mut notes = state.notes.lock().unwrap();
        let pos = notes
            .iter()
            .position(|n| n.id == id)
            .ok_or(Error::NotFound(id))?;
        notes.remove(pos);
        notes.clone()
    };

    save_notes_to_file(&app, &all_notes);
    app.emit("notes-changed", &all_notes).unwrap();
    if let Some(window) = app.get_webview_window("main") {
        window.emit("note-count", all_notes.len()).unwrap();
    }

    Ok(())
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .manage(AppState {
            notes: Mutex::new(vec![]),
        })
        .plugin(tauri_plugin_shell::init())
        .plugin(tauri_plugin_fs::init())
        .setup(|app| {
            let saved_notes = load_notes_from_file(app.handle());
            let state = app.state::<AppState>();
            *state.notes.lock().unwrap() = saved_notes;

            let handle = app.handle().clone();
            handle.listen("note-viewed", |event| {
                println!("Note viewed: {}", event.payload());
            });

            Ok(())
        })
        .invoke_handler(tauri::generate_handler![
            greet,
            create_note,
            list_notes,
            get_note,
            update_note,
            delete_note,
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`**:
```tsx
import { useState, useEffect } from "react";
import { invoke } from "@tauri-apps/api/core";
import { emit, listen } from "@tauri-apps/api/event";
import "./App.css";

interface Note {
  id: string;
  title: string;
  content: string;
  created_at: string;
}

function App() {
  const [notes, setNotes] = useState<Note[]>([]);
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const [title, setTitle] = useState("");
  const [content, setContent] = useState("");
  const [noteCount, setNoteCount] = useState(0);

  const selectedNote = notes.find((n) => n.id === selectedId) ?? null;

  async function loadNotes() {
    const result = await invoke<Note[]>("list_notes");
    setNotes(result);
    setNoteCount(result.length);
  }

  useEffect(() => {
    loadNotes();

    const unlisten = listen<Note[]>("notes-changed", (event) => {
      setNotes(event.payload);
    });

    const unlistenCount = listen<number>("note-count", (event) => {
      setNoteCount(event.payload);
    });

    return () => {
      unlisten.then((fn) => fn());
      unlistenCount.then((fn) => fn());
    };
  }, []);

  function handleSelect(note: Note) {
    setSelectedId(note.id);
    setTitle(note.title);
    setContent(note.content);
    emit("note-viewed", { id: note.id });
  }

  function handleNew() {
    setSelectedId(null);
    setTitle("");
    setContent("");
  }

  async function handleSave() {
    if (!title.trim()) return;

    try {
      if (selectedId) {
        await invoke("update_note", { id: selectedId, title, content });
      } else {
        const note = await invoke<Note>("create_note", { title, content });
        setSelectedId(note.id);
      }
    } catch (err) {
      console.error("Save failed:", err);
    }
  }

  async function handleDelete() {
    if (!selectedId) return;

    try {
      await invoke("delete_note", { id: selectedId });
      handleNew();
    } catch (err) {
      console.error("Delete failed:", err);
    }
  }

  return (
    <div className="app">
      <div className="sidebar">
        <h2>Notes ({noteCount})</h2>
        <button onClick={handleNew}>+ New Note</button>
        <div className="note-list">
          {notes.map((note) => (
            <div
              key={note.id}
              className={`note-item ${note.id === selectedId ? "active" : ""}`}
              onClick={() => handleSelect(note)}
            >
              {note.title || "Untitled"}
            </div>
          ))}
        </div>
      </div>
      <div className="editor">
        <input
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="Note title"
        />
        <textarea
          value={content}
          onChange={(e) => setContent(e.target.value)}
          placeholder="Start writing..."
        />
        <div className="editor-actions">
          <button onClick={handleSave}>Save</button>
          {selectedNote && <button onClick={handleDelete}>Delete</button>}
        </div>
      </div>
    </div>
  );
}

export default App;
```

# Congratulations!

You've completed Phase 2! You now have a working Notes App and understand all core Tauri communication patterns:

- **Commands** (frontend -> backend) — request-response via `invoke` / `#[tauri::command]`
- **Backend-to-frontend events** — push notifications via `app.emit()` / `window.emit()`
- **Frontend-to-backend events** — fire-and-forget via `emit()` / `app.listen()`
- **Global vs window-specific events** — `app.emit()` broadcasts to all, `window.emit()` targets one
- **State management** — `tauri::State<T>` with `Mutex` for thread-safe shared data
- **File persistence** — saving/loading data with the app data directory

Next up: **Phase 3** — the Plugin System, where you'll use official plugins for dialogs, clipboard, storage, and more.
