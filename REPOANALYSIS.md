# credstash — RepoDocs
_Generated on 2026-05-11_

Now I have enough information to produce the analysis.

## Summary

### Overview
credstash is a fork of the open-source utility (`LuminalOSS/credstash`, later `fugue/credstash`) that manages secrets using AWS KMS for key wrapping and AWS DynamoDB for encrypted storage. The repo hosts a single-file Python CLI plus library (`credstash.py`) that other engineers / scripts can call to `put`, `get`, `getall`, `list`, `delete`, and `setup` credentials in DynamoDB, encrypted by a KMS master key (default alias `alias/credstash`). In this org it appears to be vendored / mirrored for internal use; the only org-specific additions on the local `master` branch are a scheduled TruffleHog secrets-scan GitHub Actions workflow.

### Tech Stack
| Category | Technology | Version |
|----------|-----------|---------|
| Language | Python | 2.6 / 2.7 / 3.3 / 3.4 / pypy-5.4 (per `.travis.yml`) |
| Framework | argparse CLI + boto3 library | n/a |
| Database | AWS DynamoDB (table default `credential-store`) | n/a |
| Build Tool | setuptools (`setup.py`) | n/a |
| CI/CD | Travis CI (`.travis.yml`) + GitHub Actions (`.github/workflows/secrets-scan.yml`) | n/a |
| Cloud/Infra | AWS (KMS, DynamoDB, STS) | n/a |
| Crypto | `cryptography` (AES-CTR + HMAC) | `>=1.5` |
| AWS SDK | `boto3` | `>=1.1.1` |
| Optional | PyYAML (for YAML `getall` output) | `==3.10` (optional-requirements) / `>=3.10` (extras) |

### Consumers
| Consumer | Type | How They Use It |
|----------|------|----------------|
| Developers / operators | CLI | `credstash put/get/getall/list/delete/setup` via the `credstash` console-script entry point declared in `setup.py` |
| Python scripts | Library | `import credstash` and call `getSecret`, `getAllSecrets`, `putSecret`, `listSecrets`, `deleteSecrets`, `createDdbTable` |
| AWS KMS | External | `generate_data_key` and `decrypt` calls via `boto3.client('kms')` (`KeyService`) |
| AWS DynamoDB | External | Item storage / scan / query / put / delete on the configurable credential-store table |
| AWS STS | External | `sts:AssumeRole` via `get_assumerole_credentials` when `-n/--arn` is passed |
| GitHub Actions (TruffleHog) | CI | `secrets-scan.yml` runs scheduled secrets scanning of the repo and posts Slack alerts to `#github-token-scan` |
| Travis CI | CI | Legacy `.travis.yml` runs `nosetests` across multiple Python interpreters |

### Dependencies on Org Repos
_None — this is a single-file standalone Python CLI/library that depends only on PyPI packages (`cryptography`, `boto3`, `PyYAML`) and AWS services. No org-internal modules are imported._

### External Integrations
| Service | Purpose | Integration Type |
|---------|---------|-----------------|
| AWS KMS | Generate/decrypt data keys (envelope encryption of credentials) | SDK (boto3) |
| AWS DynamoDB | Store, query, scan, and delete encrypted credential items | SDK (boto3) |
| AWS STS | AssumeRole for cross-account credential access | SDK (boto3) |
| Slack | Failure notifications from the secrets-scan workflow (webhook env var `SLACK_WEBHOOK`) | Webhook (outbound) |
| TruffleHog (edplato/trufflehog-actions-scan) | Scan repo for committed secrets on a schedule | SDK (GitHub Action) |

### Async & Scheduled Work
| Channel / Job | Type | Direction | Purpose |
|--------------|------|-----------|---------|
| `.github/workflows/secrets-scan.yml` | GitHub Actions scheduled workflow (cron `0 14 * * 1-5`) | N/A (job) | Weekday 14:00 UTC TruffleHog scan; on failure posts to Slack `#github-token-scan` |

