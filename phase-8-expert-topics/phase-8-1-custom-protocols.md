# Phase 8.1: Custom Protocols & Embedded Resources

Build a custom asset server app that serves local content through custom URI schemes, embeds binary resources, and implements custom protocol handlers for a rich offline-capable experience.

---

# Task 0: Project Setup

### Task

Create a new Tauri + React + TypeScript project for this phase. You'll build a **Local Wiki Viewer** app that loads bundled Markdown content via custom protocols.

1. Scaffold a new Tauri project:
   ```bash
   cargo create-tauri-app phase-8-1-wiki-viewer --template react-ts
   cd phase-8-1-wiki-viewer
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Verify it runs:
   ```bash
   cargo tauri dev
   ```
4. Create the following directory structure inside `src-tauri/`:
   ```
   src-tauri/
     resources/
       wiki/
         index.md
         getting-started.md
         advanced.md
     src/
       lib.rs
       main.rs
   ```
5. Add some sample Markdown content to each `.md` file (a few lines each).

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `cargo create-tauri-app` with the `--template react-ts` flag.
- The `resources/` directory will hold embedded assets bundled with your app.
- You'll reference these resources in `tauri.conf.json` later using the `bundle.resources` field.

### Solution

1. Run the scaffold command:
   ```bash
   cargo create-tauri-app phase-8-1-wiki-viewer --template react-ts
   cd phase-8-1-wiki-viewer && npm install
   ```
2. Create the resources directory:
   ```bash
   mkdir -p src-tauri/resources/wiki
   ```
3. Create `src-tauri/resources/wiki/index.md`:
   ```markdown
   # Welcome to the Wiki
   This is a local wiki served via custom Tauri protocols.
   ```
4. Create `src-tauri/resources/wiki/getting-started.md`:
   ```markdown
   # Getting Started
   Learn how to use the Local Wiki Viewer application.
   ## Navigation
   Use the sidebar to browse articles.
   ```
5. Create `src-tauri/resources/wiki/advanced.md`:
   ```markdown
   # Advanced Topics
   ## Custom Protocols
   Tauri supports custom URI schemes for serving local content.
   ## Embedded Resources
   Binary assets can be bundled directly into the application.
   ```

---

# Task 1: Embed Binary Resources

### Task

Configure your app to **embed binary resources** into the final application bundle. Tauri allows you to include files that ship with your app and can be accessed at runtime.

- Add the `resources/wiki/` directory to the bundle configuration in `tauri.conf.json`.
- Create a Rust command `list_wiki_pages` that reads the embedded resources directory and returns a list of available `.md` filenames.
- Register the command and call it from the frontend to display the list.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- In `tauri.conf.json`, use `"bundle": { "resources": ["resources/wiki/*"] }` to include the wiki files.
- Use `app.path().resource_dir()` to get the path to bundled resources at runtime.
- The resource path at runtime is relative to the resource directory: `resource_dir/resources/wiki/`.
- Use `std::fs::read_dir` to list files in the directory.

### Solution

1. Open `src-tauri/tauri.conf.json` and add the resources field inside `"bundle"`:
   ```json
   "bundle": {
     "resources": ["resources/wiki/*"]
   }
   ```
2. In `src-tauri/src/lib.rs`, add the command:
   ```rust
   #[tauri::command]
   fn list_wiki_pages(app: tauri::AppHandle) -> Result<Vec<String>, String> {
       let resource_dir = app.path().resource_dir().map_err(|e| e.to_string())?;
       let wiki_dir = resource_dir.join("resources/wiki");

       let mut pages = Vec::new();
       let entries = std::fs::read_dir(&wiki_dir).map_err(|e| e.to_string())?;
       for entry in entries {
           let entry = entry.map_err(|e| e.to_string())?;
           if let Some(name) = entry.file_name().to_str() {
               if name.ends_with(".md") {
                   pages.push(name.to_string());
               }
           }
       }
       Ok(pages)
   }
   ```
3. Register the command in your `run()` function:
   ```rust
   .invoke_handler(tauri::generate_handler![list_wiki_pages])
   ```
4. In the React frontend, call the command:
   ```typescript
   import { invoke } from "@tauri-apps/api/core";

   const pages = await invoke<string[]>("list_wiki_pages");
   console.log(pages); // ["index.md", "getting-started.md", "advanced.md"]
   ```

---

# Task 2: Read Embedded Resources via Command

### Task

Now that you can list wiki pages, create a command to **read the content** of a specific embedded Markdown file and render it in the frontend.

- Create a Rust command `read_wiki_page` that takes a filename parameter and returns the file's content as a string.
- **Validate** the filename to prevent path traversal attacks (e.g., reject `../` in filenames).
- On the frontend, render the raw Markdown content in a `<pre>` block (you'll improve rendering later).

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Accept `filename: String` as a command parameter.
- Check that the filename doesn't contain `..` or `/` to prevent directory traversal.
- Use `std::fs::read_to_string` to read the file content.
- The full path is `resource_dir/resources/wiki/{filename}`.

### Solution

1. Add the command in `src-tauri/src/lib.rs`:
   ```rust
   #[tauri::command]
   fn read_wiki_page(app: tauri::AppHandle, filename: String) -> Result<String, String> {
       // Security: prevent path traversal
       if filename.contains("..") || filename.contains('/') || filename.contains('\\') {
           return Err("Invalid filename".to_string());
       }

       let resource_dir = app.path().resource_dir().map_err(|e| e.to_string())?;
       let file_path = resource_dir.join("resources/wiki").join(&filename);

       std::fs::read_to_string(&file_path).map_err(|e| e.to_string())
   }
   ```
2. Register the command:
   ```rust
   .invoke_handler(tauri::generate_handler![list_wiki_pages, read_wiki_page])
   ```
3. In the frontend, call it and display:
   ```typescript
   const content = await invoke<string>("read_wiki_page", { filename: "index.md" });
   ```
4. Render in JSX:
   ```tsx
   <pre style={{ whiteSpace: "pre-wrap" }}>{content}</pre>
   ```

---

# Task 3: Register a Custom URI Scheme

### Task

Instead of reading files through commands, register a **custom URI scheme** so the webview can load embedded content directly via URLs like `wikiapp://wiki/index.md`.

