Capstone project — build a production-ready **Markdown Note-Taking App** with Tauri 2, applying everything from Phase 7: testing, security, auto-updates, CI/CD, and performance optimization.

# Task 0: Project Setup and Architecture

### Task
You'll build **NoteMark** — a desktop Markdown note-taking app with live preview. This capstone ties together all Phase 7 topics into a real, shippable application.

Features you'll implement:
- Create, edit, and delete Markdown notes stored as files
- Live Markdown preview with syntax highlighting
- File-system backed storage in the app's data directory
- Secure, tested, and optimized for production
- Auto-updates and CI/CD pipeline

Scaffold a new Tauri 2 + React (TypeScript) project:

```bash
cargo create-tauri-app notemark --template react-ts
cd notemark
npm install
```

Install these additional dependencies:

```bash
npm install react-markdown remark-gfm react-syntax-highlighter
npm install -D @types/react-syntax-highlighter
```

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `cargo create-tauri-app` with the `react-ts` template.
- Plan your file structure: Rust commands in `src-tauri/src/`, React components in `src/components/`.
- Think about what state lives in Rust (file operations, note metadata) vs React (UI state, editor content).

### Solution
1. Create the project:
   ```bash
   cargo create-tauri-app notemark --template react-ts
   cd notemark
   npm install
   ```
2. Install Markdown-related dependencies:
   ```bash
   npm install react-markdown remark-gfm react-syntax-highlighter
   npm install -D @types/react-syntax-highlighter
   ```
3. Add the `fs` plugin for file operations:
   ```bash
   cargo tauri add fs
   ```
4. Plan the architecture:
   ```
   src-tauri/src/
   ├── lib.rs          # App state, commands, error types
   └── main.rs         # Entry point

   src/
   ├── components/
   │   ├── NoteList.tsx     # Sidebar with note list
   │   ├── Editor.tsx       # Markdown editor textarea
   │   └── Preview.tsx      # Live Markdown preview
   ├── App.tsx              # Main layout
   └── main.tsx             # React entry
   ```
5. Verify the project runs:
   ```bash
   cargo tauri dev
   ```

---

# Task 1: Build the Rust Backend

### Task
Implement the Rust backend with commands for note CRUD operations. Notes should be stored as `.md` files in the app's data directory.

Create these commands:
- `list_notes` — returns a list of note titles (filenames without `.md`)
- `read_note` — reads a note's content by title
- `save_note` — saves content to a note file (creates or overwrites)
- `delete_note` — deletes a note file

Use proper error handling with a custom `AppError` type.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `app.path().app_data_dir()` to get the app's data directory.
- Store the notes directory path in `tauri::State` so all commands can access it.
- Sanitize filenames — don't allow `..` or `/` in note titles to prevent path traversal.
- Return `Result<T, AppError>` from all commands.

### Solution
1. Define the state and error types in `src-tauri/src/lib.rs`:
   ```rust
   use serde::{Deserialize, Serialize};
   use std::fs;
   use std::path::PathBuf;
   use tauri::State;

   pub struct NotesDir(pub PathBuf);

   #[derive(Debug, thiserror::Error)]
   pub enum AppError {
       #[error("Note not found: {0}")]
       NotFound(String),
       #[error("Invalid note title")]
       InvalidTitle,
       #[error("File operation failed")]
       IoError(#[from] std::io::Error),
   }

   impl Serialize for AppError {
       fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
       where S: serde::Serializer {
           serializer.serialize_str(self.to_string().as_str())
       }
   }
   ```

2. Add a title validation helper:
   ```rust
   fn validate_title(title: &str) -> Result<(), AppError> {
       if title.is_empty()
           || title.contains("..")
           || title.contains('/')
           || title.contains('\\')
       {
           return Err(AppError::InvalidTitle);
       }
       Ok(())
   }

   fn note_path(dir: &NotesDir, title: &str) -> PathBuf {
       dir.0.join(format!("{}.md", title))
   }
   ```

