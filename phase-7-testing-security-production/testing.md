Testing your Tauri 2 application — unit tests for Rust commands, frontend test mocking, and end-to-end testing with WebDriver.

# Task 0: Set Up the Testing Environment

### Task
In this section, you'll add testing infrastructure to an existing Tauri 2 + React app. We'll use a **Task Manager** app as our example project throughout Phase 7.

Set up the project with the following:
- A Tauri 2 + React (TypeScript) app with at least two Rust commands: `add_task` and `list_tasks`
- **Vitest** for frontend unit tests
- Rust's built-in `#[cfg(test)]` module for backend tests

Install the required frontend testing dependencies:

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

Add a `test` script to your `package.json`:

```json
"scripts": {
  "test": "vitest",
  "test:run": "vitest run"
}
```

Create a `vitest.config.ts` at the project root.

### Hint
- Your `vitest.config.ts` needs `environment: 'jsdom'` for DOM testing.
- Add `setupFiles` pointing to a setup file where you import `@testing-library/jest-dom`.
- For Rust tests, you don't need extra setup — `cargo test` works out of the box.

### Solution
1. Install dependencies:
   ```bash
   npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
   ```
2. Create `vitest.config.ts` at the project root:
   ```typescript
   import { defineConfig } from 'vitest/config';

   export default defineConfig({
     test: {
       environment: 'jsdom',
       globals: true,
       setupFiles: ['./src/test/setup.ts'],
     },
   });
   ```
3. Create the setup file at `src/test/setup.ts`:
   ```typescript
   import '@testing-library/jest-dom';
   ```
4. Add scripts to `package.json`:
   ```json
   "scripts": {
     "test": "vitest",
     "test:run": "vitest run"
   }
   ```
5. Verify Rust tests work by running from the `src-tauri/` directory:
   ```bash
   cd src-tauri && cargo test
   ```

---

# Task 1: Unit Test Rust Commands

### Task
Write unit tests for your Rust backend commands. Create tests for the `add_task` and `list_tasks` commands in `src-tauri/src/lib.rs`.

Your Rust commands should look something like this:

```rust
use serde::{Deserialize, Serialize};
use std::sync::Mutex;
use tauri::State;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: u32,
    pub title: String,
    pub done: bool,
}

pub struct AppState {
    pub tasks: Mutex<Vec<Task>>,
    pub next_id: Mutex<u32>,
}

#[tauri::command]
pub fn add_task(title: String, state: State<'_, AppState>) -> Task {
    let mut tasks = state.tasks.lock().unwrap();
    let mut next_id = state.next_id.lock().unwrap();
    let task = Task { id: *next_id, title, done: false };
    *next_id += 1;
    tasks.push(task.clone());
    task
}

#[tauri::command]
pub fn list_tasks(state: State<'_, AppState>) -> Vec<Task> {
    state.tasks.lock().unwrap().clone()
}
```

Write tests that verify:
- `add_task` creates a task with the correct title and auto-incremented ID
- `list_tasks` returns all added tasks
- Tasks start with `done: false`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Tauri commands that use `State<'_, T>` can't be called directly in tests. Extract the core logic into plain functions that accept `&AppState` instead.
- Use `#[cfg(test)] mod tests { ... }` at the bottom of your file.
- Create a fresh `AppState` in each test to avoid shared state between tests.

### Solution
1. Refactor your commands to separate business logic from Tauri wiring. Add helper functions in `src-tauri/src/lib.rs`:
   ```rust
   impl AppState {
       pub fn new() -> Self {
           AppState {
               tasks: Mutex::new(Vec::new()),
               next_id: Mutex::new(1),
           }
       }

       pub fn add_task(&self, title: String) -> Task {
           let mut tasks = self.tasks.lock().unwrap();
           let mut next_id = self.next_id.lock().unwrap();
           let task = Task { id: *next_id, title, done: false };
           *next_id += 1;
           tasks.push(task.clone());
           task
       }

       pub fn list_tasks(&self) -> Vec<Task> {
           self.tasks.lock().unwrap().clone()
       }
   }
   ```
