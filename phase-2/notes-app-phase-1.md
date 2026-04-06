# Phase 2-1: Commands & State Management — Notes App Backend

Build the Rust backend for a Notes App, learning Tauri commands, argument passing, return values, state management, error handling, and async commands.

---

# Task 0: Project Setup

### Task

Create a new Tauri + React + TypeScript project for the Notes App. Run the following inside your workspace:

```bash
npm create tauri-app@latest notes-app -- --template react-ts
cd notes-app
npm install
```

Verify everything works:

```bash
npm run tauri dev
```

You should see a Tauri window with the default React template. Once confirmed, clean up `src/App.tsx` to just render a simple heading:

```tsx
function App() {
  return <h1>Notes App</h1>;
}
export default App;
```

Also add `serde` with the `derive` feature to your Rust dependencies — you'll need it throughout this phase:

```bash
cd src-tauri
cargo add serde --features derive
```

Familiarize yourself with the key files:
- `src-tauri/src/lib.rs` — Rust entry point where commands are registered
- `src-tauri/tauri.conf.json` — app configuration
- `src-tauri/capabilities/default.json` — permission definitions

---

# Task 1: Your First Tauri Command

### Task

Define a Rust command that takes a `name` argument and returns a greeting string. Then call it from the React frontend.

In `src-tauri/src/lib.rs`:
- Create a function `greet` annotated with `#[tauri::command]` that takes `name: &str` and returns a `String`
- Register it with `tauri::generate_handler!`

In `src/App.tsx`:
- Add a text input and button
- On click, invoke the `greet` command and display the result

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `#[tauri::command]` attribute macro to mark a function as a Tauri command
- Register commands with `.invoke_handler(tauri::generate_handler![greet])` on the Builder
- On the frontend, import `invoke` from `@tauri-apps/api/core`
- Call `await invoke('greet', { name: 'World' })` — argument names must match the Rust function parameters

### Solution

1. Open `src-tauri/src/lib.rs`. Add the command function above the `run` function:
   ```rust
   #[tauri::command]
   fn greet(name: &str) -> String {
       format!("Hello, {}! Welcome to Notes App.", name)
   }
   ```

2. Register the command in the builder chain inside the `run` function:
   ```rust
   .invoke_handler(tauri::generate_handler![greet])
   ```

3. Open `src/App.tsx` and replace the content:
   ```tsx
   import { useState } from "react";
   import { invoke } from "@tauri-apps/api/core";

   function App() {
     const [name, setName] = useState("");
     const [greeting, setGreeting] = useState("");

     async function handleGreet() {
       const result = await invoke<string>("greet", { name });
       setGreeting(result);
     }

     return (
       <div>
         <h1>Notes App</h1>
         <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Your name" />
         <button onClick={handleGreet}>Greet</button>
         {greeting && <p>{greeting}</p>}
       </div>
     );
   }
   export default App;
   ```

4. Run `npm run tauri dev`, type a name, and click Greet. You should see the greeting from Rust.

---

# Task 2: Note Struct & Create Command

### Task

Define a `Note` struct in Rust and a `create_note` command. This introduces **serde serialization** — the mechanism Tauri uses to pass structured data between Rust and JavaScript.

In `src-tauri/src/lib.rs`:
- Define a `Note` struct with fields: `id` (String), `title` (String), `content` (String), `created_at` (String)
- Derive `Serialize`, `Deserialize`, and `Clone` for it
- Create a `create_note` command that takes `title: String` and `content: String`, and returns a `Note`
- For the `id`, use a simple timestamp string (e.g., from `std::time::SystemTime`)
- For `created_at`, use a human-readable timestamp
- Register the new command

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Add `use serde::{Serialize, Deserialize};` at the top
- Derive both `Serialize` and `Deserialize` on the struct — `Serialize` is needed to send data to the frontend, `Deserialize` to receive data from it
- Use `SystemTime::now().duration_since(UNIX_EPOCH)` for generating a unique ID
- Don't forget to add the new command to `tauri::generate_handler!`

### Solution

1. At the top of `src-tauri/src/lib.rs`, add the imports:
   ```rust
   use serde::{Deserialize, Serialize};
   use std::time::{SystemTime, UNIX_EPOCH};
   ```

2. Define the `Note` struct:
   ```rust
   #[derive(Debug, Clone, Serialize, Deserialize)]
   struct Note {
       id: String,
       title: String,
       content: String,
       created_at: String,
   }
   ```

