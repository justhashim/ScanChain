# ScanChain

Product authenticity checks: hash a product document, record the hash (chain writes are mocked), and hand out a QR code that anyone in the supply chain can scan. A prototype for the BNB Chain ecosystem, and the chain parts are still mocked.

## What it does

- Manufacturers register, log in and upload a document for a product batch (10 MB limit). The server computes its SHA-256 hash.
- Each upload produces a QR code for the product, which can be downloaded.
- Suppliers log in and scan a QR code. Each scan is recorded with the supplier's name and location.
- Dashboards for manufacturers and suppliers show batches and scans. Products can be searched.
- `/api/verify` is meant to compare the hash stored for a product with the hash of the document at its storage URL; while the storage and chain layers are mocked, it can't detect a changed file yet.
- Demo logins for a manufacturer and a supplier.

## How it works

A Flask app (`app.py`) with a JWT auth blueprint (`routes/auth_routes.py`). The pages in `public/` are static HTML served by Flask.

Upload flow: hash the file, store it through `greenfield_service`, record the hash through `blockchain_service`, save the batch in a JSON file under `data/`, generate the QR code.

`contracts/ProductAuthenticity.sol` holds product hashes, owners and timestamps (`storeProductHash`, `getProductHash`, `getProductInfo`, `productExists`). It is not wired to the app. Today:

- `greenfield_service.py` is hardcoded to `mode = 'mock'`. It keeps a local copy of the file and returns a Greenfield-style URL. The code for a real upload exists but is never selected.
- `blockchain_service.py` doesn't talk to BSC. It returns a transaction hash derived from the product ID and file hash, and `get_product_hash` returns a hash derived from the product ID, so `/api/verify` doesn't check a real on-chain value yet.
- Storage is JSON files in `data/`, not a database.

## Stack

- Python 3.13, Flask, flask-jwt-extended, bcrypt
- web3 and eth-account (installed, not yet used for real calls), Solidity
- qrcode with Pillow
- uv for dependencies, Docker and docker-compose files included

## Run it locally

```bash
uv sync
uv run python app.py      # http://localhost:5000
```

With Docker: `docker compose up --build` (reads `.env`, mounts `data/`).

Env vars, all optional in the current mock mode: `JWT_SECRET_KEY`, `BSC_CONTRACT_ADDRESS`, `BSC_RPC_URL`, `GREENFIELD_RPC`, `BUCKET_ID`, `GREENFIELD_ACCOUNT_ADDRESS`, `PRIVATE_KEY`. There is no `.env.example`.

`test_app.py` is an environment check script, not a test suite, and it expects variable names the app doesn't use.

## Notes

Built for the BNB Chain ecosystem (the package is still named `bnb-hack`). The earlier README listed a live deployment and a demo video; both links are dead now, so I removed them. `JWT_SECRET_KEY` falls back to a hardcoded test value and `data/` holds demo user records, so don't deploy it as is. The earlier README says MIT, but there is no `LICENSE` file, so none is claimed here.
