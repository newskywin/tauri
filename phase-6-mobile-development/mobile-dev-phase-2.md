Build a cross-platform Todo app with SQLite storage, platform-adaptive UI, and mobile-specific plugins — running on macOS, iOS, and Android from a single codebase.

# Task 0: Project Setup — Add Dependencies

### Task
Starting from the `cross-todo` project created in Phase 1, add the dependencies needed for a Todo app with persistent storage.

- Install **`tauri-plugin-sql`** for SQLite database access
- Install the corresponding JavaScript bindings
- Configure the plugin in `tauri.conf.json` and capabilities
- Add the SQL plugin to the Tauri builder

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `cargo add tauri-plugin-sql --features sqlite` in the `src-tauri/` directory.
- Use `npm add @tauri-apps/plugin-sql` for the JS bindings.
- The plugin needs the `"sql:default"` permission in your capabilities file.
- Register the plugin with `.plugin(tauri_plugin_sql::Builder::new().build())`.

### Solution
1. Add the Rust dependency:
   ```bash
   cd src-tauri
   cargo add tauri-plugin-sql --features sqlite
   cd ..
   ```

2. Add the JavaScript bindings:
   ```bash
   npm add @tauri-apps/plugin-sql
   ```

3. Register the plugin in `src-tauri/src/lib.rs`:
   ```rust
   pub fn run() {
       tauri::Builder::default()
           .plugin(tauri_plugin_sql::Builder::default().build())
           .invoke_handler(tauri::generate_handler![get_platform, get_device_info])
           .run(tauri::generate_context!())
           .expect("error while running tauri application");
   }
   ```

