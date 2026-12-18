# Cryptography & Network Security Lab — Experiment 12

![Python](https://img.shields.io/badge/Python-3.11+-blue)
![PyCryptodome](https://img.shields.io/badge/PyCryptodome-AES-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

Implementation and analysis of **AES block cipher modes (ECB vs CBC)**, **classical ciphers**, and **modular arithmetic** in Python.

---

## Experiments Overview

| Experiment | Topic | Script | Status |
|---|---|---|---|
| **12A** | AES-128 Security Analysis — ECB vs CBC | `12A_AES_ECB_CBC/experiment12_aes.py` | Complete |
| **12B** | Classical Cryptography, Modular Arithmetic & AES-CBC | `12B_Classical_Cryptography/experiment12B_cryptography.py` | Complete |

---

## Experiment 12A — AES Security Analysis (ECB vs CBC)

Demonstrates AES-128 encryption, decryption, PKCS#7 padding, and block-level ciphertext analysis across two modes:

- **ECB Mode (`MODE_ECB`)**: Encrypts each 16-byte plaintext block independently with the same key, so identical aligned plaintext blocks produce identical ciphertext blocks (pattern leakage).
- **CBC Mode (`MODE_CBC`)**: Uses a random 16-byte Initialization Vector (IV) and chains each plaintext block with the previous ciphertext block before encryption, hiding repeated patterns.

---

## Experiment 12B — Classical Cryptography, Modular Arithmetic & AES-CBC

Implements and verifies:

1. **Caesar Cipher** — Monoalphabetic shift encryption and decryption
2. **Euclidean Algorithm** — Greatest Common Divisor (`GCD`)
3. **Extended Euclidean Algorithm & Modular Inverse** — Multiplicative inverse modulo `m`
4. **Affine Cipher** — Linear substitution cipher modulo 26
5. **Vigenere Cipher** — Polyalphabetic substitution cipher
6. **Congruence Relation** — Verification of modular congruence (`a ≡ b (mod m)`)
7. **Fermat's Little Theorem** — Verification of `a^(p-1) ≡ 1 (mod p)`
8. **Chinese Remainder Theorem (CRT)** — Solving systems of simultaneous congruences
9. **AES-CBC** — Modern symmetric-key encryption with PKCS#7 padding and random IV

---

## Project Structure

```text
CNS_EXP12/
├── 12A_AES_ECB_CBC/
│   └── experiment12_aes.py
├── 12B_Classical_Cryptography/
│   └── experiment12B_cryptography.py
├── screenshots/
│   ├── 12A_Security_Analysis.png
│   └── 12B_Final_Verification.png
├── README.md
├── RESULTS.md
├── requirements.txt
└── LICENSE
```

---

## Setup & Usage

1. Install dependencies (Python 3.11+ recommended):

```bash
python -m pip install -r requirements.txt
```

2. Run Experiment 12A:

```bash
python 12A_AES_ECB_CBC/experiment12_aes.py
```

3. Run Experiment 12B:

```bash
python 12B_Classical_Cryptography/experiment12B_cryptography.py
```

---

## Output Screenshots

### Experiment 12A — Security Analysis
![Experiment 12A Output](screenshots/12A_Security_Analysis.png)

### Experiment 12B — Final Verification
![Experiment 12B Output](screenshots/12B_Final_Verification.png)

See [RESULTS.md](RESULTS.md) for the test verification summary.