Tauri 2 allows you to register custom protocol handlers using `tauri::Builder::register_uri_scheme_protocol`. This lets the webview treat your custom URIs like regular HTTP URLs.

- Register a custom protocol named `wikiapp` in your Tauri builder.
- The protocol should serve files from the embedded `resources/wiki/` directory.
- Set the correct MIME type based on file extension (`.md` -> `text/plain`, `.html` -> `text/html`).

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `tauri::Builder::default().register_uri_scheme_protocol("wikiapp", |_ctx, request| { ... })`.
- Parse the request URI to extract the file path after the scheme.
- Use `tauri::http::Response::builder()` to construct the response.
- The request URI will look like `wikiapp://localhost/wiki/index.md` — extract the path portion.

### Solution

1. In `src-tauri/src/lib.rs`, modify the builder setup to register the protocol:
   ```rust
   use tauri::http::Response;

   tauri::Builder::default()
       .register_uri_scheme_protocol("wikiapp", |ctx, request| {
           let uri = request.uri().path();
           // Remove leading slash: "/wiki/index.md" -> "wiki/index.md"
           let path = uri.trim_start_matches('/');

           let resource_dir = ctx.app_handle().path().resource_dir()
               .expect("failed to get resource dir");
           let file_path = resource_dir.join("resources").join(path);

           match std::fs::read(&file_path) {
               Ok(content) => {
                   let mime = if path.ends_with(".md") {
                       "text/plain; charset=utf-8"
                   } else if path.ends_with(".html") {
                       "text/html; charset=utf-8"
                   } else {
                       "application/octet-stream"
                   };

                   Response::builder()
                       .header("Content-Type", mime)
                       .body(content)
                       .unwrap()
               }
               Err(_) => Response::builder()
                   .status(404)
                   .body("Not Found".as_bytes().to_vec())
                   .unwrap(),
           }
       })
       .invoke_handler(tauri::generate_handler![list_wiki_pages, read_wiki_page])
   ```
2. Now in the frontend, you can fetch content using the custom scheme:
   ```typescript
   const response = await fetch("wikiapp://localhost/wiki/index.md");
   const content = await response.text();
   ```