4. Add permissions in `src-tauri/capabilities/default.json`:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "default",
     "description": "Default capabilities",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "sql:default"
     ]
   }
   ```

---

# Task 1: Initialize the SQLite Database

### Task
Create a database helper module in your React frontend that initializes a SQLite database and creates the **todos** table on app startup.

- Connect to a SQLite database named `todos.db`
- Create a `todos` table with columns: `id` (integer primary key), `title` (text), `completed` (boolean), `created_at` (text)
- Export a function that returns the database instance
- Call the initialization in your app's entry point

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Import `Database` from `@tauri-apps/plugin-sql`.
- Use `Database.load("sqlite:todos.db")` to open/create the database.
- Use `db.execute()` to run a `CREATE TABLE IF NOT EXISTS` statement.
- SQLite doesn't have a native boolean — use `INTEGER` (0/1) instead.

### Solution
1. Create `src/database.ts`:
   ```typescript
   import Database from "@tauri-apps/plugin-sql";

   let db: Database | null = null;

   export async function getDb(): Promise<Database> {
     if (db) return db;

     db = await Database.load("sqlite:todos.db");

     await db.execute(`
       CREATE TABLE IF NOT EXISTS todos (
         id INTEGER PRIMARY KEY AUTOINCREMENT,
         title TEXT NOT NULL,
         completed INTEGER NOT NULL DEFAULT 0,
         created_at TEXT NOT NULL DEFAULT (datetime('now'))
       )
     `);

     return db;
   }
   ```

2. In `src/App.tsx`, initialize the database on mount:
   ```tsx
   import { useEffect, useState } from "react";
   import { getDb } from "./database";

   function App() {
     const [ready, setReady] = useState(false);

     useEffect(() => {
       getDb().then(() => setReady(true));
     }, []);

     if (!ready) return <p>Loading...</p>;

     return <div><h1>Cross-Platform Todo</h1></div>;
   }

   export default App;
   ```

---

# Task 2: CRUD Operations for Todos

### Task
Implement the four CRUD operations for todos using the SQL plugin, and create a custom React hook to manage the todo list state.

- **Create**: Insert a new todo with a title
- **Read**: Fetch all todos, ordered by creation date (newest first)
- **Update**: Toggle a todo's completed status
- **Delete**: Remove a todo by ID
- Wrap everything in a `useTodos` hook

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `db.execute(query, bindValues)` for INSERT, UPDATE, DELETE — it returns `{ rowsAffected }`.
- Use `db.select<T[]>(query, bindValues)` for SELECT — it returns typed rows.
- Bind values are passed as an array: `db.execute("INSERT INTO todos (title) VALUES (?)", [title])`.
- In the hook, keep a `todos` state array and re-fetch after each mutation.

### Solution
1. Define the Todo type in `src/types.ts`:
   ```typescript
   export interface Todo {
     id: number;
     title: string;
     completed: number; // 0 or 1 (SQLite boolean)
     created_at: string;
   }
   ```

2. Create `src/useTodos.ts`:
   ```typescript
   import { useState, useEffect, useCallback } from "react";
   import { getDb } from "./database";
   import type { Todo } from "./types";

   export function useTodos() {
     const [todos, setTodos] = useState<Todo[]>([]);

     const fetchTodos = useCallback(async () => {
       const db = await getDb();
       const rows = await db.select<Todo[]>(
         "SELECT * FROM todos ORDER BY created_at DESC"
       );
       setTodos(rows);
     }, []);

     useEffect(() => {
       fetchTodos();
     }, [fetchTodos]);

     const addTodo = async (title: string) => {
       const db = await getDb();
       await db.execute("INSERT INTO todos (title) VALUES (?)", [title]);
       await fetchTodos();
     };

     const toggleTodo = async (id: number, completed: number) => {
       const db = await getDb();
       await db.execute("UPDATE todos SET completed = ? WHERE id = ?", [
         completed ? 0 : 1,
         id,
       ]);
       await fetchTodos();
     };

     const deleteTodo = async (id: number) => {
       const db = await getDb();
       await db.execute("DELETE FROM todos WHERE id = ?", [id]);
       await fetchTodos();
     };

     return { todos, addTodo, toggleTodo, deleteTodo };
   }
   ```

---

# Task 3: Build the Todo UI

### Task
Create the React UI for the Todo app with an input form and a scrollable todo list. The UI should work well on both desktop and mobile screen sizes.

- An input field with an "Add" button to create todos
- A list of todos showing title, completion status, and a delete button
- Completed todos should have a strikethrough style
- Use basic responsive CSS that works on both desktop and mobile viewports

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use a controlled `<input>` with `onSubmit` on a `<form>` to handle Enter key and button click.
- Use `useTodos()` hook for all data operations.
- For responsive layout, use `max-width` with `margin: auto` and relative units.
- Mobile webviews have smaller viewports — test with different window sizes.

### Solution
1. Create `src/TodoApp.tsx`:
   ```tsx
   import { useState, type FormEvent } from "react";
   import { useTodos } from "./useTodos";

   export function TodoApp() {
     const { todos, addTodo, toggleTodo, deleteTodo } = useTodos();
     const [title, setTitle] = useState("");

     const handleSubmit = async (e: FormEvent) => {
       e.preventDefault();
       const trimmed = title.trim();
       if (!trimmed) return;
       await addTodo(trimmed);
       setTitle("");
     };

     return (
       <div className="todo-app">
         <h1>Todo</h1>
         <form onSubmit={handleSubmit} className="todo-form">
           <input
             type="text"
             value={title}
             onChange={(e) => setTitle(e.target.value)}
             placeholder="What needs to be done?"
           />
           <button type="submit">Add</button>
         </form>
         <ul className="todo-list">
           {todos.map((todo) => (
             <li key={todo.id} className={todo.completed ? "completed" : ""}>
               <label>
                 <input
                   type="checkbox"
                   checked={!!todo.completed}
                   onChange={() => toggleTodo(todo.id, todo.completed)}
                 />
                 <span>{todo.title}</span>
               </label>
               <button onClick={() => deleteTodo(todo.id)} className="delete-btn">
                 ✕
               </button>
             </li>
           ))}
         </ul>
         {todos.length === 0 && <p className="empty">No todos yet. Add one above!</p>}
       </div>
     );
   }
   ```

2. Replace the contents of `src/App.css` with responsive styles:
   ```css
   .todo-app {
     max-width: 500px;
     margin: 0 auto;
     padding: 1rem;
     font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
   }

   .todo-app h1 {
     text-align: center;
     font-size: 1.8rem;
     margin-bottom: 1rem;
   }

   .todo-form {
     display: flex;
     gap: 0.5rem;
     margin-bottom: 1rem;
   }

   .todo-form input[type="text"] {
     flex: 1;
     padding: 0.6rem 0.8rem;
     font-size: 1rem;
     border: 1px solid #ccc;
     border-radius: 6px;
   }

   .todo-form button {
     padding: 0.6rem 1.2rem;
     font-size: 1rem;
     border: none;
     border-radius: 6px;
     background: #007aff;
     color: white;
     cursor: pointer;
   }

   .todo-list {
     list-style: none;
     padding: 0;
     margin: 0;
   }

   .todo-list li {
     display: flex;
     align-items: center;
     justify-content: space-between;
     padding: 0.6rem 0;
     border-bottom: 1px solid #eee;
   }

   .todo-list li label {
     display: flex;
     align-items: center;
     gap: 0.5rem;
     flex: 1;
     cursor: pointer;
   }

   .todo-list li.completed span {
     text-decoration: line-through;
     opacity: 0.5;
   }

   .delete-btn {
     background: none;
     border: none;
     color: #ff3b30;
     font-size: 1.1rem;
     cursor: pointer;
     padding: 0.2rem 0.5rem;
   }

   .empty {
     text-align: center;
     color: #999;
     margin-top: 2rem;
   }
   ```

3. Update `src/App.tsx` to use the component:
   ```tsx
   import { useEffect, useState } from "react";
   import { getDb } from "./database";
   import { TodoApp } from "./TodoApp";
   import "./App.css";

   function App() {
     const [ready, setReady] = useState(false);

     useEffect(() => {
       getDb().then(() => setReady(true));
     }, []);

     if (!ready) return <p style={{ textAlign: "center", padding: "2rem" }}>Loading...</p>;

     return <TodoApp />;
   }

   export default App;
   ```

---

# Task 4: Add Platform-Adaptive Header

### Task
Create a header component that adapts its appearance based on the platform. Mobile apps typically have different UI conventions than desktop apps.

- Show the platform name in the header (using the `get_platform` command from Phase 1)
- On **iOS**: add extra top padding to account for the status bar / Dynamic Island
- On **Android**: use Material-style coloring
- On **desktop**: use a compact header

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Call `invoke<string>("get_platform")` to detect the platform at runtime.
- iOS safe area can be handled with `env(safe-area-inset-top)` in CSS — this CSS environment variable is set by the iOS webview.
- Apply platform-specific CSS classes based on the detected platform.

### Solution
1. Create `src/Header.tsx`:
   ```tsx
   import { invoke } from "@tauri-apps/api/core";
   import { useState, useEffect } from "react";

   export function Header() {
     const [platform, setPlatform] = useState("");

     useEffect(() => {
       invoke<string>("get_platform").then(setPlatform);
     }, []);

     return (
       <header className={`app-header platform-${platform}`}>
         <h1>Todo</h1>
         <span className="platform-badge">{platform || "..."}</span>
       </header>
     );
   }
   ```

2. Add platform-adaptive styles to `src/App.css`:
   ```css
   .app-header {
     display: flex;
     justify-content: space-between;
     align-items: center;
     padding: 0.8rem 1rem;
     border-bottom: 1px solid #eee;
   }

   .app-header h1 {
     margin: 0;
     font-size: 1.4rem;
   }

   .platform-badge {
     font-size: 0.75rem;
     padding: 0.15rem 0.5rem;
     border-radius: 10px;
     background: #e0e0e0;
     color: #555;
   }

   /* iOS: respect safe area (notch / Dynamic Island) */
   .platform-ios {
     padding-top: calc(env(safe-area-inset-top, 0px) + 0.8rem);
   }

   /* Android: Material-style header */
   .platform-android {
     background: #6200ee;
     color: white;
   }

   .platform-android .platform-badge {
     background: rgba(255, 255, 255, 0.2);
     color: white;
   }

   /* Desktop: compact */
   .platform-macos,
   .platform-windows,
   .platform-linux {
     background: #f5f5f5;
   }
   ```

3. Add the viewport meta tag for mobile in `index.html`:
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
   ```
   The `viewport-fit=cover` is essential for iOS safe area insets to work.