2. Update the Tauri commands to delegate:
   ```rust
   #[tauri::command]
   pub fn add_task(title: String, state: State<'_, AppState>) -> Task {
       state.add_task(title)
   }

   #[tauri::command]
   pub fn list_tasks(state: State<'_, AppState>) -> Vec<Task> {
       state.list_tasks()
   }
   ```
3. Add tests at the bottom of the file:
   ```rust
   #[cfg(test)]
   mod tests {
       use super::*;

       #[test]
       fn test_add_task_creates_task() {
           let state = AppState::new();
           let task = state.add_task("Buy groceries".to_string());

           assert_eq!(task.id, 1);
           assert_eq!(task.title, "Buy groceries");
           assert!(!task.done);
       }

       #[test]
       fn test_add_task_auto_increments_id() {
           let state = AppState::new();
           let task1 = state.add_task("Task 1".to_string());
           let task2 = state.add_task("Task 2".to_string());

           assert_eq!(task1.id, 1);
           assert_eq!(task2.id, 2);
       }

       #[test]
       fn test_list_tasks_returns_all() {
           let state = AppState::new();
           state.add_task("Task A".to_string());
           state.add_task("Task B".to_string());

           let tasks = state.list_tasks();
           assert_eq!(tasks.len(), 2);
           assert_eq!(tasks[0].title, "Task A");
           assert_eq!(tasks[1].title, "Task B");
       }
   }
   ```
4. Run the tests:
   ```bash
   cd src-tauri && cargo test
   ```

---

# Task 2: Test Rust Command Error Handling

### Task
Add a `complete_task` command that marks a task as done by ID. It should return a `Result` type — returning an error if the task ID is not found.

Write tests that verify:
- Completing a valid task returns `Ok` and sets `done` to `true`
- Completing a non-existent task ID returns an `Err`

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Define a custom error type that implements `serde::Serialize` (required for Tauri command return types).
- Use `impl std::fmt::Display` and `impl std::error::Error` for your error type, or use `thiserror` crate.
- In your test, use `assert!(result.is_ok())` and `assert!(result.is_err())`.

### Solution
1. Add `thiserror` to `src-tauri/Cargo.toml`:
   ```toml
   [dependencies]
   thiserror = "2"
   ```
2. Define a serializable error type in `src-tauri/src/lib.rs`:
   ```rust
   #[derive(Debug, thiserror::Error)]
   pub enum AppError {
       #[error("Task with id {0} not found")]
       TaskNotFound(u32),
   }

   impl serde::Serialize for AppError {
       fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
       where S: serde::Serializer {
           serializer.serialize_str(self.to_string().as_str())
       }
   }
   ```
3. Add the `complete_task` method to `AppState`:
   ```rust
   impl AppState {
       pub fn complete_task(&self, id: u32) -> Result<Task, AppError> {
           let mut tasks = self.tasks.lock().unwrap();
           let task = tasks.iter_mut().find(|t| t.id == id)
               .ok_or(AppError::TaskNotFound(id))?;
           task.done = true;
           Ok(task.clone())
       }
   }
   ```
4. Add the Tauri command:
   ```rust
   #[tauri::command]
   pub fn complete_task(id: u32, state: State<'_, AppState>) -> Result<Task, AppError> {
       state.complete_task(id)
   }
   ```
5. Add tests:
   ```rust
   #[test]
   fn test_complete_task_success() {
       let state = AppState::new();
       state.add_task("Test task".to_string());

       let result = state.complete_task(1);
       assert!(result.is_ok());
       assert!(result.unwrap().done);
   }

   #[test]
   fn test_complete_task_not_found() {
       let state = AppState::new();
       let result = state.complete_task(999);
       assert!(result.is_err());
   }
   ```

---

# Task 3: Mock Tauri APIs in Frontend Tests

### Task
When testing React components that call Tauri commands via `invoke()`, you need to **mock** the `@tauri-apps/api` module so tests run without a Tauri runtime.

