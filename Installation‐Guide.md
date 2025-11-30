# Installation Guide

## Prerequisites

Before installing, ensure you have the following tools installed on your system:

1. **Python 3.9+**: [Download Python](https://www.python.org/downloads/)
2. **Node.js 16+**: [Download Node.js](https://nodejs.org/)
3. **Rust**: Required for building the Desktop UI (Tauri).
    * **Windows**: Download and run `rustup-init.exe` from [rustup.rs](https://rustup.rs/).
    * **macOS/Linux**: Run `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`

---

## 🖥️ Desktop Agent Installation

### 1. Clone the Repository

```bash
git clone https://github.com/AnandBinuArjun/ai-credential-hygiene.git
cd ai-credential-hygiene
```

### 2. Backend Setup (Python)

It is recommended to use a virtual environment.

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

**macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Frontend Setup (React + Tauri)

```bash
cd ui
npm install
```

---

## ☁️ Cloud Backend (Optional)

If you want to use the fleet monitoring dashboard, you need to run the cloud server.

**Requirements**: Docker & Docker Compose.

```bash
cd cloud
docker-compose up -d --build
```

The server will start at `http://localhost:8080`.

---

## 📱 Mobile App (Optional)

**Requirements**: Expo CLI.

```bash
cd mobile
npm install
npx expo start
```

Scan the QR code with the **Expo Go** app on your phone.