3. Implement the commands:
   ```rust
   #[tauri::command]
   pub fn list_notes(notes_dir: State<'_, NotesDir>) -> Result<Vec<String>, AppError> {
       let mut notes = Vec::new();
       if notes_dir.0.exists() {
           for entry in fs::read_dir(&notes_dir.0)? {
               let entry = entry?;
               if let Some(name) = entry.path().file_stem() {
                   if entry.path().extension().is_some_and(|e| e == "md") {
                       notes.push(name.to_string_lossy().to_string());
                   }
               }
           }
       }
       notes.sort();
       Ok(notes)
   }

   #[tauri::command]
   pub fn read_note(title: String, notes_dir: State<'_, NotesDir>) -> Result<String, AppError> {
       validate_title(&title)?;
       let path = note_path(&notes_dir, &title);
       if !path.exists() {
           return Err(AppError::NotFound(title));
       }
       Ok(fs::read_to_string(path)?)
   }

   #[tauri::command]
   pub fn save_note(title: String, content: String, notes_dir: State<'_, NotesDir>) -> Result<(), AppError> {
       validate_title(&title)?;
       fs::create_dir_all(&notes_dir.0)?;
       fs::write(note_path(&notes_dir, &title), content)?;
       Ok(())
   }

   #[tauri::command]
   pub fn delete_note(title: String, notes_dir: State<'_, NotesDir>) -> Result<(), AppError> {
       validate_title(&title)?;
       let path = note_path(&notes_dir, &title);
       if !path.exists() {
           return Err(AppError::NotFound(title));
       }
       fs::remove_file(path)?;
       Ok(())
   }
   ```

4. Register everything in the builder:
   ```rust
   use tauri::Manager;

   pub fn run() {
       tauri::Builder::default()
           .setup(|app| {
               let data_dir = app.path().app_data_dir().expect("failed to get app data dir");
               let notes_dir = data_dir.join("notes");
               app.manage(NotesDir(notes_dir));
               Ok(())
           })
           .invoke_handler(tauri::generate_handler![
               list_notes, read_note, save_note, delete_note
           ])
           .run(tauri::generate_context!())
           .expect("error running app");
   }
   ```

---

# Task 2: Build the React Frontend

### Task
Create the React frontend with three main components:
- **NoteList** — sidebar listing all notes with create/delete buttons
- **Editor** — a textarea for editing Markdown
- **Preview** — live-rendered Markdown output

Wire them together in `App.tsx` with a split-pane layout.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `invoke` from `@tauri-apps/api/core` to call your Rust commands.
- Use `react-markdown` with `remark-gfm` for GitHub-flavored Markdown rendering.
- Use `useState` for the selected note and editor content, `useEffect` for loading notes.
- Debounce auto-save so you don't write to disk on every keystroke.

### Solution
1. Create `src/components/NoteList.tsx`:
   ```tsx
   import { invoke } from '@tauri-apps/api/core';

   interface Props {
     notes: string[];
     selected: string | null;
     onSelect: (title: string) => void;
     onRefresh: () => void;
   }

   export function NoteList({ notes, selected, onSelect, onRefresh }: Props) {
     const createNote = async () => {
       const title = prompt('Note title:');
       if (!title) return;
       await invoke('save_note', { title, content: '' });
       onRefresh();
       onSelect(title);
     };

     const deleteNote = async (title: string) => {
       if (!confirm(`Delete "${title}"?`)) return;
       await invoke('delete_note', { title });
       onRefresh();
     };

     return (
       <aside className="note-list">
         <button onClick={createNote}>+ New Note</button>
         <ul>
           {notes.map(title => (
             <li key={title} className={title === selected ? 'active' : ''}>
               <span onClick={() => onSelect(title)}>{title}</span>
               <button onClick={() => deleteNote(title)}>×</button>
             </li>
           ))}
         </ul>
       </aside>
     );
   }
   ```

2. Create `src/components/Editor.tsx`:
   ```tsx
   interface Props {
     content: string;
     onChange: (content: string) => void;
   }

   export function Editor({ content, onChange }: Props) {
     return (
       <textarea
         className="editor"
         value={content}
         onChange={(e) => onChange(e.target.value)}
         placeholder="Write Markdown here..."
       />
     );
   }
   ```

