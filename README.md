# INS Lab (CSE-478)

## Structure
- `Lab3/` — Symmetric Encryption & Hashing (OpenSSL + Python notebook)
- `Lab4/` — Programming Symmetric & Asymmetric Crypto (PyCryptodome notebook)
- `Lab5/` — Securing Apache Web Server (root CA, HTTPS, SNI) — **run in WSL/Ubuntu**
- `Lab6/` — Securing Apache Web Server (2): HTTP→HTTPS redirect, `.htpasswd` auth, MySQL auth — **run in WSL/Ubuntu after Lab 5**
- `Lab_Manual_2/` — manual/checkpoint notebooks

## Python environment & kernel (WSL/Ubuntu)
All notebooks are set to the **`Python (ins-lab)`** kernel (`ins-lab` kernelspec).
It points to a **WSL-native** virtual environment at `~/ins-lab-venv` (on ext4, not `/mnt/c`):
a venv on the Windows-mounted drive makes Jupyter kernel startup ~10x slower and can time out.

The kernel is already registered (`~/.local/share/jupyter/kernels/ins-lab/kernel.json`).
To recreate it from scratch:

```bash
# in a WSL/Ubuntu terminal (NOT Windows PowerShell / Windows Python)
python3 -m venv ~/ins-lab-venv
source ~/ins-lab-venv/bin/activate
pip install -r requirements.txt
python -m ipykernel install --user --name ins-lab --display-name "Python (ins-lab)"
```

Select **Python (ins-lab)** via `Kernel -> Change Kernel` in Jupyter/VS Code.
If you use VS Code on Windows, install the **Remote - WSL** extension and open the folder inside WSL
(`code .` from a WSL terminal) so Windows VS Code can see the `ins-lab` kernel.
Do **not** use the Windows `base` (Anaconda Python 3.13) kernel for this repo:
Lab 5 needs `os.geteuid()`, `sudo`, `/etc/hosts`, Apache2 and Unix file permissions, which only exist in Linux.

## Lab 5 setup (WSL2 + Windows browser)
1. Open the repo **inside WSL** and use the `Python (ins-lab)` kernel.
2. Run cells **one at a time** — the lab stops at browser checkpoints.
3. Cell 0 asks for your Ubuntu sudo password once and creates `~/lab5/` with the CA, keys and certs.
4. Apache and `openssl s_server` run inside WSL on `127.0.0.1`. WSL2 forwards `localhost` to Windows,
   but **the Windows browser does not read WSL's `/etc/hosts`**, so add the lab names once in an
   elevated Windows PowerShell:
   ```powershell
   Add-Content C:\Windows\System32\drivers\etc\hosts "127.0.0.1 example.com www.example.com webserverlab.com www.webserverlab.com"
   ipconfig /flushdns
   ```
5. Import `~/lab5/ca.crt` (from Windows: `\\wsl$\Ubuntu-22.04\home\sajib\lab5\ca.crt`,
   adjust distro/user if yours differs) as a trusted root CA in your browser, then do the checkpoints.
6. After the lab, remove the CA from the browser and the added lines from the Windows hosts file
   (exact commands are in the notebook's Cleanup section).

## Running the notebooks
1. Activate the venv and start JupyterLab from WSL:
   ```bash
   source ~/ins-lab-venv/bin/activate
   cd "/mnt/c/New folder (5)/INS_Lab"
   jupyter lab
   ```
   (or open the folder in VS Code with the Remote - WSL extension: `code .`).
   > If you see `Jupyter command 'jupyter-lab' not found`, you ran the partial system `jupyter` in
   > `~/.local/bin` — activate `~/ins-lab-venv` first, or run `~/ins-lab-venv/bin/jupyter lab`.
2. Select **Python (ins-lab)** as the kernel.
3. Lab 3 / Lab 4 / `Lab_Manual_2`: `Kernel -> Restart & Run All`.
4. Lab 5: run cell by cell and use the browser at Checkpoints 1–4.
5. Lab 6: run cell by cell after Lab 5, entering your sudo password when cell 2 asks.
   The defaults target `example.com` (`DOCROOT=/var/www/example.com/html`, both `:80` and `:443`
   vhosts in `/etc/apache2/sites-enabled/example.com.conf`). Edit `DOMAIN`, `DOCROOT`,
   `HTTP_CONF` and `SSL_CONF` in the Setup cell if your Lab 5 site differs.
   Task 3 installs `mysql-server` and `libaprutil1-dbd-mysql`.