### Upgrade Alerts
| Dependency | Current Version | Issue | Severity |
|-----------|----------------|-------|----------|
| Python | 2.6 / 2.7 / 3.3 / 3.4 (per `.travis.yml`) | All listed interpreters are end-of-life; Python 2 was EOL 2020-01-01, Python 3.3/3.4 EOL years ago | Severe |
| PyYAML | `==3.10` (pinned in `optional-requirements.txt`) | Pinned version is affected by known CVEs (e.g. CVE-2017-18342, CVE-2019-20477, CVE-2020-1747) due to unsafe `yaml.load` defaults in pre-5.1 releases | Critical |
| cryptography | `>=1.5` (lower bound only) | Floor allows multiple historic CVEs (e.g. CVE-2018-10903, CVE-2020-25659); permissive `>=` allows install of any version | Severe |
| boto3 | `>=1.1.1` (lower bound only) | Floor allows extremely old releases with EOL botocore/urllib3 transitive deps | Severe |
| Travis CI | `.travis.yml` present, `nosetests` | `travis-ci.org` shut down; `nose` itself is unmaintained — pipeline is effectively non-functional | Severe |

## API Reference

### CLI subcommands (from `get_parser`, lines 661–785)
Global flags on all subcommands:
- `-r/--region <region>` — AWS region (else `AWS_DEFAULT_REGION` env, else `~/.aws/config`, else `us-east-1`).
- `-t/--table <name>` — DynamoDB table (default `credential-store`).
- `-p/--profile <name>` *or* `-n/--arn <role-arn>` — mutually exclusive auth selectors.

| Subcommand | Arguments | Behavior |
|---|---|---|
| `setup` | (none) | `createDdbTable` — creates the DynamoDB table with HASH `name` + RANGE `version`, provisioned 1/1 RCU/WCU. |
| `put` | `credential value [context k=v...]` `-k/--key` (default `alias/credstash`) `-v/--version` `-a/--autoversion` `-d/--digest` (one of `SHA, SHA224, SHA256, SHA384, SHA512, RIPEMD, WHIRLPOOL, MD5`; default `SHA256`) | Encrypts `value` with a KMS-wrapped data key and stores it. `value` may be `@filename` or `-` (stdin). Fails on duplicate `(name,version)` via DynamoDB `ConditionExpression`. |
| `get` | `credential [context k=v...]` `-n/--noline` `-v/--version` | Decrypts and prints the latest (or specific) version. Supports `*` wildcard expansion via `expand_wildcard`. |
| `getall` | `[context k=v...]` `-v/--version` `-f/--format {json,csv,dotenv,yaml}` (yaml only if PyYAML installed) | Decrypts and emits every secret. |
| `list` | (none) | Prints `name -- version N` for every row (sorted). |
| `delete` | `credential` | Scans for matching `name` and deletes every version. |

### Library (public functions in `credstash.py`)
- `listSecrets(region=None, table="credential-store", **session_kwargs) -> list[{name,version}]` — DynamoDB scan with projection.
- `putSecret(name, secret, version="", kms_key="alias/credstash", region=None, table="credential-store", context=None, digest="SHA256", **session_kwargs)` — Envelope-encrypts and conditionally puts the item; raises `KmsError` on KMS failure, `ClientError(ConditionalCheckFailedException)` on duplicate.
- `getSecret(name, version="", region=None, table="credential-store", context=None, dynamodb=None, kms=None, **session_kwargs) -> str` — Returns decrypted UTF-8 secret; raises `ItemNotFound`, `KmsError`, `IntegrityError`.
- `getAllSecrets(version="", region=None, table="credential-store", context=None, credential=None, session=None, **session_kwargs) -> dict[name -> plaintext]` — Optional `credential` wildcard filter.
- `deleteSecrets(name, region=None, table="credential-store", **session_kwargs)` — Scans and deletes all versions of `name`.
- `createDdbTable(region=None, table="credential-store", **session_kwargs)` — Creates the table (HASH `name`, RANGE `version`, 1/1 throughput) and waits via `table_exists` waiter.
- `getHighestVersion(name, region=None, table="credential-store", **session_kwargs)` — Returns the latest stored version string (used by `--autoversion`).
- `get_session(...)`, `get_assumerole_credentials(arn)`, `get_session_params(profile, arn)` — Auth/session plumbing; `get_session` memoizes a single `boto3.Session`.
- Crypto primitives (effectively internal but module-level): `seal_aes_ctr_legacy`, `open_aes_ctr_legacy`, `_seal_aes_ctr`, `_open_aes_ctr`, `_get_hmac`, `_halve_key`, `get_digest`, `paddedInt`, `expand_wildcard`, `key_value_pair`, `value_or_filename`, `csv_dump`, `dotenv_dump`.

