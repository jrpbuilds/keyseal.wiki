<p align="center">
  <img src="keyseal-logo.webp" alt="Keyseal logo" width="320">
</p>

# Keyseal

Keyseal is a CLI tool for managing encrypted secrets in Git repositories. It provides a workflow layer over [SOPS](https://github.com/getsops/sops) and [age](https://github.com/FiloSottile/age), giving you logical names, structured validation, multi-format rendering, and health checks - without replacing the underlying encryption.

If you already use SOPS directly, Keyseal adds:

- A naming convention that maps `production/platform/app` to `production/platform/app.enc.yaml`
- Structured secret documents with validation (`kind: env`, required fields, key format rules)
- Git-aware status, diff, history, commit, and rollback flows for the encrypted files already in the repo
- `updatekeys` - sync SOPS recipients from `.sops.yaml` across one or more encrypted files
- `clone`, `set`, `unset`, `generate`, and `import` - change encrypted documents without an editor
- `render` - decrypt one or more secrets and write a merged dotenv/JSON/YAML file in one step, including selected keys and `render --profile`
- `exec` - inject secrets as environment variables into a subprocess without writing files
- `inspect`, `compare`, and `diff --semantic` - report key state without showing values
- `doctor` - pre-flight checks that catch placeholder recipients, plaintext files at encrypted paths, SOPS misconfiguration, Keyseal binary compatibility, and more
- `verify` and `validate` - strict checks, including declarative secret contracts, that do not print values
- Optional `requirements.keyseal` so repositories fail closed on an older installed binary, plus `keyseal version --check` for bootstrap tooling

## What it is not

Keyseal is not a secret server. It does not manage access, audit logs, dynamic credentials, or secret rotation. It does not implement encryption itself. Keyseal uses the official SOPS Go decrypt library for read-only decryption in render, exec, and validation paths. The external SOPS binary is still required for commands that create, edit, or rotate encrypted files. It is not a replacement for Vault, AWS Secrets Manager, or similar systems.

It is a structured, opinionated workflow for teams that keep encrypted secrets in Git and need something more reliable than raw SOPS invocations.

## How it fits

```
Git repo  →  keyseal.yaml  →  Keyseal workflow  →  SOPS-compatible crypto  →  age keys
                                    ↓
                            .enc.yaml files (ciphertext in repo)
                                    ↓
                            keyseal render / keyseal exec
                                    ↓
                          dotenv / JSON / YAML / subprocess env
```

Your encrypted files live in the repository. Keyseal knows how to find them (by logical name), how to validate their structure (via schema), and how to produce usable output from them. Read-only decrypt uses the SOPS Go library; commands that create, edit, or mutate encrypted files still use the external SOPS CLI.

Git is also the source of truth for change review and rollback. `status`, `diff`, and `history` stay focused on Keyseal-managed files, `commit` stages only those files, and `rollback` restores one encrypted file from a previous Git commit.

## Current status

Keyseal is production-ready. It was built to solve real production issues with Git-backed SOPS secret workflows, and that is the use case it is optimized for. The v1 `keyseal.yaml` configuration and `kind: env` secret document shape are stable. `render --profile` runs declarative render profiles from config. Declarative `contracts` are checked by `doctor` and evaluated by `verify` and `validate`. Only `kind: env` is supported. Flag-level behavior is in the [Command Reference](Command-Reference).

## Navigation

| Where to start | |
|---|---|
| [Installation](Installation) | Prerequisites, build from source, release binaries |
| [Quick Start](Quick-Start) | End-to-end example from init to render |
| [Concepts](Concepts) | Mental model, how the pieces fit |

| Reference | |
|---|---|
| [Configuration Reference](Configuration-Reference) | `keyseal.yaml` field-by-field |
| [Command Reference](Command-Reference) | Every command, every flag |
| [Secret File Format](Secret-File-Format) | Document schema, validation rules |
| [Repository Layout](Repository-Layout) | Expected directory structure |

| Operations | |
|---|---|
| [Doctor](Doctor) | Health checks: what they test and how to fix failures |
| [Templates](Templates) | Built-in starter templates |
| [Troubleshooting](Troubleshooting) | Common problems and fixes |
| [Security Notes](Security-Notes) | What Keyseal protects (and does not protect) |

| Development | |
|---|---|
| [Build and Release](Build-and-Release) | Makefile, cross-platform dist, release workflow |
| [Contributing](Contributing) | Project layout, tests, how to contribute |
| [FAQ](FAQ) | Common questions |