Create a React component `TaskList.tsx` that calls `invoke('list_tasks')` on mount and displays the tasks. Then write a Vitest test that mocks the Tauri `invoke` function and verifies the component renders tasks correctly.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use `vi.mock('@tauri-apps/api/core')` to mock the entire module.
- Mock `invoke` to return different values based on the command name.
- Use `@testing-library/react`'s `render`, `screen`, and `waitFor` for async rendering.
- The component will call `invoke('list_tasks')` which returns a `Promise<Task[]>`.

### Solution
1. Create `src/components/TaskList.tsx`:
   ```tsx
   import { useEffect, useState } from 'react';
   import { invoke } from '@tauri-apps/api/core';

   interface Task {
     id: number;
     title: string;
     done: boolean;
   }

   export function TaskList() {
     const [tasks, setTasks] = useState<Task[]>([]);

     useEffect(() => {
       invoke<Task[]>('list_tasks').then(setTasks);
     }, []);

     return (
       <ul data-testid="task-list">
         {tasks.map(task => (
           <li key={task.id} data-testid={`task-${task.id}`}>
             {task.done ? '✓' : '○'} {task.title}
           </li>
         ))}
       </ul>
     );
   }
   ```
2. Create the test file `src/components/TaskList.test.tsx`:
   ```tsx
   import { render, screen, waitFor } from '@testing-library/react';
   import { vi, describe, it, expect, beforeEach } from 'vitest';
   import { TaskList } from './TaskList';

   // Mock the Tauri API
   vi.mock('@tauri-apps/api/core', () => ({
     invoke: vi.fn(),
   }));

   import { invoke } from '@tauri-apps/api/core';
   const mockInvoke = vi.mocked(invoke);

   describe('TaskList', () => {
     beforeEach(() => {
       vi.clearAllMocks();
     });

     it('renders tasks from backend', async () => {
       mockInvoke.mockResolvedValue([
         { id: 1, title: 'Buy milk', done: false },
         { id: 2, title: 'Write tests', done: true },
       ]);

       render(<TaskList />);

       await waitFor(() => {
         expect(screen.getByTestId('task-1')).toHaveTextContent('Buy milk');
         expect(screen.getByTestId('task-2')).toHaveTextContent('Write tests');
       });

       expect(mockInvoke).toHaveBeenCalledWith('list_tasks');
     });

     it('renders empty list when no tasks', async () => {
       mockInvoke.mockResolvedValue([]);

       render(<TaskList />);

       await waitFor(() => {
         expect(screen.getByTestId('task-list').children).toHaveLength(0);
       });
     });
   });
   ```
3. Run the frontend tests:
   ```bash
   npm run test:run
   ```

---

# Task 4: Mock Tauri Events in Frontend Tests

### Task
Extend your test suite to handle **Tauri events**. Create a `TaskNotifier` component that listens for a `task-completed` event from the backend and displays a notification message.

Write tests that simulate the backend emitting an event and verify the component reacts correctly.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Mock `@tauri-apps/api/event` module — specifically the `listen` function.
- The `listen` function takes a callback — capture it in your test and invoke it manually to simulate an event.
- `listen` returns a Promise that resolves to an `unlisten` function.

### Solution
1. Create `src/components/TaskNotifier.tsx`:
   ```tsx
   import { useEffect, useState } from 'react';
   import { listen } from '@tauri-apps/api/event';

   export function TaskNotifier() {
     const [message, setMessage] = useState<string | null>(null);

     useEffect(() => {
       const unlisten = listen<{ title: string }>('task-completed', (event) => {
         setMessage(`Completed: ${event.payload.title}`);
       });

       return () => { unlisten.then(fn => fn()); };
     }, []);

     if (!message) return null;
     return <div data-testid="notification">{message}</div>;
   }
   ```