4. Use the Header in `TodoApp.tsx`:
   ```tsx
   import { Header } from "./Header";

   export function TodoApp() {
     // ... existing code
     return (
       <div className="todo-app">
         <Header />
         {/* form and list below */}
       </div>
     );
   }
   ```

---

# Task 5: Add Haptic Feedback (Mobile-Only Feature)

### Task
Enhance the mobile experience by adding a Rust command that triggers **haptic feedback** when a todo is completed. This command should only do something on mobile — on desktop it's a no-op.

- Create a `haptic_feedback` Rust command
- On iOS, use platform-specific code to trigger haptic feedback
- On Android/desktop, make it a no-op (return without doing anything)
- Call it from the frontend when toggling a todo to completed

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- For now, implementing actual haptic feedback requires native (Swift/Kotlin) code via plugins, which is covered in expert topics. For this task, simulate it with a log message on mobile.
- Use `#[cfg(target_os = "ios")]` to conditionally compile iOS-specific code.
- The key learning here is the pattern: define a cross-platform command, use `cfg` for platform behavior.

### Solution
1. Add the command in `src-tauri/src/lib.rs`:
   ```rust
   #[tauri::command]
   fn haptic_feedback() {
       #[cfg(target_os = "ios")]
       {
           // In a real app, you'd call into Swift via a plugin for UIImpactFeedbackGenerator
           log::info!("iOS: haptic feedback triggered");
       }
       #[cfg(target_os = "android")]
       {
           // In a real app, you'd call into Kotlin for HapticFeedbackConstants
           log::info!("Android: haptic feedback triggered");
       }
       #[cfg(not(any(target_os = "ios", target_os = "android")))]
       {
           // No haptics on desktop — silent no-op
       }
   }
   ```

2. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![
       get_platform,
       get_device_info,
       haptic_feedback
   ])
   ```

3. Call it from `useTodos.ts` when completing a todo:
   ```typescript
   import { invoke } from "@tauri-apps/api/core";

   const toggleTodo = async (id: number, completed: number) => {
     const db = await getDb();
     await db.execute("UPDATE todos SET completed = ? WHERE id = ?", [
       completed ? 0 : 1,
       id,
     ]);
     // Trigger haptic when marking as completed
     if (!completed) {
       invoke("haptic_feedback").catch(() => {});
     }
     await fetchTodos();
   };
   ```

---

# Task 6: Add the Log Plugin for Mobile Debugging

### Task
Debugging on mobile is harder than desktop — you can't just open browser DevTools. Add the **Tauri log plugin** to see Rust-side logs from the mobile app.

- Install `tauri-plugin-log`
- Configure it to log to the system console (visible in Xcode console for iOS, Logcat for Android)
- Add log statements to your commands to verify they execute on mobile
- Test by running on a simulator and checking the logs

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `cargo add tauri-plugin-log` in `src-tauri/`.
- Register with `.plugin(tauri_plugin_log::Builder::new().build())`.
- Use the `log` crate macros (`log::info!`, `log::debug!`) in your Rust commands.
- iOS logs appear in Xcode's console pane; Android logs appear in `adb logcat`.

### Solution
1. Add the dependency:
   ```bash
   cd src-tauri
   cargo add tauri-plugin-log
   cargo add log  # for log macros
   cd ..
   ```

2. Register the plugin in `src-tauri/src/lib.rs` (add before other plugins):
   ```rust
   pub fn run() {
       tauri::Builder::default()
           .plugin(tauri_plugin_log::Builder::new().build())
           .plugin(tauri_plugin_sql::Builder::default().build())
           .invoke_handler(tauri::generate_handler![
               get_platform,
               get_device_info,
               haptic_feedback
           ])
           .run(tauri::generate_context!())
           .expect("error while running tauri application");
   }
   ```

3. Add log statements to your commands:
   ```rust
   #[tauri::command]
   fn get_platform() -> String {
       let platform = std::env::consts::OS.to_string();
       log::info!("get_platform called, returning: {}", platform);
       platform
   }
   ```

4. View logs:
   - **iOS**: In Xcode, look at the Console output while the simulator is running. Or run `cargo tauri ios dev` and watch the terminal output.
   - **Android**: Use `adb logcat` or view Logcat in Android Studio:
     ```bash
     adb logcat | grep -i "tauri"
     ```

---

# Task 7: Test on All Platforms

### Task
Run the complete Todo app on **desktop**, **iOS simulator**, and **Android emulator**. Verify that:

- The database persists todos across app restarts on each platform
- The platform-adaptive header displays correctly
- Adding, completing, and deleting todos works on all platforms
- The UI is usable on mobile screen sizes (touch targets are large enough)

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Run each platform with its respective dev command.
- To test persistence, add a todo, close the app completely, reopen it, and verify the todo is still there.
- On mobile, ensure buttons and checkboxes are at least 44x44 points for comfortable tapping (Apple's minimum recommended touch target).

### Solution
1. Test on desktop:
   ```bash
   cargo tauri dev
   ```
   Add a few todos, toggle some as completed, delete one. Close and reopen the app to verify persistence.

2. Test on iOS:
   ```bash
   cargo tauri ios dev
   ```
   Verify: safe area padding on the header, todo interactions work with taps, data persists after restarting the simulator app.

3. Test on Android:
   ```bash
   cargo tauri android dev
   ```
   Verify: Material-style header, todo interactions work, data persists.

4. If touch targets feel too small on mobile, increase the padding in your CSS:
   ```css
   /* Ensure comfortable touch targets on mobile */
   .todo-list li {
     padding: 0.8rem 0;
     min-height: 44px;
   }

   .todo-form input[type="text"],
   .todo-form button {
     min-height: 44px;
   }
   ```

---

# Task 8: Phase Summary — Full Project Review

### Task
Review the complete Cross-Platform Todo app. Verify your files match the full solution below.

### Solution

**`src-tauri/src/lib.rs`:**
```rust
#[tauri::command]
fn get_platform() -> String {
    let platform = std::env::consts::OS.to_string();
    log::info!("get_platform called, returning: {}", platform);
    platform
}