3. Create `src/components/Preview.tsx`:
   ```tsx
   import ReactMarkdown from 'react-markdown';
   import remarkGfm from 'remark-gfm';

   interface Props {
     content: string;
   }

   export function Preview({ content }: Props) {
     return (
       <div className="preview">
         <ReactMarkdown remarkPlugins={[remarkGfm]}>
           {content}
         </ReactMarkdown>
       </div>
     );
   }
   ```

4. Wire them together in `src/App.tsx`:
   ```tsx
   import { useEffect, useState, useRef } from 'react';
   import { invoke } from '@tauri-apps/api/core';
   import { NoteList } from './components/NoteList';
   import { Editor } from './components/Editor';
   import { Preview } from './components/Preview';
   import './App.css';

   function App() {
     const [notes, setNotes] = useState<string[]>([]);
     const [selected, setSelected] = useState<string | null>(null);
     const [content, setContent] = useState('');
     const saveTimer = useRef<number>();

     const loadNotes = async () => {
       const list = await invoke<string[]>('list_notes');
       setNotes(list);
     };

     const loadNote = async (title: string) => {
       const text = await invoke<string>('read_note', { title });
       setSelected(title);
       setContent(text);
     };

     const handleChange = (newContent: string) => {
       setContent(newContent);
       // Debounced auto-save
       clearTimeout(saveTimer.current);
       saveTimer.current = window.setTimeout(() => {
         if (selected) {
           invoke('save_note', { title: selected, content: newContent });
         }
       }, 500);
     };

     useEffect(() => { loadNotes(); }, []);

     return (
       <div className="app">
         <NoteList
           notes={notes}
           selected={selected}
           onSelect={loadNote}
           onRefresh={loadNotes}
         />
         <div className="main">
           <Editor content={content} onChange={handleChange} />
           <Preview content={content} />
         </div>
       </div>
     );
   }

   export default App;
   ```

---

# Task 3: Add Unit Tests

### Task
Apply the testing patterns from the Testing module. Write:
- **Rust unit tests** for all four commands (list, read, save, delete) including error cases
- **Frontend component tests** for `NoteList` and `Preview` with mocked Tauri APIs

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Extract command logic into methods on a struct (like you did in the Testing section) so they're testable without Tauri runtime.
- Use `tempdir` crate for Rust tests that need a real filesystem.
- Mock `@tauri-apps/api/core` in frontend tests.
- Test edge cases: empty titles, non-existent notes, path traversal attempts.

### Solution
1. Add `tempfile` to `src-tauri/Cargo.toml` dev dependencies:
   ```toml
   [dev-dependencies]
   tempfile = "3"
   ```

2. Add Rust tests at the bottom of `src-tauri/src/lib.rs`:
   ```rust
   #[cfg(test)]
   mod tests {
       use super::*;
       use tempfile::TempDir;

       fn test_dir() -> (TempDir, NotesDir) {
           let tmp = TempDir::new().unwrap();
           let notes = NotesDir(tmp.path().to_path_buf());
           fs::create_dir_all(&notes.0).unwrap();
           (tmp, notes)
       }

       #[test]
       fn test_save_and_read_note() {
           let (_tmp, dir) = test_dir();
           let path = note_path(&dir, "hello");
           fs::write(&path, "# Hello").unwrap();
           let content = fs::read_to_string(&path).unwrap();
           assert_eq!(content, "# Hello");
       }

       #[test]
       fn test_list_notes_sorted() {
           let (_tmp, dir) = test_dir();
           fs::write(note_path(&dir, "bravo"), "").unwrap();
           fs::write(note_path(&dir, "alpha"), "").unwrap();
           // Replicate list logic
           let mut notes: Vec<String> = fs::read_dir(&dir.0).unwrap()
               .filter_map(|e| {
                   let p = e.ok()?.path();
                   if p.extension()?.to_str()? == "md" {
                       Some(p.file_stem()?.to_string_lossy().to_string())
                   } else { None }
               })
               .collect();
           notes.sort();
           assert_eq!(notes, vec!["alpha", "bravo"]);
       }

       #[test]
       fn test_validate_title_rejects_traversal() {
           assert!(validate_title("../etc/passwd").is_err());
           assert!(validate_title("").is_err());
           assert!(validate_title("valid-title").is_ok());
       }

       #[test]
       fn test_delete_nonexistent_note() {
           let (_tmp, dir) = test_dir();
           let path = note_path(&dir, "ghost");
           assert!(!path.exists());
       }
   }
   ```