---

# Task 4: Serve HTML Through Custom Protocol

### Task

Enhance your custom protocol to serve **rendered HTML** instead of raw Markdown. This demonstrates how custom protocols can serve rich content to the webview.

- Add the `pulldown-cmark` crate to your Rust dependencies for Markdown-to-HTML conversion.
- Modify the `wikiapp` protocol handler to:
  - Detect `.md` files and convert them to HTML before serving.
  - Wrap the HTML output in a basic HTML document with inline styles.
  - Serve the result with `text/html` MIME type.
- In the frontend, display the rendered content in an `<iframe>` with `src="wikiapp://localhost/wiki/index.md"`.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Add to `Cargo.toml`: `pulldown-cmark = "0.12"`.
- Use `pulldown_cmark::Parser` and `pulldown_cmark::html::push_html` to convert Markdown to HTML.
- Wrap in `<html><body style="font-family: sans-serif; padding: 20px;">...</body></html>`.
- Use an `<iframe>` in React to display the content seamlessly.

### Solution

1. Add the dependency in `src-tauri/Cargo.toml`:
   ```toml
   [dependencies]
   pulldown-cmark = "0.12"
   ```
2. Update the protocol handler in `src-tauri/src/lib.rs`:
   ```rust
   use pulldown_cmark::{Parser, html};

   // Inside the wikiapp protocol handler, replace the Ok(content) branch:
   Ok(content) => {
       if path.ends_with(".md") {
           let md_string = String::from_utf8_lossy(&content);
           let parser = Parser::new(&md_string);
           let mut html_output = String::new();
           html::push_html(&mut html_output, parser);

           let full_html = format!(
               r#"<!DOCTYPE html>
               <html><head><meta charset="utf-8"></head>
               <body style="font-family: -apple-system, sans-serif; padding: 20px; line-height: 1.6;">
               {html_output}
               </body></html>"#
           );

           Response::builder()
               .header("Content-Type", "text/html; charset=utf-8")
               .body(full_html.into_bytes())
               .unwrap()
       } else {
           // Serve other files as-is
           let mime = if path.ends_with(".html") {
               "text/html; charset=utf-8"
           } else {
               "application/octet-stream"
           };
           Response::builder()
               .header("Content-Type", mime)
               .body(content)
               .unwrap()
       }
   }
   ```
3. In the React frontend, use an iframe to display the wiki page:
   ```tsx
   <iframe
     src="wikiapp://localhost/wiki/index.md"
     style={{ width: "100%", height: "80vh", border: "1px solid #ccc", borderRadius: 8 }}
     title="Wiki Content"
   />
   ```

---

# Task 5: Use the Asset Protocol

### Task

Tauri provides a **built-in `asset://` protocol** for serving files from the filesystem securely. Learn how it works alongside your custom protocol.

- Enable the asset protocol scope in your capabilities to allow serving files from the resources directory.
- Create an `images/` folder inside `resources/wiki/` with a sample image (or use a small placeholder).
- Update your Markdown files to reference images using the `asset://` protocol.
- Configure the CSP (Content Security Policy) in `tauri.conf.json` to allow loading from both `wikiapp:` and `asset:` schemes.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- The asset protocol is enabled via the `"security"` section in `tauri.conf.json`.
- CSP must include `img-src asset: https://asset.localhost;` to allow image loading.
- Add `"assetProtocol": { "enable": true, "scope": ["**"] }` under `"security"` (or use the `asset-protocol-scope` capability).
- Reference images in HTML as `asset://localhost/path/to/image.png`.

### Solution

1. Add a sample image to `src-tauri/resources/wiki/images/` (any small `.png` file).
2. Update `tauri.conf.json` to allow the asset protocol and adjust CSP:
   ```json
   "security": {
     "csp": "default-src 'self' wikiapp: asset: https://asset.localhost; img-src 'self' asset: https://asset.localhost; style-src 'self' 'unsafe-inline'",
     "assetProtocol": {
       "enable": true,
       "scope": ["$RESOURCE/resources/**"]
     }
   }
   ```
