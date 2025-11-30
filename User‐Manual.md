# User Manual

## Running the Application

### 1. Start the Backend Service

Open a terminal in the project root:

```bash
python run_backend.py
```

You should see output indicating the server is running at `http://127.0.0.1:8000`.

### 2. Launch the UI

Open a second terminal in the `ui` folder:

```bash
cd ui
npm run tauri dev
```

The application window will open.

---

## Performing a Scan

1. **Dashboard**: On the main screen, click the **"Start Scan"** button.
2. **Progress**: The app will show a progress bar as it scans:
    * **Browsers**: Chrome, Edge, Brave.
    * **Files**: Desktop, Documents, Downloads.
    * **Git**: Any repositories found in the above folders.
3. **Results**: Once complete, you will see a list of **Findings**.

## Interpreting Findings

Each finding card displays:

* **Source**: Where the secret was found (e.g., `Chrome`, `file://...`).
* **Risk Score**: A number from 0-100.
  * 🟢 **0-30 (Low)**: Strong password, no reuse.
  * 🟡 **31-70 (Medium)**: Weak password OR reused.
  * 🔴 **71-100 (High)**: Exposed in plain text, git history, or highly reused.
* **Issues**: Tags like `weak_password`, `reused_password`, `exposed_in_git`.

## Configuration

The configuration file is located at:

* **Windows**: `%LOCALAPPDATA%\AI Credential Hygiene Assistant\config.json`
* **macOS**: `~/Library/Application Support/AI Credential Hygiene Assistant/config.json`
* **Linux**: `~/.config/ai-credential-hygiene-assistant/config.json`

**Example Config:**

```json
{
  "scan_paths": [
    "C:\\Users\\Anand\\Desktop",
    "C:\\Users\\Anand\\Documents"
  ],
  "include_browser_scans": true,
  "include_git_scans": true,
  "cloud_url": "http://localhost:8080"
}
```