3. Add the `create_note` command:
   ```rust
   #[tauri::command]
   fn create_note(title: String, content: String) -> Note {
       let timestamp = SystemTime::now()
           .duration_since(UNIX_EPOCH)
           .unwrap()
           .as_millis();

       Note {
           id: timestamp.to_string(),
           title,
           content,
           created_at: timestamp.to_string(),
       }
   }
   ```

4. Update the handler registration to include both commands:
   ```rust
   .invoke_handler(tauri::generate_handler![greet, create_note])
   ```

---

# Task 3: State Management with `tauri::State`

### Task

Right now `create_note` returns a note but doesn't store it anywhere. Introduce **Tauri state management** to persist notes in memory across commands.

In `src-tauri/src/lib.rs`:
- Define an `AppState` struct containing a `Mutex<Vec<Note>>`
- Register the state with `.manage()` on the Builder
- Update `create_note` to accept `State<AppState>` and push the new note into the vector
- Create a `list_notes` command that returns all stored notes

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Import `std::sync::Mutex` and `tauri::State`
- Wrap the `Vec<Note>` in a `Mutex` for thread-safe access — Tauri commands can be called from multiple threads
- Access state in a command by adding a parameter: `state: State<'_, AppState>`
- Lock the mutex with `state.notes.lock().unwrap()` to read or write
- Initialize state with `.manage(AppState { notes: Mutex::new(vec![]) })` before `.invoke_handler()`

### Solution

1. Add the imports at the top of `src-tauri/src/lib.rs`:
   ```rust
   use std::sync::Mutex;
   use tauri::State;
   ```

2. Define the app state struct:
   ```rust
   struct AppState {
       notes: Mutex<Vec<Note>>,
   }
   ```

3. Update `create_note` to accept and use state:
   ```rust
   #[tauri::command]
   fn create_note(title: String, content: String, state: State<'_, AppState>) -> Note {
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

       state.notes.lock().unwrap().push(note.clone());
       note
   }
   ```

4. Add the `list_notes` command:
   ```rust
   #[tauri::command]
   fn list_notes(state: State<'_, AppState>) -> Vec<Note> {
       state.notes.lock().unwrap().clone()
   }
   ```

5. Register the state and update the handler in the `run` function:
   ```rust
   tauri::Builder::default()
       .manage(AppState {
           notes: Mutex::new(vec![]),
       })
       .invoke_handler(tauri::generate_handler![greet, create_note, list_notes])
   ```

---

# Task 4: Get, Update & Delete with Error Handling

### Task

Add `get_note`, `update_note`, and `delete_note` commands. These commands can fail (e.g., note not found), so you'll implement a **custom error type** that works with Tauri's IPC.

In `src-tauri/src/lib.rs`:
- Add the `thiserror` crate: `cargo add thiserror` (inside `src-tauri/`)
- Define a custom `Error` enum with a `NotFound(String)` variant using `thiserror`
- Implement `Serialize` for the error (Tauri requires errors to be serializable)
- Create `get_note(id)` that returns `Result<Note, Error>`
- Create `update_note(id, title, content)` that returns `Result<Note, Error>`
- Create `delete_note(id)` that returns `Result<(), Error>`
- Register all new commands

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Tauri requires command return errors to implement `Serialize` — you must manually implement it since `thiserror` doesn't do this
- A simple `Serialize` impl: serialize the error's `Display` string with `serializer.serialize_str(self.to_string().as_str())`
- Define a type alias `type Result<T> = std::result::Result<T, Error>` for convenience
- Use `.iter().position()` to find a note by id in the vector, then use index-based access to update/remove

### Solution

1. Inside `src-tauri/`, add the thiserror dependency:
   ```bash
   cargo add thiserror
   ```

2. Define the error type in `src-tauri/src/lib.rs`:
   ```rust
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
   ```

3. Add the `get_note` command:
   ```rust
   #[tauri::command]
   fn get_note(id: String, state: State<'_, AppState>) -> Result<Note, Error> {
       let notes = state.notes.lock().unwrap();
       notes
           .iter()
           .find(|n| n.id == id)
           .cloned()
           .ok_or(Error::NotFound(id))
   }
   ```

4. Add the `update_note` command:
   ```rust
   #[tauri::command]
   fn update_note(
       id: String,
       title: String,
       content: String,
       state: State<'_, AppState>,
   ) -> Result<Note, Error> {
       let mut notes = state.notes.lock().unwrap();
       let note = notes
           .iter_mut()
           .find(|n| n.id == id)
           .ok_or(Error::NotFound(id))?;

       note.title = title;
       note.content = content;
       Ok(note.clone())
   }
   ```