### Exceptions
`KmsError`, `IntegrityError` (HMAC mismatch on decrypt), `ItemNotFound`.

### DynamoDB schema (created by `createDdbTable`)
- Hash key: `name` (S)
- Range key: `version` (S, zero-padded to 19 digits via `paddedInt`)
- Item attributes: `key` (b64 KMS-wrapped data key), `contents` (b64 AES-CTR ciphertext), `hmac` (hex), `digest` (e.g. `SHA256`).
- Crypto: 64-byte KMS-generated data key, halved into a 32-byte AES-CTR key + 32-byte HMAC key; legacy zero/`...01` nonce (`LEGACY_NONCE`); HMAC compared with `constant_time.bytes_eq`.

### Companion script
`credstash-migrate-autoversion.py` — one-shot migration that rewrites integer `version` values to zero-padded strings (calls `credstash.paddedInt`). Note: it uses a Python-2 `print` statement and is therefore broken under Python 3.

## Architecture

### System-context diagram
```
                              +-----------------------+
                              |  Developer / Script   |
                              |  (CLI or `import`)    |
                              +-----------+-----------+
                                          |
                       AWS profile / IAM role / AssumeRole
                                          |
                                          v
+---------------------------+   boto3   +-----------------------+
|         credstash.py      |---------->|  AWS STS (AssumeRole) |
|  - argparse CLI           |           +-----------------------+
|  - KeyService             |   boto3   +-----------------------+
|  - seal/open AES-CTR+HMAC |---------->|  AWS KMS               |
|  - DynamoDB put/get/scan  |           |  GenerateDataKey/Decrypt|
+-------------+-------------+           +-----------------------+
              |    boto3
              v
        +-----------------------+
        |  AWS DynamoDB         |
        |  table credential-store|
        |  (name HASH, version RANGE)|
        +-----------------------+

  +-----------------------------------+
  |  GitHub Actions (scheduled)       |
  |  secrets-scan.yml -> TruffleHog ->|
  |  Slack #github-token-scan         |
  +-----------------------------------+
```

### Key components
- `KeyService` (lines 68–104) — thin wrapper around `kms.generate_data_key` + `kms.decrypt`, parameterized by `key_id` and an `encryption_context` dict.
- Envelope-encryption layer — `seal_aes_ctr_legacy` / `open_aes_ctr_legacy` wrap the AES-CTR + HMAC dance. AES key and HMAC key are derived by halving a single 64-byte KMS data key. HMAC verification uses `cryptography.hazmat.primitives.constant_time.bytes_eq` (added in commit `f4397e8`, "Use constant-time comparisons for HMAC").
- DynamoDB layer — `listSecrets` scan, `getSecret` consistent `query(Limit=1, ScanIndexForward=False)` for latest version, `putSecret` with `ConditionExpression=Attr('name').not_exists()` to prevent overwriting a `(name,version)` pair.
- Argparse CLI dispatch — `main()` (line 788+) routes `args.action` to `getSecretAction` / `putSecretAction` / `getAllAction` / `list_credentials` / `deleteSecrets` / `createDdbTable`.
- Error hygiene — `@clean_fail` decorator turns boto `ClientError` into a friendly fatal exit when called from the CLI; library callers see raw exceptions.