3. In your Markdown-to-HTML conversion, you can now reference images. Update `advanced.md`:
   ```markdown
   # Advanced Topics
   ## Custom Protocols
   Tauri supports custom URI schemes for serving local content.
   ![Diagram](asset://localhost/resources/wiki/images/diagram.png)
   ```
4. Don't forget to include images in the bundle:
   ```json
   "bundle": {
     "resources": ["resources/wiki/*", "resources/wiki/images/*"]
   }
   ```

---

# Task 6: Custom Protocol with Query Parameters

### Task

Extend the `wikiapp` protocol to support **query parameters** for dynamic behavior. Implement a `?theme=dark` parameter that changes the rendered HTML styling.

- Parse query parameters from the request URI.
- Support `?theme=dark` and `?theme=light` (default to light).
- Apply different CSS styles based on the theme parameter.
- Update the frontend to include a theme toggle that changes the iframe `src` URL.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint

- Use `request.uri().query()` to get the query string.
- Parse the query string manually or use the `url` crate.
- Change the `<body>` style based on the theme: dark uses `background: #1a1a2e; color: #e0e0e0`.
- In React, toggle the iframe src between `wikiapp://localhost/wiki/page.md?theme=light` and `?theme=dark`.

### Solution

1. Update the protocol handler to parse the theme query parameter:
   ```rust
   // Inside the wikiapp protocol handler, after extracting the path:
   let query = request.uri().query().unwrap_or("");
   let theme = if query.contains("theme=dark") { "dark" } else { "light" };

   let (bg, fg) = match theme {
       "dark" => ("#1a1a2e", "#e0e0e0"),
       _ => ("#ffffff", "#333333"),
   };
   ```
2. Update the HTML template to use theme colors:
   ```rust
   let full_html = format!(
       r#"<!DOCTYPE html>
       <html><head><meta charset="utf-8"></head>
       <body style="font-family: -apple-system, sans-serif; padding: 20px;
                    line-height: 1.6; background: {bg}; color: {fg};">
       {html_output}
       </body></html>"#
   );
   ```