2. Create `src/components/TaskNotifier.test.tsx`:
   ```tsx
   import { render, screen, waitFor, act } from '@testing-library/react';
   import { vi, describe, it, expect, beforeEach } from 'vitest';
   import { TaskNotifier } from './TaskNotifier';

   // Capture the event callback so we can trigger it manually
   let eventCallback: ((event: any) => void) | null = null;

   vi.mock('@tauri-apps/api/event', () => ({
     listen: vi.fn((eventName: string, callback: any) => {
       eventCallback = callback;
       return Promise.resolve(() => {}); // unlisten function
     }),
   }));

   describe('TaskNotifier', () => {
     beforeEach(() => {
       eventCallback = null;
       vi.clearAllMocks();
     });

     it('shows nothing initially', () => {
       render(<TaskNotifier />);
       expect(screen.queryByTestId('notification')).toBeNull();
     });

     it('displays message when task-completed event fires', async () => {
       render(<TaskNotifier />);

       // Simulate backend emitting the event
       await act(async () => {
         eventCallback?.({
           payload: { title: 'Write docs' },
         });
       });

       await waitFor(() => {
         expect(screen.getByTestId('notification'))
           .toHaveTextContent('Completed: Write docs');
       });
     });
   });
   ```
3. Run the tests:
   ```bash
   npm run test:run
   ```

---

# Task 5: End-to-End Testing with WebDriver

### Task
Set up **end-to-end testing** using `tauri-driver` and WebDriver. This allows you to test the full application — frontend rendering inside the actual Tauri webview, with the real Rust backend running.

Configure `tauri-driver` and write a basic E2E test that:
- Launches the app
- Verifies the window title
- Interacts with a UI element

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Install `tauri-driver` with `cargo install tauri-driver`.
- On macOS, you need to enable the WebDriver for WebKit via `safaridriver --enable`.
- Use a WebDriver client library like `fantoccini` (Rust) or `selenium-webdriver` (Node.js).
- The E2E test needs to build the app first (`cargo build`), then start `tauri-driver`, then connect with a WebDriver client.

### Solution
1. Install `tauri-driver`:
   ```bash
   cargo install tauri-driver
   ```
2. On macOS, enable Safari's WebDriver (required for WebKit-based webviews):
   ```bash
   safaridriver --enable
   ```
3. Create an E2E test directory and add `fantoccini` to a separate test crate, or use a Node.js approach. Here's the Node.js approach — install the WebDriver client:
   ```bash
   npm install -D selenium-webdriver
   ```
4. Create `tests/e2e/app.test.mjs`:
   ```javascript
   import { Builder, By, until } from 'selenium-webdriver';

   let driver;

   async function setup() {
     driver = await new Builder()
       .usingServer('http://localhost:4444')
       .withCapabilities({
         'tauri:options': {
           application: './src-tauri/target/debug/your-app-name',
         },
       })
       .forBrowser('wry')
       .build();
   }

   async function teardown() {
     await driver?.quit();
   }

   async function testWindowTitle() {
     const title = await driver.getTitle();
     console.assert(title === 'Task Manager', `Expected "Task Manager", got "${title}"`);
     console.log('✓ Window title is correct');
   }

   async function testAddTask() {
     // Find the input field and add a task
     const input = await driver.findElement(By.css('[data-testid="task-input"]'));
     await input.sendKeys('E2E Test Task');

     const button = await driver.findElement(By.css('[data-testid="add-button"]'));
     await button.click();

     // Wait for the task to appear in the list
     await driver.wait(
       until.elementLocated(By.css('[data-testid="task-list"] li')),
       5000
     );

     const taskItem = await driver.findElement(By.css('[data-testid="task-list"] li'));
     const text = await taskItem.getText();
     console.assert(text.includes('E2E Test Task'), `Task not found in list`);
     console.log('✓ Task was added successfully');
   }

   // Run tests
   try {
     await setup();
     await testWindowTitle();
     await testAddTask();
     console.log('\nAll E2E tests passed!');
   } catch (err) {
     console.error('Test failed:', err);
     process.exit(1);
   } finally {
     await teardown();
   }
   ```
5. To run the E2E tests, build the app and start `tauri-driver` first:
   ```bash
   # Terminal 1: Build the app
   cd src-tauri && cargo build

   # Terminal 2: Start tauri-driver
   tauri-driver

   # Terminal 3: Run the tests
   node tests/e2e/app.test.mjs
   ```

