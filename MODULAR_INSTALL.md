# S360 Modular Installation Guide

You can install only the parts of S360 that you need, or the entire system at once.

## 1. Python Modular Installation
The Python package is divided into modules. You can install specific dependencies:

### Install Only Core (Cryptography Engine)
```bash
pip install shack360
```

### Install S360chain & Node System
```bash
pip install "shack360[chain]"
```

### Install Everything
```bash
pip install "shack360[full]"
```

---

## 2. Node.js Only
If you only want the Node.js implementation of the SHACK360 engine:
1. Navigate to the `node/` folder.
2. Install dependencies (if any):
   ```bash
   npm install
   ```
3. Use `index.js` as your module.

---

## 3. C++ Only (High Performance)
If you only want the C++ hashing accelerator:
1. Navigate to `shack360/chain/extensions/`.
2. Compile the `hasher.cpp` using the provided `build_ext.py` or your compiler:
   ```bash
   g++ -shared -o hasher.dll hasher.cpp
   ```

---

## 4. S360 Database Only
The `S360` database logic is built into the `S360chain.py` file. It automatically compresses and encrypts your data to save space.

*   **Compression**: Uses `zlib` to shrink large data.
*   **Encryption**: Uses `SHACK360` (1,000,000 iterations).
*   **Storage**: Binary `.s360` files in the `S360/` directory.
