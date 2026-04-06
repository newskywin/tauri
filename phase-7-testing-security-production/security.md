Security deep dive for Tauri 2 — Content Security Policy, IPC permissions, scope restrictions, sensitive data handling, and attack surface auditing.

# Task 0: Understand the Tauri Security Model

### Task
Before hardening your app, understand the layers of Tauri's security model. Review your Task Manager app's current security configuration.

Examine these files and answer:
- What does `src-tauri/capabilities/default.json` currently allow?
- What CSP is set in `src-tauri/tauri.conf.json`?
- Which plugins are enabled and what permissions do they have?

Read through your capability files and `tauri.conf.json` security section. Document what's currently exposed.

### Hint
- Capabilities live in `src-tauri/capabilities/*.json` — each file defines what a window can do.
- CSP is configured under `app > security > csp` in `tauri.conf.json`.
- The default scaffold is permissive — your job is to lock it down.

### Solution
1. Check your capabilities directory:
   ```bash
   ls src-tauri/capabilities/
   cat src-tauri/capabilities/default.json
   ```
2. A typical default capability file looks like:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "default",
     "description": "Capability for the main window",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "core:window:allow-close",
       "core:window:allow-set-title"
     ]
   }
   ```
3. Check your `tauri.conf.json` for the security section:
   ```json
   {
     "app": {
       "security": {
         "csp": "default-src 'self'; img-src 'self' asset: https://asset.localhost; style-src 'self' 'unsafe-inline'"
       }
     }
   }
   ```
4. List all plugin permissions you've granted by searching through capability files:
   ```bash
   grep -r "permissions" src-tauri/capabilities/
   ```

---

# Task 1: Configure Content Security Policy

### Task
The **Content Security Policy (CSP)** controls what resources your webview can load. A strict CSP prevents XSS attacks by blocking inline scripts and unauthorized external resources.

Configure a strict CSP for your Task Manager app in `src-tauri/tauri.conf.json` that:
- Allows only self-hosted scripts (no inline scripts)
- Allows styles from self only (remove `unsafe-inline` if possible, or keep it if your CSS framework requires it)
- Blocks all external image/font/media sources
- Disables `eval()` and inline event handlers
- Allows connections only to `ipc:` and `tauri:` protocols

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- CSP directives: `default-src`, `script-src`, `style-src`, `img-src`, `font-src`, `connect-src`.
- Tauri requires `ipc:` in `connect-src` for command invocations.
- The `asset:` protocol (or `https://asset.localhost`) is needed if you use Tauri's asset protocol.
- Test your CSP by checking the browser console in dev tools — violations are logged there.

### Solution
1. Open `src-tauri/tauri.conf.json` and set a strict CSP:
   ```json
   {
     "app": {
       "security": {
         "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' asset: https://asset.localhost; font-src 'self'; connect-src ipc: https://ipc.localhost; object-src 'none'; base-uri 'self'"
       }
     }
   }
   ```
2. Key decisions explained:
   - `script-src 'self'` — no inline scripts, no `eval()`. This is the most important XSS protection.
   - `style-src 'self' 'unsafe-inline'` — many CSS-in-JS solutions need `unsafe-inline`. Remove it if your setup allows.
   - `connect-src ipc: https://ipc.localhost` — allows Tauri IPC calls. Add `https://api.example.com` only if your app needs external API access.
   - `object-src 'none'` — blocks Flash, Java applets, and other plugins.
3. Run the app and check for CSP violations in the dev console:
   ```bash
   cargo tauri dev
   ```
4. Open DevTools (right-click > Inspect) and check the Console tab for any CSP errors. Fix any violations by adjusting the policy or fixing your code.

---

# Task 2: Lock Down IPC Permissions

### Task
Tauri 2's **capability system** controls which IPC commands each window can invoke. Apply the **principle of least privilege** — only grant the permissions each window actually needs.

For your Task Manager app:
- The `main` window should be allowed to call `add_task`, `list_tasks`, and `complete_task`
- Create a second capability for a hypothetical `settings` window that can only access `store` plugin commands
- Deny all commands not explicitly permitted

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Each capability file targets specific windows via the `"windows"` array.
- Use plugin permission identifiers like `store:default` for plugin access.
- Your custom commands need to be registered as permissions in your plugin or app config.
- Create separate `.json` files in `src-tauri/capabilities/` for each window's permissions.

