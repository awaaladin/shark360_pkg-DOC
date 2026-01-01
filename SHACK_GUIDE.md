# 🛖 SHACK 2.0: The Foundation Guide

SHACK is a **Secure, High-performance, Autonomous, Compressed, and Kinematic** full-stack framework. It is designed to be the foundation for modern web apps, mobile backends (Flutter/React Native), and high-performance microservices.

---

## 🚀 Getting Started

### 1. Create a New Project
```bash
shackset create my_awesome_app
```

### 2. Project Structure
- `shack.py`: **The Control Core**. Use this to run and manage your project.
- `app.py`: **API Core**. Serve your logic and JS entry points.
- `static/index.js`: **Frontend Entry**. ES6 JS where your logic lives.
- `core/settings.py`: **Registry**. Registry for SECURITY and DATABASE settings.

---

## 🛠️ Coding in SHACK

### JavaScript-First Frontend
SHACK 2.0 uses **`static/index.js`** as its primary heartbeat. The HTML and CSS provided are shells for testing and design validation.
- **Backend Connection**: Done via `import` in JS or `fetch` calls to the SHACK API.
- **Adjustable Security**: Change `SECURITY['RATE_LIMIT']` in `settings.py`.

### Kinematic Error Reporting
SHACK provides exact locations for failures:
- `🔴 KINEMATIC ERROR: [Message] | Location: Line [Number]`

### Mobile App Integration (Flutter/React Native)
SHACK is built for mobile first. The `RenderingAPI` response automatically formats data for easy consumption by mobile apps.
- **Default DB**: S360chain (personal, immutable blockchain-style storage).
- **Mobile Endpoint**: Use `/api/v1/sync` for high-speed state synchronization.

### Swapping Databases
To change the default S360 database, update `core/settings.py`:
```python
DATABASE = {
    'ENGINE': 'shack.db.adapters.PostgresAdapter', # Example
    'NAME': 'my_external_db',
}
```

---

## 🌐 Multi-Language Support
SHACK is unique because it supports Python, JavaScript (Node.js), and C++ natively. These backends connect through the **S360 Node** and **RenderingAPI**, allowing you to share state and logic across languages just like linking HTML and Python in legacy frameworks.

- **Python**: Best for quick development and ORM features.
- **JavaScript**: Use `shack_node.js` for high-concurrency microservices.
- **C++**: Use `shack_core.hpp` for heavy computations, crypto, or low-latency logic (Kinematic Performance).

You can run them individually or bridge them via the internal **S360 Node Network**.

---

## ⛏️ Mining & Rewards (shack a)
The framework includes a decentralized reward system powered by the **S360 Node Network**.

- **Internal Reserve**: If you mine without specifying an address, rewards are consolidated in the `internal_reserve` within your S360 DB.
- **Start Mining**:
  ```bash
  shackset mine --address your_wallet_address
  ```
- **Claiming Rewards**: If you started mining into the internal reserve, you can transfer your 50 shack a rewards to a personal wallet later:
  ```bash
  shack-shield claim --to_addr your_wallet_address
  ```

---

## 📦 Modular Installation
SHACK 2.0 is built as a set of independent high-performance modules. You can download the full framework or just specific components:

- **Full Package (Framework + Shield + S360 DB)**:
  `pip install shack-framework[full]`
- **Framework Only**:
  `pip install shack-framework[framework]`
- **Shield Only (S360chain & Cryptography)**:
  `pip install shack-framework[shield]`

---

## 🛡️ Security (SHACK SHIELD)
- **Integrity Enforcement**: SHACK checks its own core files (`_shack_shield`) at startup.
- **Auto-Hardening**: Every project comes with built-in rate limiting and XSS protection.
- **Immutable Storage**: Data stored in S360chain cannot be tampered with by external actors.

---

## ⚠️ Error Messaging
SHACK uses **Kinematic Error Handling**. Instead of cryptic traces, SHACK provides actionable feedback:
- `🚨 SHACK CORE BREACH`: Indicates core security files are missing or modified.
- `⚠️ ADAPTER ERROR`: Database connection failed or adapter is incompatible.
- `🔴 ROUTE MISMATCH`: The requested endpoint does not exist in the routing table.

---

## 🏃 Running the Project
```bash
python shack.py run --port 8000
```
Your project is now live, secure, and ready for Web or Mobile connections.
