Building, code signing, auto-updates, CI/CD pipelines, and app store distribution for Tauri 2 desktop applications.

# Task 0: Build for All Desktop Platforms

### Task
Build your Task Manager app into distributable packages for **macOS**, **Windows**, and **Linux**. Understand the different bundle formats Tauri produces for each platform.

Run the build command and explore the output artifacts:
- macOS: `.dmg`, `.app`
- Windows: `.msi`, `.exe` (NSIS installer)
- Linux: `.deb`, `.rpm`, `.AppImage`

Configure your `src-tauri/tauri.conf.json` with proper app metadata before building.

### Hint
- Use `cargo tauri build` to create production bundles.
- The `bundle` section in `tauri.conf.json` controls which formats are produced.
- You can only build for the OS you're currently running on (cross-compilation requires CI/CD).
- Set `identifier` to a reverse-domain format (e.g., `com.yourname.taskmanager`).

### Solution
1. Update `src-tauri/tauri.conf.json` with app metadata:
   ```json
   {
     "productName": "Task Manager",
     "version": "1.0.0",
     "identifier": "com.yourname.taskmanager",
     "bundle": {
       "active": true,
       "icon": [
         "icons/32x32.png",
         "icons/128x128.png",
         "icons/128x128@2x.png",
         "icons/icon.icns",
         "icons/icon.ico"
       ],
       "targets": "all",
       "macOS": {
         "minimumSystemVersion": "10.15"
       },
       "windows": {
         "wix": null,
         "nsis": {}
       },
       "linux": {
         "deb": {},
         "rpm": {},
         "appimage": {}
       }
     }
   }
   ```
2. Generate app icons from a source image (1024x1024 PNG):
   ```bash
   cargo tauri icon path/to/your-icon.png
   ```
3. Build the app:
   ```bash
   cargo tauri build
   ```
4. Find the output artifacts:
   ```bash
   ls src-tauri/target/release/bundle/
   ```
   On macOS, you'll see `macos/` (containing the `.app`) and `dmg/` (containing the `.dmg`).

---

# Task 1: Code Signing on macOS

### Task
macOS requires apps to be **code signed** and **notarized** for distribution. Without this, users see a scary "unidentified developer" warning or the app is blocked entirely.

Set up code signing for your Tauri app:
- Sign the app with an Apple Developer certificate
- Submit the app for notarization with Apple
- Verify the notarization succeeded

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- You need an Apple Developer account ($99/year) and a "Developer ID Application" certificate.
- Tauri automatically signs and notarizes if the right environment variables are set.
- The key env vars are: `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD` (app-specific password), and `APPLE_TEAM_ID`.
- Create an app-specific password at https://appleid.apple.com.

### Solution
1. Install your Developer ID certificate in Keychain Access. Verify it's available:
   ```bash
   security find-identity -v -p codesigning
   ```
   Note the identity string (e.g., `Developer ID Application: Your Name (TEAM_ID)`).

2. Create an app-specific password at https://appleid.apple.com under "Sign-In and Security" > "App-Specific Passwords".

3. Set the environment variables before building:
   ```bash
   export APPLE_SIGNING_IDENTITY="Developer ID Application: Your Name (TEAM_ID)"
   export APPLE_ID="your@email.com"
   export APPLE_PASSWORD="your-app-specific-password"
   export APPLE_TEAM_ID="YOUR_TEAM_ID"
   ```

4. Build with signing and notarization:
   ```bash
   cargo tauri build
   ```
   Tauri will automatically sign and submit for notarization when these env vars are set.

5. Verify notarization:
   ```bash
   xcrun stapler validate src-tauri/target/release/bundle/macos/Task\ Manager.app
   ```

6. For CI/CD, store these values as GitHub Actions secrets rather than hardcoding them.

---

# Task 2: Code Signing on Windows

### Task
Windows apps should be signed with a code signing certificate to avoid SmartScreen warnings. Set up code signing for Windows builds.

Configure your Tauri project to sign Windows installers with a certificate.

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- You need a code signing certificate from a CA (e.g., DigiCert, Sectigo) or a self-signed cert for testing.
- Tauri uses `signtool.exe` on Windows — configure it via the `windows` section in `tauri.conf.json`.
- For NSIS bundles, signing is configured through `nsis` settings.
- In CI/CD, use Azure SignTool or similar for EV certificates.

### Solution
1. Configure Windows signing in `src-tauri/tauri.conf.json`:
   ```json
   {
     "bundle": {
       "windows": {
         "certificateThumbprint": "YOUR_CERT_THUMBPRINT",
         "digestAlgorithm": "sha256",
         "timestampUrl": "http://timestamp.digicert.com"
       }
     }
   }
   ```

2. For local development with a PFX file, set the environment variables:
   ```powershell
   $env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = "your-cert-password"
   ```

