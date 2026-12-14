<div align="center">

# 🌐 Proxy Checker

**Concurrent checker for authenticated SOCKS5 and HTTP proxies**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![requests](https://img.shields.io/badge/requests-SOCKS%20support-2C5BB4)
![Threads](https://img.shields.io/badge/concurrency-15%20threads-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

Reads a list of proxies, tests each one through Cloudflare's trace endpoint (SOCKS5 first, then HTTP), and saves the working ones.

## 🧩 How it works

```mermaid
flowchart LR
    A[proxies.txt] --> B[ThreadPoolExecutor<br/>15 workers]
    B --> C{SOCKS5 request<br/>to 1.1.1.1 trace}
    C -- 200/204 --> W[Mark working SOCKS5]
    C -- fail --> D{HTTP request}
    D -- 200/204 --> X[Mark working HTTP]
    D -- fail --> Y[Skip]
    W --> O[working_proxies.txt]
    X --> O
```

## 🚀 Usage

**1. Install** (Python 3.10+):

```bash
git clone https://github.com/Patric-svg/proxy-checker.git
cd proxy-checker
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

**2. Create `proxies.txt`** in the same folder, one proxy per line in the form `ip:port:username:password`:

```text
203.0.113.10:1080:alice:secret1
198.51.100.25:8080:bob:secret2
```

**3. Run**

```bash
python checker.py
```

Working proxies are printed as `[+] WORKING (SOCKS5)` or `(HTTP)` and saved to `working_proxies.txt`.

## ⚙️ Settings

Edit the constants at the top of `checker.py`:

| Setting | Default | Meaning |
|---|---|---|
| `TEST_URL` | `https://1.1.1.1/cdn-cgi/trace` | Endpoint used to test each proxy |
| `TIMEOUT` | `8` | Seconds before a single test gives up |
| `MAX_THREADS` | `15` | Proxies tested at the same time |

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| `FileNotFoundError: proxies.txt` | Input file missing or script run from another folder | Create `proxies.txt` next to `checker.py` and run from that folder |
| `ModuleNotFoundError: No module named 'requests'` | Dependencies not installed | `pip install -r requirements.txt` inside the virtual environment |
| No SOCKS5 proxy ever works, even known-good ones | SOCKS support (PySocks) missing; the error is swallowed silently | Install `requests[socks]` (included in `requirements.txt`) |
| "Found 0 working proxies" with a valid list | Lines without username and password are skipped | Use the `ip:port:username:password` format on every line |
| Very slow run | Many dead proxies each wait for the timeout | Lower `TIMEOUT` or raise `MAX_THREADS` carefully |
| Every test fails | Your network blocks `1.1.1.1` | Change `TEST_URL` to another endpoint you're allowed to reach |

## ⚖️ Responsible use

Only test proxies and networks that you own or are authorised to assess. Do not use this tool to bypass access controls, evade monitoring or conduct unauthorised scanning.

## 📌 Status

Educational utility. Validate behaviour and error handling before using it in an operational workflow. See [SECURITY.md](SECURITY.md) for reporting issues.

## 📄 License

Released under the [MIT License](LICENSE).