### Solution
1. Update `src-tauri/capabilities/default.json` for the main window:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "main-window",
     "description": "Permissions for the main task manager window",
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
2. Create `src-tauri/capabilities/settings.json` for the settings window:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "settings-window",
     "description": "Permissions for the settings window — store access only",
     "windows": ["settings"],
     "permissions": [
       "core:default",
       "core:window:allow-close",
       "store:default"
     ]
   }
   ```
3. To expose your custom commands as permissions, define them in `src-tauri/permissions/` or via the `tauri::generate_handler!` macro — Tauri 2 auto-generates permission identifiers for your commands following the pattern `app:allow-<command-name>` or `app:deny-<command-name>`.
4. Verify permissions are working by trying to invoke a denied command from the wrong window — it should fail with a permission error.

---

# Task 3: Apply Scope Restrictions

### Task
**Scopes** add parameter-level validation to permissions. Even if a window has file system access, scopes can restrict *which* directories it can read or write.

Configure the `fs` plugin so your app can only:
- Read files from the app's data directory (`$APPDATA`)
- Write files only to `$APPDATA/tasks/`
- Deny access to all other paths

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Scopes are defined inside capability files using the `"scope"` field within a permission entry.
- Use Tauri's path variables: `$APPDATA`, `$APPCONFIG`, `$HOME`, `$DESKTOP`, etc.
- The `fs` plugin permissions follow the pattern: `fs:allow-read`, `fs:allow-write`, `fs:deny-read`, etc.
- You can use glob patterns in scope paths (e.g., `$APPDATA/**`).

### Solution
1. First, add the `fs` plugin if not already installed:
   ```bash
   cargo tauri add fs
   ```
2. Update your main window capability to include scoped `fs` permissions in `src-tauri/capabilities/default.json`:
   ```json
   {
     "$schema": "../gen/schemas/desktop-schema.json",
     "identifier": "main-window",
     "description": "Permissions for the main task manager window",
     "windows": ["main"],
     "permissions": [
       "core:default",
       "core:window:allow-close",
       "core:window:allow-set-title",
       {
         "identifier": "fs:allow-read",
         "allow": [
           { "path": "$APPDATA/**" }
         ]
       },
       {
         "identifier": "fs:allow-write",
         "allow": [
           { "path": "$APPDATA/tasks/**" }
         ]
       },
       {
         "identifier": "fs:deny-read",
         "deny": [
           { "path": "$HOME/**" }
         ]
       }
     ]
   }
   ```
3. Test that the scope works by attempting to read a file outside the allowed directory from your frontend:
   ```typescript
   import { readTextFile } from '@tauri-apps/plugin-fs';

   // This should succeed
   await readTextFile('tasks/data.json', { baseDir: BaseDirectory.AppData });

   // This should fail with a scope violation
   await readTextFile('/etc/passwd');
   ```
4. Check the terminal output — scope violations produce clear error messages.

---

# Task 4: Handle Sensitive Data Securely

### Task
Your app may need to store sensitive data like API keys or user tokens. Using plain files or the `store` plugin is **not secure** for secrets — anyone with file system access can read them.

Implement secure secret storage using the **stronghold** plugin or OS keychain:
- Store an API token securely
- Retrieve it when needed
- Never expose secrets in logs, error messages, or frontend code

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- `tauri-plugin-stronghold` provides encrypted storage backed by IOTA Stronghold.
- Alternatively, use OS-level keychains via a community plugin or direct FFI.
- Never log secrets — use `#[allow(unused)]` or redacted debug implementations.
- The encryption key for Stronghold should be derived from a user passphrase using Argon2.

### Solution
1. Add the Stronghold plugin:
   ```bash
   cargo tauri add stronghold
   ```
2. Initialize Stronghold in your Rust backend `src-tauri/src/lib.rs`:
   ```rust
   use tauri::Manager;

   pub fn run() {
       tauri::Builder::default()
           .plugin(
               tauri_plugin_stronghold::Builder::new(|passphrase| {
                   // Hash the passphrase with argon2
                   use argon2::{hash_raw, Config, Variant, Version};
                   let config = Config {
                       variant: Variant::Argon2id,
                       version: Version::Version13,
                       mem_cost: 65536,
                       time_cost: 3,
                       lanes: 4,
                       secret: &[],
                       ad: &[],
                       hash_length: 32,
                   };
                   let salt = b"unique-app-salt-change-this";
                   let key = hash_raw(passphrase.as_ref(), salt, &config)
                       .expect("failed to hash passphrase");
                   key.into()
               })
               .build(),
           )
           .run(tauri::generate_context!())
           .expect("error while running tauri application");
   }
   ```
3. Use Stronghold from the frontend to store/retrieve secrets:
   ```typescript
   import { Stronghold, Client } from '@tauri-apps/plugin-stronghold';
   import { appDataDir } from '@tauri-apps/api/path';

   async function initStronghold() {
     const dir = await appDataDir();
     const stronghold = await Stronghold.load(`${dir}/secrets.hold`, 'user-passphrase');
     const client = await stronghold.loadClient('main');
     return { stronghold, client };
   }

   async function storeSecret(client: Client, key: string, value: string) {
     const store = client.getStore();
     await store.insert(key, Array.from(new TextEncoder().encode(value)));
   }

   async function getSecret(client: Client, key: string): Promise<string> {
     const store = client.getStore();
     const data = await store.get(key);
     return new TextDecoder().decode(new Uint8Array(data ?? []));
   }
   ```
4. Add Stronghold permissions to your capability file:
   ```json
   "permissions": [
     "stronghold:default"
   ]
   ```

---

# Task 5: Audit Your App's Attack Surface

### Task
Perform a security audit of your Task Manager app. Walk through a checklist of common Tauri security concerns and fix any issues.

Audit the following:
- **CSP**: Is it strict enough? Any `unsafe-eval` or wildcard `*` sources?
- **Permissions**: Are any commands exposed that shouldn't be?
- **Scopes**: Can the app access files/directories it doesn't need?
- **Dependencies**: Are there known vulnerabilities in Rust or npm dependencies?
- **IPC data**: Is any sensitive data passed unencrypted through IPC?
- **Error messages**: Do error responses leak internal paths or system info?

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Run `cargo audit` to check Rust dependencies for known vulnerabilities.
- Run `npm audit` to check JavaScript dependencies.
- Search your codebase for `unsafe-eval`, `unsafe-inline`, and wildcard `*` in CSP directives.
- Check that error types use `Serialize` with sanitized messages, not raw system errors.
- Review capability files — every permission should have a clear reason.

### Solution
1. Run dependency audits:
   ```bash
   # Install cargo-audit if not present
   cargo install cargo-audit

   # Audit Rust dependencies
   cd src-tauri && cargo audit

   # Audit npm dependencies
   npm audit
   ```
2. Review CSP — search for permissive directives:
   ```bash
   grep -n "unsafe-eval\|unsafe-inline\|\*" src-tauri/tauri.conf.json
   ```
   Remove `unsafe-eval` entirely. Minimize `unsafe-inline` usage (only for `style-src` if absolutely needed).
3. Audit capabilities — list all granted permissions:
   ```bash
   cat src-tauri/capabilities/*.json | grep -A1 "identifier\|permissions"
   ```
   For each permission, ask: "Does this window actually need this?" Remove anything unnecessary.
4. Check error messages in your Rust code. Replace raw error forwarding with sanitized messages:
   ```rust
   // Bad: exposes internal details
   #[error("Failed to read {0}: {1}")]
   FileError(String, std::io::Error),

   // Good: sanitized for the frontend
   #[error("Could not read the requested file")]
   FileReadError,
   ```
5. Verify no secrets in frontend code or logs:
   ```bash
   grep -rn "password\|secret\|token\|api_key" src/ --include="*.ts" --include="*.tsx"
   ```
6. Create a security checklist file `SECURITY_CHECKLIST.md` for ongoing audits:
   ```markdown
   # Security Checklist
   - [ ] CSP has no `unsafe-eval`, minimal `unsafe-inline`
   - [ ] All capabilities follow least-privilege principle
   - [ ] File system scopes restrict to app directories only
   - [ ] `cargo audit` shows no known vulnerabilities
   - [ ] `npm audit` shows no critical vulnerabilities
   - [ ] Error messages don't leak system paths or internals
   - [ ] Secrets stored in Stronghold, not plain files
   - [ ] No hardcoded secrets in source code
   ```

# Congratulations!
You've completed the Security Deep Dive! Your Tauri app now has a strict CSP, locked-down IPC permissions, scoped file system access, encrypted secret storage, and a security audit process. Next up: Building & Distribution.