#[tauri::command]
fn get_device_info() -> String {
    #[cfg(target_os = "macos")]
    {
        "macOS Desktop".to_string()
    }
    #[cfg(target_os = "windows")]
    {
        "Windows Desktop".to_string()
    }
    #[cfg(target_os = "linux")]
    {
        "Linux Desktop".to_string()
    }
    #[cfg(target_os = "ios")]
    {
        "iOS Device".to_string()
    }
    #[cfg(target_os = "android")]
    {
        "Android Device".to_string()
    }
}

#[tauri::command]
fn haptic_feedback() {
    #[cfg(target_os = "ios")]
    {
        log::info!("iOS: haptic feedback triggered");
    }
    #[cfg(target_os = "android")]
    {
        log::info!("Android: haptic feedback triggered");
    }
    #[cfg(not(any(target_os = "ios", target_os = "android")))]
    {
        // No haptics on desktop
    }
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_log::Builder::new().build())
        .plugin(tauri_plugin_sql::Builder::default().build())
        .invoke_handler(tauri::generate_handler![
            get_platform,
            get_device_info,
            haptic_feedback
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src-tauri/capabilities/default.json`:**
```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "default",
  "description": "Default capabilities for the Todo app",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "sql:default"
  ]
}
```

**`src/database.ts`:**
```typescript
import Database from "@tauri-apps/plugin-sql";

let db: Database | null = null;

export async function getDb(): Promise<Database> {
  if (db) return db;

  db = await Database.load("sqlite:todos.db");

  await db.execute(`
    CREATE TABLE IF NOT EXISTS todos (
      id INTEGER PRIMARY KEY AUTOINCREMENT,
      title TEXT NOT NULL,
      completed INTEGER NOT NULL DEFAULT 0,
      created_at TEXT NOT NULL DEFAULT (datetime('now'))
    )
  `);

  return db;
}
```

**`src/types.ts`:**
```typescript
export interface Todo {
  id: number;
  title: string;
  completed: number;
  created_at: string;
}
```

**`src/useTodos.ts`:**
```typescript
import { useState, useEffect, useCallback } from "react";
import { invoke } from "@tauri-apps/api/core";
import { getDb } from "./database";
import type { Todo } from "./types";

export function useTodos() {
  const [todos, setTodos] = useState<Todo[]>([]);

  const fetchTodos = useCallback(async () => {
    const db = await getDb();
    const rows = await db.select<Todo[]>(
      "SELECT * FROM todos ORDER BY created_at DESC"
    );
    setTodos(rows);
  }, []);

  useEffect(() => {
    fetchTodos();
  }, [fetchTodos]);

  const addTodo = async (title: string) => {
    const db = await getDb();
    await db.execute("INSERT INTO todos (title) VALUES (?)", [title]);
    await fetchTodos();
  };

  const toggleTodo = async (id: number, completed: number) => {
    const db = await getDb();
    await db.execute("UPDATE todos SET completed = ? WHERE id = ?", [
      completed ? 0 : 1,
      id,
    ]);
    if (!completed) {
      invoke("haptic_feedback").catch(() => {});
    }
    await fetchTodos();
  };

  const deleteTodo = async (id: number) => {
    const db = await getDb();
    await db.execute("DELETE FROM todos WHERE id = ?", [id]);
    await fetchTodos();
  };

  return { todos, addTodo, toggleTodo, deleteTodo };
}
```

**`src/Header.tsx`:**
```tsx
import { invoke } from "@tauri-apps/api/core";
import { useState, useEffect } from "react";

