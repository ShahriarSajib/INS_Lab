# INS Lab (CSE-478)

## Structure
- `Lab3/` — Symmetric Encryption & Hashing (OpenSSL + Python notebook)
- `Lab4/` — Programming Symmetric & Asymmetric Crypto (PyCryptodome notebook)
- `Lab_Manual_2/` — manual/checkpoint notebooks

## Python environment (for Lab 4 / notebooks)
A local virtual environment is used so dependencies don't depend on the system/Jupyter kernel.

```bash
# create (once)
python3 -m venv .venv

# activate
source .venv/bin/activate        # Linux/macOS/WSL
# .venv\Scripts\activate         # Windows PowerShell

# install dependencies
pip install -r requirements.txt

# register as a Jupyter kernel (so the notebook uses this env)
python -m ipykernel install --user --name ins-lab --display-name "Python (ins-lab)"
```

Then open the notebook and select the **Python (ins-lab)** kernel (`Kernel -> Change Kernel`), and run top-to-bottom.
