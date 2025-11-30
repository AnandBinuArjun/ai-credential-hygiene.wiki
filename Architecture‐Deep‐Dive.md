# Architecture Deep Dive

## Hybrid Model: Local Agent + Cloud Sync

The system uses a **Split-Knowledge Architecture** to ensure security while enabling fleet management.

### 1. The Local Agent (Trusted Zone)

The agent running on the user's machine is the **only** component that ever sees the raw secrets.

* **Collectors**: Python modules that interface with OS APIs (like `pywin32` for DPAPI) to extract secrets.
* **Memory Hygiene**: Secrets are held in memory variables (e.g., `_secret_value`) only for the duration of the `ScanService.run_full_scan()` method. They are not serialized to JSON or written to disk in plain text.
* **Encryption**: Before storage, secrets are encrypted using `AES-GCM-256`. The key is derived from a master key, which is itself encrypted using the OS Keychain (Windows DPAPI).

### 2. The Cloud Backend (Untrusted Zone)

The cloud server is treated as "untrusted" regarding the actual secret values.

* **Data Received**:
  * `agent_id`: Hostname/UUID.
  * `secret_hash`: SHA-256 hash of the secret (salted).
  * `risk_score`: Integer (0-100).
  * `metadata`: File path, username, domain.
* **Purpose**: The cloud uses this data to generate aggregate reports (e.g., "5 agents have critical risks") without knowing *what* the passwords are.

---

## Component Diagram

```mermaid
graph TD
    subgraph "User Device (Trusted)"
        Browser[Chrome/Edge DB]
        Files[Filesystem]
        Git[Git Repos]
        
        Collector[Collector Module]
        Analysis[Analysis Engine]
        LocalDB[(Encrypted SQLite)]
        
        Browser --> Collector
        Files --> Collector
        Git --> Collector
        Collector --> Analysis
        Analysis --> LocalDB
    end
    
    subgraph "Cloud (Untrusted)"
        API[FastAPI Server]
        PG[(PostgreSQL)]
        
        Analysis -- "Sync (Metadata Only)" --> API
        API --> PG
    end
```
