# Lab 4 — Programming Symmetric & Asymmetric Crypto (CSE-478)

This folder contains the Lab 4 notebook.

## Contents
- `Lab4_Crypto.ipynb` — full lab (Parts 1–7).
- `lab4_files/` — created automatically when you run the notebook; holds generated keys, sample files, ciphertexts, signatures, and `timing_graphs.png`.

## Requirements
- Python 3
- `pycryptodome` (Crypto)
- `matplotlib`

Install (if missing):
```bash
python3 -m pip install --user pycryptodome matplotlib
```

## How to run
1. Open `Lab4_Crypto.ipynb` in Jupyter.
2. Run cells top to bottom (`Kernel -> Restart & Run All`).
3. For the interactive menu, uncomment `menu()` in Part 6 and run that cell.

## Parts covered
1. Key generation (AES-128/256, RSA-2048) stored in `lab4_files/keys/`
2. AES encryption/decryption (128/256-bit, ECB and CFB)
3. RSA encryption/decryption (OAEP, SHA-256)
4. RSA signature (RSASSA-PSS, SHA-256) + verify
5. SHA-256 file hashing
6. Interactive CLI-style menu
7. Execution-time vs key size (AES & RSA) + graphs