3. For CI/CD with GitHub Actions, use `signtool` or Azure SignTool:
   ```yaml
   - name: Import certificate
     env:
       CERTIFICATE: ${{ secrets.WINDOWS_CERTIFICATE }}
       CERTIFICATE_PASSWORD: ${{ secrets.WINDOWS_CERTIFICATE_PASSWORD }}
     run: |
       echo $CERTIFICATE | base64 --decode > certificate.pfx
       certutil -f -p $CERTIFICATE_PASSWORD -importpfx certificate.pfx
   ```

4. Build the signed app:
   ```powershell
   cargo tauri build
   ```

---

# Task 3: Auto-Updates with tauri-plugin-updater

### Task
Implement **auto-updates** so your app can update itself without requiring users to manually download new versions. Use `tauri-plugin-updater` with a static JSON endpoint.

Set up:
- The updater plugin in your Tauri app
- A JSON update manifest served from a URL (GitHub Releases or a static server)
- Frontend UI that checks for updates and prompts the user

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Install `tauri-plugin-updater` via `cargo tauri add updater`.
- The updater needs a **public key** to verify update signatures — generate it with `cargo tauri signer generate`.
- The update manifest JSON tells the app where to download the new version and its signature.
- You can host the manifest on GitHub Releases using the `latest.json` pattern.

### Solution
1. Generate signing keys for the updater:
   ```bash
   cargo tauri signer generate -w ~/.tauri/myapp.key
   ```
   This creates a private key (`myapp.key`) and outputs the public key. **Save both securely.**

2. Add the updater plugin:
   ```bash
   cargo tauri add updater
   ```

3. Configure the updater in `src-tauri/tauri.conf.json`:
   ```json
   {
     "plugins": {
       "updater": {
         "pubkey": "YOUR_PUBLIC_KEY_HERE",
         "endpoints": [
           "https://github.com/yourname/taskmanager/releases/latest/download/latest.json"
         ]
       }
     }
   }
   ```

4. Set the signing key environment variable before building:
   ```bash
   export TAURI_SIGNING_PRIVATE_KEY=$(cat ~/.tauri/myapp.key)
   export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="your-password"
   ```

5. Build — Tauri will generate a `.sig` file alongside each bundle:
   ```bash
   cargo tauri build
   ```

6. Create the update check UI in your frontend:
   ```typescript
   import { check } from '@tauri-apps/plugin-updater';
   import { relaunch } from '@tauri-apps/plugin-process';

   async function checkForUpdates() {
     const update = await check();
     if (update) {
       console.log(`Update available: ${update.version}`);

       // Download and install
       await update.downloadAndInstall((event) => {
         switch (event.event) {
           case 'Started':
             console.log(`Downloading ${event.data.contentLength} bytes`);
             break;
           case 'Progress':
             console.log(`Downloaded ${event.data.chunkLength} bytes`);
             break;
           case 'Finished':
             console.log('Download complete');
             break;
         }
       });

       // Restart the app
       await relaunch();
     }
   }
   ```

7. Add updater permissions to your capability file:
   ```json
   "permissions": [
     "updater:default",
     "process:allow-restart"
   ]
   ```

---

# Task 4: CI/CD with GitHub Actions

### Task
Set up a **GitHub Actions** workflow that automatically builds your Tauri app for **macOS**, **Windows**, and **Linux** on every release tag push. The workflow should:

- Build on all three platforms in parallel
- Sign the macOS build
- Upload artifacts to a GitHub Release
- Generate the updater `latest.json` manifest

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- Use the official `tauri-apps/tauri-action` GitHub Action — it handles building, signing, and publishing.
- Matrix strategy lets you build on `ubuntu-latest`, `windows-latest`, and `macos-latest` in parallel.
- Trigger on `push: tags: ['v*']` to build only when you tag a release.
- Store signing keys and passwords as GitHub Actions secrets.

### Solution
1. Create `.github/workflows/release.yml`:
   ```yaml
   name: Release

   on:
     push:
       tags:
         - 'v*'

   jobs:
     publish-tauri:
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

         - name: Setup Node
           uses: actions/setup-node@v4
           with:
             node-version: lts/*

         - name: Install Rust stable
           uses: dtolnay/rust-toolchain@stable
           with:
             targets: ${{ matrix.platform == 'macos-latest' && 'aarch64-apple-darwin,x86_64-apple-darwin' || '' }}

         - name: Install Linux dependencies
           if: matrix.platform == 'ubuntu-22.04'
           run: |
             sudo apt-get update
             sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev

         - name: Install frontend dependencies
           run: npm install

         - name: Build and release
           uses: tauri-apps/tauri-action@v0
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
             releaseName: 'Task Manager v__VERSION__'
             releaseBody: 'See the assets to download this version.'
             releaseDraft: true
             prerelease: false
             args: ${{ matrix.args }}
   ```

2. Add secrets to your GitHub repository under Settings > Secrets and variables > Actions:
   - `TAURI_SIGNING_PRIVATE_KEY` — your updater signing private key
   - `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` — the key password
   - `APPLE_SIGNING_IDENTITY`, `APPLE_ID`, `APPLE_PASSWORD`, `APPLE_TEAM_ID` — for macOS signing

