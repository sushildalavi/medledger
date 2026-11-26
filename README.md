# medledger

A coursework prototype of an audit log for access to electronic health records. A gateway encrypts each access event
and sends the same hash-chained block to three audit nodes, each of which signs and stores its own copy. The assignment
goals were privacy, identification and authorization, queries, immutability and decentralization. The
[limitations](#limitations) section says where the implementation falls short of them.

It is not suitable for real patient data.

## How it works

```
CLI or web UI  --HTTPS-->  gateway :9000  --HTTPS-->  companyA :8001
                                                      companyB :8002
                                                      companyC :8003
```

Writing an event:

1. A doctor or admin posts `patient_id` and an action (`create`, `delete`, `change`, `query`, `print` or `copy`).
2. The gateway reads the chain tip from `companyA`, derives a per-patient key, encrypts the record with AES-256-GCM and
   builds the block. Outside the ciphertext, a stored block identifies the patient only by an HMAC of the ID.
3. Each node checks the index, previous hash, event ID and block hash, signs the hash with its Ed25519 key and appends
   the block to its `chain.jsonl`.
4. In `strict` mode the gateway reports success after three acknowledgements; in `quorum` mode after two.

Reading: the gateway fetches blocks from `companyA` only and decrypts them. A patient can read only their own records.

Verification (`GET /verify`): each node replays its chain from the genesis block, recomputing hashes, checking links and
verifying its own signatures. The gateway then compares the stored block hashes across the three chains.

## Layout

```
gateway/      Flask service: authentication, roles, replication, queries, verification, web UI hosting
node/         Flask service: audit node (run three times)
medcrypto/    AES-GCM, HKDF, HMAC, PBKDF2, Ed25519, tokens, canonical JSON, TLS certificate generation
web/          single-page UI in plain HTML, CSS and JavaScript
cli.py        client: login, access, query, query-all, verify
attacker.py   edits a node's chain file to simulate an insider
seed.py       creates users, keys, secrets, TLS certificates and genesis blocks
scripts/      runLocal.sh, demo.sh, tamperDemo.sh, reset.sh
```

Running `seed.py` creates `config.json`, `keys/`, `certs/` and `data/`; running the services adds `logs/`. All are
ignored by Git.

## Running it

Requires Python 3.10 or newer. The scripts below were run on macOS with Python 3.10 and 3.14.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python seed.py
./scripts/runLocal.sh      # gateway on :9000, nodes on :8001-8003; Ctrl+C stops them
```

In a second terminal, with the virtual environment active:

```bash
./scripts/demo.sh          # logs in, writes all six actions, queries, verifies
./scripts/tamperDemo.sh    # tampers with companyA three times and verifies after each
```

The three tamper steps accumulate on the same chain, so the second and third verifications would fail even if their own
change went unnoticed. To start clean, stop the services, run `./scripts/reset.sh`, then `python seed.py`.

For the web UI, open <https://127.0.0.1:9000> and accept the self-signed certificate warning.

The CLI can also be used directly:

```bash
python cli.py access --user doctor_01 --patient patient_01 --action query
python cli.py query --user patient_01 --patient patient_01
python cli.py query-all --user audit_company_A
python cli.py verify --user admin
```

## Users and roles

`seed.py` creates `patient_01` to `patient_10`, `doctor_01` to `doctor_03`, `audit_company_A`, `audit_company_B`,
`audit_company_C` and `admin`. Each password is `pw_<username>`.

| Role | Can do |
|---|---|
| patient | Query their own records |
| doctor | Write access events |
| audit | Query all records |
| admin | Write events, query all, view encrypted node storage |

Any signed-in user, whatever the role, can run verification.

## HTTP API

Gateway endpoints. Tokens are sent as `Authorization: Bearer <token>` and expire after one hour.

| Endpoint | Roles |
|---|---|
| `POST /auth/login` with `{"user", "password"}` | none |
| `POST /ehr/access` with `{"patient_id", "action", "timestamp"?}` | doctor, admin |
| `GET /audit/patient/<patient_id>` | patient (own), audit, admin |
| `GET /audit/all` | audit, admin |
| `GET /verify` | any signed-in user |
| `GET /nodes`, `GET /admin/storage/<node_id>` | admin |
| `GET /health`, `GET /`, `GET /web/<file>` | none |

Each node serves `GET /node/health` openly, and `GET /node/chain`, `GET /node/verify` and `POST /node/append` to
callers that send the node's `X-Gateway-Auth` value.

## Configuration

`seed.py` writes `config.json`. The setting meant to be edited is `replication.mode` (`strict` or `quorum`). Restart the
gateway after changing it, and note that running `seed.py` again overwrites the file.

## Cryptography

| Concern | Mechanism |
|---|---|
| Record encryption | AES-256-GCM; associated data is the canonical JSON of `index`, `event_id`, `patient_id_hash` |
| Per-patient keys | HKDF-SHA256 from one master secret |
| Patient index | HMAC-SHA256 of the patient ID |
| Block linkage | SHA-256 hash chain |
| Node attestation | Ed25519 signature over the block hash |
| Gateway to node | HMAC-SHA256 of the request body with a per-node shared secret |
| Transport | TLS with self-signed certificates; clients verify against the generated certificates |
| Tokens | HMAC-SHA256 signed JSON |
| Passwords | PBKDF2-HMAC-SHA256, 200,000 iterations, per-user salt |

## Tamper detection

Observed by running `attacker.py` against one node and then verifying:

| Change to one node's file | That node's own replay | Cross-node hash comparison |
|---|---|---|
| `modify-ciphertext` | fails | no difference reported |
| `delete-block` | fails | reports differences |
| `modify-prev-hash` | fails | no difference reported |

All three leave the system status `compromised`. Two of them are caught only because the node honestly replays its own
file: the comparison reads each block's stored `hash` field, and the gateway neither recomputes hashes nor checks
signatures. A malicious node that reports a valid replay and keeps the stored hashes would not be detected.

## Limitations

Design:

- All services read one `config.json`, which contains the master, index and token secrets and every node's shared
  secret. Any audit node can therefore decrypt every record and forge tokens, so the audit companies are not separated
  from the gateway in the way the design intends.
- Running nodes on other machines does not work with what `seed.py` generates. `seed.py` issues certificates only for `127.0.0.1`
  and `localhost`, so TLS verification of a remote node fails, and each node needs the shared `config.json` described
  above. Nodes load their public keys from that file too.
- `companyA` is a single point of failure and trust for reads and for choosing the next block, in both modes. If it is
  down, writes and queries return HTTP 500. If its file is altered, queries can silently omit records.
- The gateway trusts one bundle of all three node certificates rather than pinning one certificate to each node.
- The `X-Gateway-Auth` value for read requests is the HMAC of an empty body, so it never changes for a given node.

Consistency:

- A write is not atomic. In `strict` mode a rejected write stays on every node that accepted it. If companyB or companyC
  misses a write while down, the other nodes keep growing and all later writes are rejected, even after it returns.
- There is no catch-up protocol, so a node that misses a write stays behind in either mode.
- Concurrent writes are not serialised. In test runs, parallel requests were often rejected, sometimes left the chains
  diverged, and once left a node with an invalid chain of its own.

Behaviour:

- Events can be written for any patient ID, but `query-all` only decrypts `patient_01` to `patient_10` and drops others
  without an error.
- Records that fail to decrypt are skipped silently. Queries do not verify the chain first.
- Doctors report access events themselves; there is no real EHR system behind them.
- In the web UI, the Storage Inspector's Reload button does nothing, and the overview shows a block count of 0 to
  non-admin users while the chains are healthy.

Prototype shortcuts:

- Secrets and private keys are files on local disk; there is no KMS or HSM.
- Services run on the Flask development server.
- Passwords are predictable, there is no rate limiting or token revocation, and the web UI keeps the token in
  `localStorage`.
- Equal patient HMACs let anyone reading a chain file count events per patient.
- Collusion between all three nodes is out of scope.

There are no automated tests. The demo scripts are the end-to-end check.

## Dependencies

| Package | Used for |
|---|---|
| Flask | gateway and node HTTP servers |
| cryptography | AES-256-GCM, Ed25519, HKDF, RSA and X.509 certificate generation |
| requests | HTTPS calls from the gateway and CLI |

The rest is the Python standard library: `argparse`, `base64`, `collections`, `datetime`, `functools`, `hashlib`,
`hmac`, `ipaddress`, `json`, `os`, `pathlib`, `secrets`, `sys`, `threading`, `time` and `uuid`.