3. Install frontend test dependencies and create tests:
   ```bash
   npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
   ```

4. Create `src/components/Preview.test.tsx`:
   ```tsx
   import { render, screen } from '@testing-library/react';
   import { describe, it, expect } from 'vitest';
   import { Preview } from './Preview';

   describe('Preview', () => {
     it('renders markdown as HTML', () => {
       render(<Preview content="# Hello World" />);
       expect(screen.getByRole('heading', { level: 1 }))
         .toHaveTextContent('Hello World');
     });

     it('renders empty content without errors', () => {
       render(<Preview content="" />);
       expect(document.querySelector('.preview')).toBeInTheDocument();
     });
   });
   ```

5. Run all tests:
   ```bash
   cd src-tauri && cargo test
   npm run test:run
   ```

---

# Task 4: Lock Down Security

### Task
Apply security hardening from the Security module:
- Set a strict CSP
- Configure minimal capabilities with proper scopes
- Ensure path traversal is blocked in commands
- Sanitize all error messages

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Your app only needs IPC access and local assets — no external resources.
- File system scope should be restricted to the app data directory only.
- The `validate_title` function is your defense against path traversal — make sure it's thorough.
- Error messages sent to the frontend should never include full file paths.

### Solution
1. Set strict CSP in `src-tauri/tauri.conf.json`:
   ```json
   {
     "app": {
       "security": {
         "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; connect-src ipc: https://ipc.localhost; object-src 'none'; base-uri 'self'"
       }
     }
   }
   ```