### Data flow
1. CLI parses args → resolves AWS session via profile / AssumeRole / default chain (`get_session`, cached).
2. `put`: caller passes plaintext → `KeyService.generate_key_data(64)` returns plaintext+ciphertext data key → AES-CTR encrypt + HMAC sign → `dynamodb.put_item` with `ConditionExpression` (so duplicate versions are rejected).
3. `get`: `dynamodb.query` for latest (or `get_item` for explicit version) → `KeyService.decrypt(b64decode(key))` → recompute HMAC and `constant_time.bytes_eq` against stored HMAC → AES-CTR decrypt → UTF-8 decode and print.
4. `getall` reuses one `dynamodb` resource + `kms` client across all `getSecret` calls (perf change from PR #108, commit `288803d`).

### CI/CD tooling
- **Travis CI** (`.travis.yml`) — installs `requirements.txt` and runs `nosetests` across Python 2.6 / 2.7 / 3.3 / 3.4 / pypy-5.4. No deploy stage. Effectively defunct (travis-ci.org is shut down; nose is unmaintained).
- **GitHub Actions** (`.github/workflows/secrets-scan.yml`) — scheduled (`0 14 * * 1-5`) TruffleHog scan with `--regex --entropy=False --max_depth=1`; on failure, posts to Slack channel `#github-token-scan` using `SLACK_WEBHOOK` secret. This workflow does not build or release anything.
- No release/deploy pipeline in-repo; PyPI releases are produced by the upstream `fugue/credstash` project, not this fork.

### Test architecture
Three unit-test modules under `tests/` (intended for `nosetests`):
- `expand_wildcard_tests.py` — wildcard expansion behavior.
- `key_pair_tests.py` — `key_value_pair` parser.
- `pad_left_tests.py` — `paddedInt` left-padding.

No integration tests in this fork (upstream added them in PR #284/#289, which are not on this `master`).

### Data model / database schema
DynamoDB table `credential-store` (configurable). HASH key `name` (S), RANGE key `version` (S, zero-padded `paddedInt` of 19 digits). Item attributes: `key` (base64 KMS-wrapped data key), `contents` (base64 ciphertext), `hmac` (hex digest), `digest` (algorithm name). Provisioned throughput 1 RCU / 1 WCU on creation; KMS encryption context is supplied via CLI `k=v` pairs and forwarded to both `GenerateDataKey` and `Decrypt`.

### Auth & trust boundaries
- **Inbound auth:** none — `credstash.py` is a local CLI / library. There is no service surface, so callers are authenticated only against AWS APIs via the standard boto3 credential chain (env vars, shared credentials file, profile, instance role, or `-n/--arn` AssumeRole).
- **Outbound auth:** AWS SigV4 to KMS, DynamoDB, and STS via `boto3.Session` (`get_session` / `get_assumerole_credentials`). The `-n/--arn` flag explicitly calls `sts:AssumeRole` and sets `RoleSessionName="AssumeRoleCredstashSession1"`.
- **Authorization model:** delegated entirely to AWS IAM and KMS — confidentiality relies on (a) the KMS key policy on the master key (`alias/credstash` by default) and (b) optional KMS `EncryptionContext` pairs supplied per credential.

### Data ownership
| Datastore | Access pattern | Top-level entities | Shared? |
|---|---|---|---|
| DynamoDB `credential-store` | Owner (read/write/migrate) | `credential` items keyed by `(name, version)` | Per-deployment; the table lives in the user's AWS account, not shared with other org repos. This repo defines the canonical schema (`createDdbTable`). |
| AWS KMS key `alias/credstash` | Reader/User of an externally managed CMK | KMS data keys (wrapped per credential) | Externally managed (created out-of-band per README §Setup). |

No org sibling-repo writes are inferable from this code.

### Deployment topology
_Deployment topology not in this repo._ No Dockerfile, Terraform, Helm, or k8s manifests are present; the tool is installed via `pip install credstash` and run as a local CLI or imported as a library.

## Repo Activity
Derived from git history; current HEAD is `d9a4320`.
- **Created**: 2015-04-13 (initial commit `e9347c6`, predates this fork — code originates upstream at LuminalOSS/credstash).
- **Last meaningful change** on this branch: 2017-08-17 (`d7eba30` "bumped version and added changelog" → release tag 1.13.3). Subsequent local commits on `master` (2020-07-07/08, `f2a63fb`/`d9a4320`) only add the TruffleHog secrets-scan GitHub Actions workflow — no library code change. Upstream/other branches in this clone contain commits through 2026-03-23 (`ada4e33` "Add .whitesource configuration file"), but they have not been merged into `master`.
- **Activity level**: 0 commits on `master` in the last 90 days (last `master` commit is 2020-07-08, ~5 years stale).
- **Hot spots** (all-time churn, no commits in the last 6 months on this branch):
  1. `credstash.py` — 139 commits
  2. `README.md` — 54 commits
  3. `setup.py` — 52 commits
- **Recent major changes**: _No major changes in the last 6 months._ The repo is effectively frozen at upstream v1.13.3 plus an org-specific TruffleHog scanning workflow; newer fixes (HMAC constant-time, Python 3 fixes, multi-region KMS, integration tests, autoversion region fix) exist only on non-merged branches in this clone.
