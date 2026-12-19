<div align="center">

# VESSA

**A self-hosted web application firewall that runs regex rules and a DistilBERT classifier side by side.**

[![Python](https://img.shields.io/badge/python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/status-beta-yellow?style=flat-square)](#status)

</div>

Regex WAFs are fast and predictable, but one encoding the rules didn't expect is enough to get through. ML classifiers catch more variants, but they're hard to trust alone. VESSA runs both on every request and lets them check each other.

## Where it fits

- **In front of an app you already run.** Start the reverse proxy, point traffic at it, and VESSA screens every request before it reaches your backend. No code changes.
- **Inside a Python web app.** Add it as FastAPI middleware, or as WSGI middleware for Flask and Django.
- **As an analysis API for your own systems.** Send a request's IP, path, headers and body to `/analyze-request`, or check an IP, domain or URL against reputation data, and get back a verdict your system can act on. `firewall-app/examples/client_integration.py` shows a client.
- **Training your own detector.** `dataset-generator` builds labeled HTTP traffic (SQL and NoSQL injection, XSS, path traversal, command injection, template injection, XXE, JWT attacks and more), and `absolution` trains the DistilBERT models on it.

## How it decides

Each request goes down three paths in parallel:

1. **Rules.** Signature checks for SQL injection, XSS, path traversal (including double encoding), command injection and NoSQL operators.
2. **Models.** A DistilBERT binary classifier says *attack or not*; a 19-class model says *what kind*. A decision cascade settles disagreements, and energy-based out-of-distribution scoring flags requests unlike anything in training instead of guessing.
3. **Threat intel.** YARA rules and IP reputation.

```mermaid
flowchart LR
    Q[Request] --> R[Signature rules]
    Q --> M[DistilBERT<br/>attack or not + 19 classes]
    Q --> I[YARA + IP reputation]
    R --> D{Decision cascade}
    M --> D
    I --> D
    D --> A[block · monitor · simulate · challenge]
```

The result is one of four actions you configure: block, monitor, simulate or challenge. Every decision shows up on a React dashboard with attack categories and source IP trends.

## Quick start

```bash
git clone https://github.com/Infernus007/Vessa.git
cd Vessa
docker compose up --build
```

Then open the dashboard at `http://localhost:5173`, create an account and generate an API key in Settings. The API runs on `http://localhost:8000` with docs at `/docs`.

To check detection is working:

```bash
docker compose exec backend python verify_detection.py
```

## Protect an app you already run

VESSA can sit in front of any HTTP backend without code changes:

```bash
cd firewall-app
poetry install
poetry run python -m services.waf.reverse_proxy --backend http://localhost:3000 --port 8080 --mode block
```

Send traffic to port 8080 instead of 3000. It also runs as FastAPI middleware or WSGI middleware for Flask and Django.

## Status

VESSA is beta. It's a good fit for staging environments, security research and learning how ML fits into a WAF. It isn't ready to guard production data on its own:

- Backend test coverage is around 25%, and there are no published load tests yet.
- The models were trained on about 50K samples and haven't been measured on real production traffic, so the false positive rate is unknown.
- Threat intel ships with demo data; plug in a real feed such as AbuseIPDB.

## License

Apache 2.0. Built by [Jash Naik](https://jashnaik-portfolio.vercel.app).