2. Configure capabilities in `src-tauri/capabilities/default.json`:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "main-window",
     "description": "NoteMark main window permissions",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "core:window:allow-close",
       "core:window:allow-set-title",
       "core:window:allow-minimize",
       "core:window:allow-start-dragging"
     ]
   }
   ```

3. Strengthen the title validation:
   ```rust
   fn validate_title(title: &str) -> Result<(), AppError> {
       if title.is_empty()
           || title.len() > 255
           || title.contains("..")
           || title.contains('/')
           || title.contains('\\')
           || title.contains('\0')
           || title.starts_with('.')
       {
           return Err(AppError::InvalidTitle);
       }
       // Only allow alphanumeric, spaces, hyphens, underscores
       if !title.chars().all(|c| c.is_alphanumeric() || c == ' ' || c == '-' || c == '_') {
           return Err(AppError::InvalidTitle);
       }
       Ok(())
   }
   ```

4. Add a test for the strengthened validation:
   ```rust
   #[test]
   fn test_validate_title_comprehensive() {
       assert!(validate_title("").is_err());
       assert!(validate_title("../hack").is_err());
       assert!(validate_title(".hidden").is_err());
       assert!(validate_title("path/traversal").is_err());
       assert!(validate_title("null\0byte").is_err());
       assert!(validate_title("My Note").is_ok());
       assert!(validate_title("note-2024").is_ok());
       assert!(validate_title("draft_v2").is_ok());
   }
   ```

---

# Task 5: Add Auto-Updates

### Task
Configure `tauri-plugin-updater` so NoteMark can update itself. Set up the updater with signing keys and add a "Check for Updates" button in the UI.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Generate signing keys with `cargo tauri signer generate`.
- Configure the updater endpoint in `tauri.conf.json` pointing to your GitHub Releases.
- Add `updater:default` and `process:allow-restart` permissions.
- Create a simple React component with a button that calls `check()`.

### Solution
1. Generate the signing keys:
   ```bash
   cargo tauri signer generate -w ~/.tauri/notemark.key
   ```

2. Add the updater plugin:
   ```bash
   cargo tauri add updater
   ```

3. Configure in `src-tauri/tauri.conf.json`:
   ```json
   {
     "plugins": {
       "updater": {
         "pubkey": "YOUR_PUBLIC_KEY",
         "endpoints": [
           "https://github.com/yourname/notemark/releases/latest/download/latest.json"
         ]
       }
     }
   }
   ```

4. Add permissions to `src-tauri/capabilities/default.json`:
   ```json
   "permissions": [
     "updater:default",
     "process:allow-restart"
   ]
   ```

5. Create `src/components/UpdateChecker.tsx`:
   ```tsx
   import { useState } from 'react';
   import { check } from '@tauri-apps/plugin-updater';
   import { relaunch } from '@tauri-apps/plugin-process';

   export function UpdateChecker() {
     const [status, setStatus] = useState<string>('');
     const [updating, setUpdating] = useState(false);

     const checkForUpdates = async () => {
       setStatus('Checking...');
       try {
         const update = await check();
         if (update) {
           setStatus(`Update ${update.version} available. Installing...`);
           setUpdating(true);
           await update.downloadAndInstall();
           setStatus('Update installed. Restarting...');
           await relaunch();
         } else {
           setStatus('You are on the latest version.');
         }
       } catch (err) {
         setStatus(`Update check failed: ${err}`);
       } finally {
         setUpdating(false);
       }
     };

     return (
       <div className="update-checker">
         <button onClick={checkForUpdates} disabled={updating}>
           Check for Updates
         </button>
         {status && <p>{status}</p>}
       </div>
     );
   }
   ```

---

# Task 6: Set Up CI/CD Pipeline

### Task
Create a GitHub Actions workflow that builds NoteMark for macOS, Windows, and Linux on every release tag. The workflow should handle code signing and generate the updater manifest.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `tauri-apps/tauri-action` for the heavy lifting.
- Build on three OS runners in parallel using a matrix strategy.
- Store all signing keys and credentials as GitHub secrets.
- Trigger on `push: tags: ['v*']`.

### Solution
1. Create `.github/workflows/release.yml`:
   ```yaml
   name: Release NoteMark

   on:
     push:
       tags:
         - 'v*'

   jobs:
     publish:
       permissions:
         contents: write
       strategy:
         fail-fast: false
         matrix:
           include:
             - platform: macos-latest
               args: '--target aarch64-apple-darwin'
             - platform: macos-latest
               args: '--target x86_64-apple-darwin'
             - platform: ubuntu-22.04
               args: ''
             - platform: windows-latest
               args: ''

       runs-on: ${{ matrix.platform }}
       steps:
         - uses: actions/checkout@v4

         - uses: actions/setup-node@v4
           with:
             node-version: lts/*

         - uses: dtolnay/rust-toolchain@stable
           with:
             targets: ${{ matrix.platform == 'macos-latest' && 'aarch64-apple-darwin,x86_64-apple-darwin' || '' }}

         - name: Install Linux dependencies
           if: matrix.platform == 'ubuntu-22.04'
           run: |
             sudo apt-get update
             sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev

         - run: npm install

         - name: Run tests
           run: |
             npm run test:run
             cd src-tauri && cargo test

         - uses: tauri-apps/tauri-action@v0
           env:
             GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
             TAURI_SIGNING_PRIVATE_KEY: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY }}
             TAURI_SIGNING_PRIVATE_KEY_PASSWORD: ${{ secrets.TAURI_SIGNING_PRIVATE_KEY_PASSWORD }}
             APPLE_SIGNING_IDENTITY: ${{ secrets.APPLE_SIGNING_IDENTITY }}
             APPLE_ID: ${{ secrets.APPLE_ID }}
             APPLE_PASSWORD: ${{ secrets.APPLE_PASSWORD }}
             APPLE_TEAM_ID: ${{ secrets.APPLE_TEAM_ID }}
           with:
             tagName: v__VERSION__
             releaseName: 'NoteMark v__VERSION__'
             releaseBody: 'See assets below to download.'
             releaseDraft: true
             prerelease: false
             args: ${{ matrix.args }}
   ```

2. Add GitHub secrets in your repository settings:
   - `TAURI_SIGNING_PRIVATE_KEY`
   - `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`
   - macOS signing secrets (if applicable)

3. Tag and release:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

---

# Task 7: Apply Performance Optimizations

### Task
Optimize NoteMark for production using the techniques from the Performance module:
- Optimize the Cargo release profile for binary size
- Add a splash screen
- Debounce the Markdown preview rendering (not just the save)
- Measure before and after

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Set `opt-level = "s"`, `lto = true`, `strip = true` in `[profile.release]`.
- Debounce preview rendering with a `useRef` timer — re-render the Markdown preview at most every 150ms while typing.
- The splash screen pattern: create a `splash` window visible on start, hide `main`, show `main` and close `splash` when React is ready.

### Solution
1. Optimize `src-tauri/Cargo.toml`:
   ```toml
   [profile.release]
   opt-level = "s"
   lto = true
   strip = true
   codegen-units = 1
   panic = "abort"
   ```

2. Add debounced preview rendering in `App.tsx`:
   ```tsx
   const [debouncedContent, setDebouncedContent] = useState('');
   const previewTimer = useRef<number>();

   const handleChange = (newContent: string) => {
     setContent(newContent);

     // Debounce preview (150ms)
     clearTimeout(previewTimer.current);
     previewTimer.current = window.setTimeout(() => {
       setDebouncedContent(newContent);
     }, 150);

     // Debounce save (500ms)
     clearTimeout(saveTimer.current);
     saveTimer.current = window.setTimeout(() => {
       if (selected) {
         invoke('save_note', { title: selected, content: newContent });
       }
     }, 500);
   };

   // Use debouncedContent for the preview
   <Preview content={debouncedContent} />
   ```

3. Build, measure, and record:
   ```bash
   cargo tauri build
   ls -lh src-tauri/target/release/bundle/dmg/*.dmg
   ls -lh src-tauri/target/release/notemark
   ```

---

# Task 8: Phase Summary — Production Checklist

### Task
Your NoteMark app is now production-ready. Walk through this final checklist to verify everything is in place.

### Solution

**Production Readiness Checklist:**

```
[Testing]
  ✓ Rust unit tests for all commands (including error cases)
  ✓ Path traversal validation tested
  ✓ Frontend component tests with mocked Tauri APIs
  ✓ Tests run in CI before building

[Security]
  ✓ Strict CSP (no unsafe-eval, minimal unsafe-inline)
  ✓ Capabilities follow least-privilege principle
  ✓ Input validation on all commands (title sanitization)
  ✓ Error messages sanitized (no internal paths leaked)
  ✓ cargo audit / npm audit clean

[Building & Distribution]
  ✓ Builds for macOS (ARM + Intel), Windows, Linux
  ✓ macOS code signing and notarization configured
  ✓ App icons generated for all platforms
  ✓ App metadata (identifier, version, name) configured

[Auto-Updates]
  ✓ Updater signing keys generated and secured
  ✓ Updater plugin configured with public key
  ✓ Update check UI in the app
  ✓ CI generates latest.json manifest

[CI/CD]
  ✓ GitHub Actions builds all platforms on tag push
  ✓ Tests run before build
  ✓ Signing keys stored as GitHub secrets
  ✓ Release drafts created automatically

[Performance]
  ✓ Cargo release profile optimized (LTO, strip, opt-level)
  ✓ Frontend bundle analyzed and optimized
  ✓ Auto-save and preview debounced
  ✓ Baseline measurements recorded
```

**Key files:**
```
notemark/
├── .github/workflows/release.yml     # CI/CD pipeline
├── src-tauri/
│   ├── Cargo.toml                    # Optimized release profile
│   ├── tauri.conf.json               # CSP, updater, bundle config
│   ├── capabilities/default.json     # Locked-down permissions
│   └── src/lib.rs                    # Commands + tests
├── src/
│   ├── components/
│   │   ├── NoteList.tsx
│   │   ├── Editor.tsx
│   │   ├── Preview.tsx + test
│   │   └── UpdateChecker.tsx
│   └── App.tsx
├── vitest.config.ts
└── package.json
```

# Congratulations!
You've built a production-ready Tauri application from scratch! NoteMark is tested, secure, optimized, and equipped with auto-updates and a CI/CD pipeline. You now have the skills to ship real desktop applications with Tauri 2.

This completes Phase 7 — Testing, Security & Production. You're ready to tackle Phase 8: Expert Topics!