---

# Task 6: Phase Summary — Full Test Suite Review

### Task
You've built a complete testing strategy covering unit tests (Rust), frontend component tests (Vitest + mocks), and E2E tests (WebDriver). Review the full test setup below to verify your project matches.

### Solution

**Rust unit tests** in `src-tauri/src/lib.rs`:
```rust
use serde::{Deserialize, Serialize};
use std::sync::Mutex;
use tauri::State;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Task {
    pub id: u32,
    pub title: String,
    pub done: bool,
}

#[derive(Debug, thiserror::Error)]
pub enum AppError {
    #[error("Task with id {0} not found")]
    TaskNotFound(u32),
}

impl serde::Serialize for AppError {
    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
    where S: serde::Serializer {
        serializer.serialize_str(self.to_string().as_str())
    }
}

pub struct AppState {
    pub tasks: Mutex<Vec<Task>>,
    pub next_id: Mutex<u32>,
}

impl AppState {
    pub fn new() -> Self {
        AppState {
            tasks: Mutex::new(Vec::new()),
            next_id: Mutex::new(1),
        }
    }

    pub fn add_task(&self, title: String) -> Task {
        let mut tasks = self.tasks.lock().unwrap();
        let mut next_id = self.next_id.lock().unwrap();
        let task = Task { id: *next_id, title, done: false };
        *next_id += 1;
        tasks.push(task.clone());
        task
    }

    pub fn list_tasks(&self) -> Vec<Task> {
        self.tasks.lock().unwrap().clone()
    }

    pub fn complete_task(&self, id: u32) -> Result<Task, AppError> {
        let mut tasks = self.tasks.lock().unwrap();
        let task = tasks.iter_mut().find(|t| t.id == id)
            .ok_or(AppError::TaskNotFound(id))?;
        task.done = true;
        Ok(task.clone())
    }
}

#[tauri::command]
pub fn add_task(title: String, state: State<'_, AppState>) -> Task {
    state.add_task(title)
}

#[tauri::command]
pub fn list_tasks(state: State<'_, AppState>) -> Vec<Task> {
    state.list_tasks()
}

#[tauri::command]
pub fn complete_task(id: u32, state: State<'_, AppState>) -> Result<Task, AppError> {
    state.complete_task(id)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add_task_creates_task() {
        let state = AppState::new();
        let task = state.add_task("Buy groceries".to_string());
        assert_eq!(task.id, 1);
        assert_eq!(task.title, "Buy groceries");
        assert!(!task.done);
    }

    #[test]
    fn test_add_task_auto_increments_id() {
        let state = AppState::new();
        let t1 = state.add_task("Task 1".to_string());
        let t2 = state.add_task("Task 2".to_string());
        assert_eq!(t1.id, 1);
        assert_eq!(t2.id, 2);
    }

    #[test]
    fn test_list_tasks_returns_all() {
        let state = AppState::new();
        state.add_task("A".to_string());
        state.add_task("B".to_string());
        let tasks = state.list_tasks();
        assert_eq!(tasks.len(), 2);
    }

    #[test]
    fn test_complete_task_success() {
        let state = AppState::new();
        state.add_task("Test".to_string());
        let result = state.complete_task(1);
        assert!(result.is_ok());
        assert!(result.unwrap().done);
    }

    #[test]
    fn test_complete_task_not_found() {
        let state = AppState::new();
        let result = state.complete_task(999);
        assert!(result.is_err());
    }
}
```

**Vitest config** `vitest.config.ts`:
```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
  },
});
```

**Run all tests:**
```bash
# Rust unit tests
cd src-tauri && cargo test

# Frontend tests
npm run test:run

# E2E tests (requires built app + tauri-driver running)
node tests/e2e/app.test.mjs
```

# Congratulations!
You've built a comprehensive testing strategy for Tauri apps! You know how to unit test Rust commands by extracting business logic, mock Tauri's `invoke` and `listen` APIs for frontend tests, and run full E2E tests with WebDriver. Next up: securing your app in the Security Deep Dive.