3. In the React frontend, add a theme toggle:
   ```tsx
   const [theme, setTheme] = useState<"light" | "dark">("light");
   const [page, setPage] = useState("index.md");

   <button onClick={() => setTheme(t => t === "light" ? "dark" : "light")}>
     Toggle Theme
   </button>
   <iframe
     src={`wikiapp://localhost/wiki/${page}?theme=${theme}`}
     style={{ width: "100%", height: "80vh", border: "none" }}
   />
   ```

---

# Task 7: Phase Summary — Full Code Review

### Task

Review the complete code for your Local Wiki Viewer. Compare your implementation against the full solution below.

### Solution

**`src-tauri/Cargo.toml`** (relevant dependencies):
```toml
[dependencies]
tauri = { version = "2", features = [] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
pulldown-cmark = "0.12"
```

**`src-tauri/tauri.conf.json`** (relevant sections):
```json
{
  "bundle": {
    "resources": ["resources/wiki/*", "resources/wiki/images/*"]
  },
  "security": {
    "csp": "default-src 'self' wikiapp: asset: https://asset.localhost; img-src 'self' asset: https://asset.localhost; style-src 'self' 'unsafe-inline'",
    "assetProtocol": {
      "enable": true,
      "scope": ["$RESOURCE/resources/**"]
    }
  }
}
```

**`src-tauri/src/lib.rs`**:
```rust
use pulldown_cmark::{Parser, html};
use tauri::http::Response;

#[tauri::command]
fn list_wiki_pages(app: tauri::AppHandle) -> Result<Vec<String>, String> {
    let resource_dir = app.path().resource_dir().map_err(|e| e.to_string())?;
    let wiki_dir = resource_dir.join("resources/wiki");

    let mut pages = Vec::new();
    let entries = std::fs::read_dir(&wiki_dir).map_err(|e| e.to_string())?;
    for entry in entries {
        let entry = entry.map_err(|e| e.to_string())?;
        let path = entry.path();
        if path.is_file() {
            if let Some(name) = entry.file_name().to_str() {
                if name.ends_with(".md") {
                    pages.push(name.to_string());
                }
            }
        }
    }
    pages.sort();
    Ok(pages)
}

#[tauri::command]
fn read_wiki_page(app: tauri::AppHandle, filename: String) -> Result<String, String> {
    if filename.contains("..") || filename.contains('/') || filename.contains('\\') {
        return Err("Invalid filename".to_string());
    }

    let resource_dir = app.path().resource_dir().map_err(|e| e.to_string())?;
    let file_path = resource_dir.join("resources/wiki").join(&filename);
    std::fs::read_to_string(&file_path).map_err(|e| e.to_string())
}

#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .register_uri_scheme_protocol("wikiapp", |ctx, request| {
            let uri = request.uri();
            let path = uri.path().trim_start_matches('/');
            let query = uri.query().unwrap_or("");
            let theme = if query.contains("theme=dark") { "dark" } else { "light" };

            let resource_dir = ctx.app_handle().path().resource_dir()
                .expect("failed to get resource dir");
            let file_path = resource_dir.join("resources").join(path);

            match std::fs::read(&file_path) {
                Ok(content) => {
                    if path.ends_with(".md") {
                        let md_string = String::from_utf8_lossy(&content);
                        let parser = Parser::new(&md_string);
                        let mut html_output = String::new();
                        html::push_html(&mut html_output, parser);

                        let (bg, fg) = match theme {
                            "dark" => ("#1a1a2e", "#e0e0e0"),
                            _ => ("#ffffff", "#333333"),
                        };

                        let full_html = format!(
                            r#"<!DOCTYPE html>
<html><head><meta charset="utf-8"></head>
<body style="font-family: -apple-system, sans-serif; padding: 20px;
             line-height: 1.6; background: {bg}; color: {fg};">
{html_output}
</body></html>"#
                        );

                        Response::builder()
                            .header("Content-Type", "text/html; charset=utf-8")
                            .body(full_html.into_bytes())
                            .unwrap()
                    } else {
                        let mime = if path.ends_with(".html") {
                            "text/html; charset=utf-8"
                        } else if path.ends_with(".png") {
                            "image/png"
                        } else {
                            "application/octet-stream"
                        };
                        Response::builder()
                            .header("Content-Type", mime)
                            .body(content)
                            .unwrap()
                    }
                }
                Err(_) => Response::builder()
                    .status(404)
                    .body("Not Found".as_bytes().to_vec())
                    .unwrap(),
            }
        })
        .invoke_handler(tauri::generate_handler![list_wiki_pages, read_wiki_page])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**`src/App.tsx`**:
```tsx
import { useState, useEffect } from "react";
import { invoke } from "@tauri-apps/api/core";

function App() {
  const [pages, setPages] = useState<string[]>([]);
  const [currentPage, setCurrentPage] = useState("index.md");
  const [theme, setTheme] = useState<"light" | "dark">("light");

  useEffect(() => {
    invoke<string[]>("list_wiki_pages").then(setPages);
  }, []);

  return (
    <div style={{ display: "flex", height: "100vh" }}>
      <nav style={{ width: 200, padding: 16, borderRight: "1px solid #ccc" }}>
        <h3>Wiki Pages</h3>
        {pages.map((page) => (
          <div
            key={page}
            onClick={() => setCurrentPage(page)}
            style={{
              cursor: "pointer",
              padding: "4px 8px",
              background: page === currentPage ? "#e0e0e0" : "transparent",
              borderRadius: 4,
            }}
          >
            {page.replace(".md", "")}
          </div>
        ))}
        <hr />
        <button onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}>
          Theme: {theme}
        </button>
      </nav>
      <main style={{ flex: 1 }}>
        <iframe
          src={`wikiapp://localhost/wiki/${currentPage}?theme=${theme}`}
          style={{ width: "100%", height: "100%", border: "none" }}
          title="Wiki Content"
        />
      </main>
    </div>
  );
}

export default App;
```

---

# Congratulations!

You've completed Phase 8.1! You now understand:

- **Embedding binary resources** into your Tauri app bundle
- **Custom URI schemes** with `register_uri_scheme_protocol`
- **Serving dynamic content** (Markdown-to-HTML) through custom protocols
- **The built-in `asset://` protocol** and its security scoping
- **Query parameter handling** in custom protocols
- **CSP configuration** for custom schemes