3. Tag and push a release:
   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

4. The `tauri-action` will automatically create a GitHub Release with all platform bundles and the `latest.json` updater manifest.

---

# Task 5: App Store Distribution Considerations

### Task
Understand the requirements for distributing your Tauri app through platform-specific app stores: **macOS App Store**, **Microsoft Store**, and **Linux package managers** (Snap, Flatpak).

Research and document:
- What additional entitlements and sandbox requirements does the macOS App Store require?
- What's the process for submitting to the Microsoft Store?
- How do you create a Snap or Flatpak package for Linux?

If you're not sure how to proceed, check the Hint tab or the Solution tab.

### Hint
- macOS App Store apps must be sandboxed with specific entitlements — Tauri provides a `macOS > entitlements` config.
- Microsoft Store accepts MSIX packages — Tauri can produce these.
- For Linux, Snap and Flatpak have their own manifest files (`snapcraft.yaml`, `flatpak.json`).
- Not all Tauri features work in sandboxed environments — audit your plugin usage.

### Solution
1. **macOS App Store** — Add entitlements in `src-tauri/tauri.conf.json`:
   ```json
   {
     "bundle": {
       "macOS": {
         "entitlements": "./Entitlements.plist",
         "signingIdentity": "3rd Party Mac Developer Application: Your Name",
         "providerShortName": "YOUR_TEAM_ID"
       }
     }
   }
   ```
   Create `src-tauri/Entitlements.plist`:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
   <plist version="1.0">
   <dict>
       <key>com.apple.security.app-sandbox</key>
       <true/>
       <key>com.apple.security.network.client</key>
       <true/>
       <key>com.apple.security.files.user-selected.read-write</key>
       <true/>
   </dict>
   </plist>
   ```

2. **Microsoft Store** — Configure MSIX output:
   - Register as a Microsoft Partner Center developer
   - Configure your app identity in Partner Center
   - Use `cargo tauri build` — Tauri can generate MSIX if configured
   - Submit the MSIX package through Partner Center

3. **Linux Snap** — Create a `snap/snapcraft.yaml`:
   ```yaml
   name: task-manager
   version: '1.0.0'
   summary: A simple task manager built with Tauri
   description: |
     Cross-platform task manager application.
   base: core22
   grade: stable
   confinement: strict

   apps:
     task-manager:
       command: task-manager
       extensions: [gnome]
       plugs:
         - network
         - home

   parts:
     task-manager:
       plugin: dump
       source: src-tauri/target/release/bundle/appimage/
       source-type: local
   ```

4. Build and publish:
   ```bash
   # Snap
   snapcraft
   snapcraft upload task-manager_1.0.0_amd64.snap

   # Flatpak (requires flatpak-builder)
   flatpak-builder --repo=repo build-dir com.yourname.taskmanager.yml
   ```

---

# Task 6: Phase Summary — Full CI/CD and Distribution Review

### Task
You've set up a complete build and distribution pipeline. Review the full configuration to verify your setup.

### Solution

**Build configuration** in `src-tauri/tauri.conf.json`:
```json
{
  "productName": "Task Manager",
  "version": "1.0.0",
  "identifier": "com.yourname.taskmanager",
  "app": {
    "security": {
      "csp": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; connect-src ipc: https://ipc.localhost; object-src 'none'"
    }
  },
  "bundle": {
    "active": true,
    "icon": [
      "icons/32x32.png",
      "icons/128x128.png",
      "icons/128x128@2x.png",
      "icons/icon.icns",
      "icons/icon.ico"
    ],
    "targets": "all",
    "macOS": {
      "minimumSystemVersion": "10.15"
    },
    "windows": {
      "certificateThumbprint": null,
      "digestAlgorithm": "sha256",
      "timestampUrl": "http://timestamp.digicert.com",
      "nsis": {}
    }
  },
  "plugins": {
    "updater": {
      "pubkey": "YOUR_PUBLIC_KEY",
      "endpoints": [
        "https://github.com/yourname/taskmanager/releases/latest/download/latest.json"
      ]
    }
  }
}
```

**Distribution checklist:**
```
[macOS]
  ✓ Developer ID certificate installed
  ✓ App-specific password for notarization
  ✓ Entitlements configured (if App Store)

[Windows]
  ✓ Code signing certificate from trusted CA
  ✓ MSIX configuration (if Microsoft Store)

[Linux]
  ✓ .deb, .rpm, .AppImage bundles generated
  ✓ Snap/Flatpak manifests (if publishing to stores)

[CI/CD]
  ✓ GitHub Actions workflow builds all platforms
  ✓ Signing keys stored as GitHub secrets
  ✓ Auto-updater manifest generated on release

[Auto-Updates]
  ✓ Signing keypair generated and secured
  ✓ Updater plugin configured with public key
  ✓ Frontend update check UI implemented
```

# Congratulations!
You've mastered building and distributing Tauri apps! You can now build for all desktop platforms, code sign on macOS and Windows, set up auto-updates, and automate everything with CI/CD. Next up: Performance Optimization.
