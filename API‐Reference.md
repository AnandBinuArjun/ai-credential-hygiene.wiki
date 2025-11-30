# API Reference

## Local Agent API

**Base URL**: `http://127.0.0.1:8000`

### `POST /scan/start`

Triggers a full scan of all configured sources.

* **Response**:

    ```json
    {
      "status": "success",
      "findings_count": 15,
      "duration_seconds": 2.5
    }
    ```

### `GET /findings`

Retrieves all stored findings (decrypted).

* **Response**: Array of `CredentialFinding` objects.

---

## Cloud API

**Base URL**: `http://YOUR_SERVER_IP:8080`

### `POST /api/v1/agents/heartbeat`

Registers an agent or updates its last-seen status.

* **Body**:

    ```json
    {
      "agent_id": "laptop-01",
      "hostname": "Anand-Laptop",
      "os": "Windows"
    }
    ```

### `POST /api/v1/findings/sync`

Receives a batch of findings from an agent.

* **Body**: Array of finding objects (Metadata only).
* **Note**: `secret_hash` is mandatory, `preview` is forbidden.