5. Add the `delete_note` command:
   ```rust
   #[tauri::command]
   fn delete_note(id: String, state: State<'_, AppState>) -> Result<(), Error> {
       let mut notes = state.notes.lock().unwrap();
       let pos = notes
           .iter()
           .position(|n| n.id == id)
           .ok_or(Error::NotFound(id))?;

       notes.remove(pos);
       Ok(())
   }
   ```

6. Register all commands:
   ```rust
   .invoke_handler(tauri::generate_handler![
       greet,
       create_note,
       list_notes,
       get_note,
       update_note,
       delete_note,
   ])
   ```

---

# Task 5: Async Commands

### Task

So far all commands are synchronous — they block the main thread while executing. Convert your commands to **async** to avoid freezing the UI during long operations.

In `src-tauri/src/lib.rs`:
- Convert `create_note`, `list_notes`, `get_note`, `update_note`, and `delete_note` to async commands
- Simulate a slow operation in `create_note` using `tokio::time::sleep` to observe the non-blocking behavior

Key insight: when a command is async, Tauri runs it on a separate thread pool automatically. The frontend `invoke()` call already returns a Promise, so no frontend changes are needed.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Simply add `async` to the function signature — Tauri handles the rest
- For `State` access in async commands, you cannot hold a `MutexGuard` across `.await` points — lock, do your work, and drop the guard before awaiting
- A simple pattern: wrap the synchronous state access in a block `{ let mut notes = state.notes.lock().unwrap(); /* work */ }` then await after the block
- Add `tokio` as a dependency if you want to use `tokio::time::sleep`

### Solution

1. Converting a command to async is straightforward. Here's `create_note` as an example with a simulated delay:
   ```rust
   #[tauri::command]
   async fn create_note(
       title: String,
       content: String,
       state: State<'_, AppState>,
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

       // Simulate slow I/O (remove in production)
       // tokio::time::sleep(std::time::Duration::from_secs(1)).await;

       state.notes.lock().unwrap().push(note.clone());
       Ok(note)
   }
   ```

2. Here's `list_notes` as async:
   ```rust
   #[tauri::command]
   async fn list_notes(state: State<'_, AppState>) -> Result<Vec<Note>, Error> {
       let notes = state.notes.lock().unwrap().clone();
       Ok(notes)
   }
   ```

3. Apply the same `async` pattern to `get_note`, `update_note`, and `delete_note`. The key change is adding `async` to the signature and wrapping the return in `Result`.

4. **Important**: no changes needed on the frontend — `invoke()` already returns a `Promise`, so `await invoke(...)` works the same for both sync and async commands.

---

# Task 6: Phase Summary — Full Backend Review

### Task

You've built the complete Rust backend for the Notes App! Review the full `src-tauri/src/lib.rs` below to verify your code. This is a checkpoint — compare your work against the complete solution.

### Solution

```rust
use serde::{Deserialize, Serialize};
use std::sync::Mutex;
use std::time::{SystemTime, UNIX_EPOCH};
use tauri::State;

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

#[tauri::command]
fn greet(name: &str) -> String {
    format!("Hello, {}! Welcome to Notes App.", name)
}

#[tauri::command]
async fn create_note(
    title: String,
    content: String,
    state: State<'_, AppState>,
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

    state.notes.lock().unwrap().push(note.clone());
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
) -> Result<Note, Error> {
    let mut notes = state.notes.lock().unwrap();
    let note = notes
        .iter_mut()
        .find(|n| n.id == id)
        .ok_or(Error::NotFound(id))?;

    note.title = title;
    note.content = content;
    Ok(note.clone())
}

#[tauri::command]
async fn delete_note(id: String, state: State<'_, AppState>) -> Result<(), Error> {
    let mut notes = state.notes.lock().unwrap();
    let pos = notes
        .iter()
        .position(|n| n.id == id)
        .ok_or(Error::NotFound(id))?;

    notes.remove(pos);
    Ok(())
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .manage(AppState {
            notes: Mutex::new(vec![]),
        })
        .plugin(tauri_plugin_shell::init())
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

# Congratulations!

You've completed Phase 2-1! You now understand:
- **Commands** — defining, registering, and calling Rust functions from the frontend
- **Serialization** — passing structured data (structs) across the IPC bridge with serde
- **State management** — sharing mutable data across commands with `tauri::State` and `Mutex`
- **Error handling** — custom error types with `thiserror` that serialize for the frontend
- **Async commands** — non-blocking command execution

Next up: **Phase 2-2** — wiring up the React frontend, adding events for real-time updates, and persisting notes to the file system.