export function Header() {
  const [platform, setPlatform] = useState("");

  useEffect(() => {
    invoke<string>("get_platform").then(setPlatform);
  }, []);

  return (
    <header className={`app-header platform-${platform}`}>
      <h1>Todo</h1>
      <span className="platform-badge">{platform || "..."}</span>
    </header>
  );
}
```

**`src/TodoApp.tsx`:**
```tsx
import { useState, type FormEvent } from "react";
import { useTodos } from "./useTodos";
import { Header } from "./Header";

export function TodoApp() {
  const { todos, addTodo, toggleTodo, deleteTodo } = useTodos();
  const [title, setTitle] = useState("");

  const handleSubmit = async (e: FormEvent) => {
    e.preventDefault();
    const trimmed = title.trim();
    if (!trimmed) return;
    await addTodo(trimmed);
    setTitle("");
  };

  return (
    <div className="todo-app">
      <Header />
      <form onSubmit={handleSubmit} className="todo-form">
        <input
          type="text"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="What needs to be done?"
        />
        <button type="submit">Add</button>
      </form>
      <ul className="todo-list">
        {todos.map((todo) => (
          <li key={todo.id} className={todo.completed ? "completed" : ""}>
            <label>
              <input
                type="checkbox"
                checked={!!todo.completed}
                onChange={() => toggleTodo(todo.id, todo.completed)}
              />
              <span>{todo.title}</span>
            </label>
            <button onClick={() => deleteTodo(todo.id)} className="delete-btn">
              ✕
            </button>
          </li>
        ))}
      </ul>
      {todos.length === 0 && <p className="empty">No todos yet. Add one above!</p>}
    </div>
  );
}
```

**`src/App.tsx`:**
```tsx
import { useEffect, useState } from "react";
import { getDb } from "./database";
import { TodoApp } from "./TodoApp";
import "./App.css";

function App() {
  const [ready, setReady] = useState(false);

  useEffect(() => {
    getDb().then(() => setReady(true));
  }, []);

  if (!ready) return <p style={{ textAlign: "center", padding: "2rem" }}>Loading...</p>;

  return <TodoApp />;
}

export default App;
```

**`src/App.css`:**
```css
.todo-app {
  max-width: 500px;
  margin: 0 auto;
  padding: 1rem;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.8rem 1rem;
  border-bottom: 1px solid #eee;
  margin-bottom: 1rem;
}

.app-header h1 {
  margin: 0;
  font-size: 1.4rem;
}

.platform-badge {
  font-size: 0.75rem;
  padding: 0.15rem 0.5rem;
  border-radius: 10px;
  background: #e0e0e0;
  color: #555;
}

.platform-ios {
  padding-top: calc(env(safe-area-inset-top, 0px) + 0.8rem);
}

.platform-android {
  background: #6200ee;
  color: white;
}

.platform-android .platform-badge {
  background: rgba(255, 255, 255, 0.2);
  color: white;
}

.platform-macos,
.platform-windows,
.platform-linux {
  background: #f5f5f5;
}

.todo-form {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.todo-form input[type="text"] {
  flex: 1;
  padding: 0.6rem 0.8rem;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 6px;
  min-height: 44px;
}

.todo-form button {
  padding: 0.6rem 1.2rem;
  font-size: 1rem;
  border: none;
  border-radius: 6px;
  background: #007aff;
  color: white;
  cursor: pointer;
  min-height: 44px;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-list li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.8rem 0;
  min-height: 44px;
  border-bottom: 1px solid #eee;
}

.todo-list li label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex: 1;
  cursor: pointer;
}

.todo-list li.completed span {
  text-decoration: line-through;
  opacity: 0.5;
}

.delete-btn {
  background: none;
  border: none;
  color: #ff3b30;
  font-size: 1.1rem;
  cursor: pointer;
  padding: 0.2rem 0.5rem;
}

.empty {
  text-align: center;
  color: #999;
  margin-top: 2rem;
}
```

# Congratulations on completing Phase 2!
You've built a full **cross-platform Todo app** that runs on macOS, iOS, and Android from a single codebase. You learned how to use **SQLite** for persistent storage via `tauri-plugin-sql`, write **platform-adaptive UI** with CSS and runtime detection, use **conditional compilation** (`#[cfg]`) for platform-specific Rust code, and debug mobile apps with the **log plugin**. You now have a solid foundation for building real-world Tauri mobile applications!
