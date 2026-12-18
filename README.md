# 🔐 Cryptography Lab — Experiment 12

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![PyCryptodome](https://img.shields.io/badge/PyCryptodome-AES-green)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Course](https://img.shields.io/badge/Course-Cryptography-orange)

> Implementation and analysis of AES security modes, classical cryptography, and modular arithmetic.

---

## 📌 Experiments

| Experiment | Topic | Status |
|---|---|---|
| **12A** | AES Security Analysis — ECB vs CBC | ✅ Complete |
| **12B** | Classical Cryptography, Modular Arithmetic & AES-CBC | ✅ Complete |

---

# 🔐 Experiment 12A — AES Security Analysis

Experiment 12A demonstrates AES-128 encryption and decryption using:

- AES-128
- ECB Mode
- CBC Mode
- PKCS#7 Padding
- Initialization Vector (IV)
- Ciphertext Block Analysis
- ECB vs CBC Security Comparison

## 🔎 Key Observation

### ECB

```text
Identical Plaintext Blocks
          ↓
    Independent AES
          ↓
Identical Ciphertext Blocks
          ↓
     Pattern Leakage