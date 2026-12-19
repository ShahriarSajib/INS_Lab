# Lab 3 — Symmetric Encryption & Hashing (CSE-478)

This folder contains the Lab 3 notebook.

## Contents
- `CSE478_Lab3.ipynb` — full lab (Tasks 1–7) with runnable shell/Python cells.
- `lab3_files/` — created automatically when you run the notebook; holds all generated plaintext/ciphertext/image/hash files (zip this folder for submission).

## How to run
1. Open `CSE478_Lab3.ipynb` in Jupyter.
2. Run cells top to bottom. Requirements: `openssl`, Python 3, and `Pillow` (`pip install pillow`) for the image preview in Task 2.

## Tasks covered
1. AES-128 in ECB/CBC/CFB (+OFB note) — encrypt/decrypt verification
2. ECB vs CBC on a BMP picture (header-preserving trick instead of GHex)
3. Ciphertext corruption (single-bit flip) — effect per mode
4. Padding (CBC block boundary / padding sizes)
5. Message digests (SHA-256/MD5/SHA-1, property changes)
6. HMAC with different key lengths
7. Avalanche effect (single-bit input flip) + bit-difference count
