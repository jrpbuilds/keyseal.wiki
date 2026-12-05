# Quick Start

This walks through a developer/admin setup: initializing a repo, adding an encrypted secret, editing it, inspecting the Git-backed changes, and committing the result. Production/deploy machines that only render or exec secrets do not need the external `sops` or `age` binaries.

## Before you start

For this developer/admin walkthrough you need:
- `keyseal` installed and on your `PATH`
- external `sops` installed and on your `PATH`
- age key material; generate a key with `age-keygen` if you do not have one (modern `age-keygen` defaults to post-quantum keys — see below)

---

## 1. Initialize the repository

Run this from the root of the Git repository where you want to store secrets:

```sh
keyseal init
```

This creates:
- `keyseal.yaml` - Keyseal configuration
- `.sops.yaml` - SOPS creation rules (with placeholder recipients)

And scaffolds directories:

```
production/platform/
production/infra/
production/tenants/
staging/platform/
staging/infra/
staging/tenants/
```

The generated `.sops.yaml` contains placeholder age recipients (`age1REPLACE_ME`). **You must replace these with real age public keys before SOPS will encrypt anything.**

```sh
# generate a key if you need one
age-keygen -o ~/.config/sops/age/keys.txt
# the public key is printed to stdout
```

Modern `age-keygen` (age 1.4+) defaults to post-quantum hybrid keys. Public keys look like `age1pq1...` and private keys use the `AGE-SECRET-KEY-PQ-1...` prefix. Legacy X25519 keys (`age1...` / `AGE-SECRET-KEY-1...`) still work for decrypt and Keyseal identity checks. If you still encrypt with legacy keys, plan a re-encrypt/rotation when you are ready; see [age and post-quantum cryptography](https://age-encryption.org/pq-warning).

Edit `.sops.yaml` and replace the placeholder values with your real public keys (`age1pq1...` or legacy `age1...`):

```yaml
creation_rules:
  - path_regex: production/.*\.enc\.yaml$
    age: age1pq1abc123...,age1pq1recovery456...
  - path_regex: staging/.*\.enc\.yaml$
    age: age1pq1abc123...,age1pq1recovery456...
```

If your age private key is not in SOPS's default location, set it in `keyseal.yaml`:

```yaml
sops:
  binary: sops
  age_binary: age
  age_key_file: /home/you/.config/sops/age/keys.txt
```

Keyseal passes this through to the SOPS Go decrypt library for read-only commands and to the SOPS CLI for mutating commands. You do not need to prefix every command with `SOPS_AGE_KEY_FILE=...` unless you want a one-off override.

---

## 2. Add a secret

```sh
keyseal add production/platform/app
```

This creates a starter document, encrypts it via SOPS, and writes only the ciphertext to `production/platform/app.enc.yaml`.

To use a built-in template:

```sh
keyseal add production/platform/app --template laravel
```

Available templates: `laravel`, `stripe`, `mail`, `mysql-app`. See [Templates](Templates).

---

## 3. Edit the secret

```sh
keyseal edit production/platform/app
```

This opens `production/platform/app.enc.yaml` in SOPS's interactive editor (your `$EDITOR` or SOPS default). You edit the decrypted view, save, and SOPS re-encrypts in place.

---

## 4. Inspect what changed

```sh
keyseal status
keyseal status production/platform/app
keyseal diff production/platform/app
keyseal history production/platform/app
keyseal history production/platform/app --oneline
```

`status` stays focused on Keyseal-managed files. `diff` and `history` take logical names, not raw file paths. `diff --semantic`, `inspect`, and `compare` report key state without printing values. See the [Command Reference](Command-Reference).

When you are ready to record the change:

```sh
keyseal commit -m "Add production app secret"
```

Mutating commands also support `--commit` and `-m`. `-m` implies commit. If you want that behavior by default, set `git.auto_commit: true` in `keyseal.yaml`.

---

## 5. Render to a file

```sh
keyseal render production/platform/app --out /run/secrets/app.env
```

This decrypts the file with the official SOPS Go decrypt library, validates its contents, and writes a dotenv-formatted file. The output file is written atomically (temp file + rename) with mode `0600` by default.

To render to stdout instead:

```sh
keyseal render production/platform/app --stdout
```

To render multiple secrets merged together:

```sh
keyseal render production/platform/app production/platform/mail --out /run/secrets/app.env
```

When multiple secrets are merged, later files win on key conflicts.

---

## 6. Run a command with secrets injected

```sh
keyseal exec production/platform/app -- php artisan migrate
```

Secrets are injected as environment variables into the subprocess. They override any matching keys in the current environment. By default the subprocess inherits all other environment variables. For a tighter deploy environment, start clean and keep only what the child needs:

```sh
keyseal exec production/platform/app --clean-env --keep-env PATH,HOME,LANG -- php artisan migrate
```

---

## 7. Run doctor

```sh
keyseal doctor
```

Doctor checks your configuration, mutating-command SOPS CLI setup, age key context, and all discovered `.enc.yaml` files. Common things it catches:

- Placeholder recipients still in `.sops.yaml`
- Empty placeholder `.enc.yaml` files that still need to be populated
- Plaintext files at `.enc.yaml` paths (file was never actually encrypted)
- SOPS binary missing or not executable for mutating commands
- age binary missing or not executable for admin key workflows
- `keyseal.yaml` invalid or missing

Fix whatever it reports before committing secrets. See [Doctor](Doctor) for the full breakdown.

---

## Typical development loop

```sh
# first time in a new repo
keyseal init
# edit .sops.yaml to add real age public keys
keyseal add production/platform/app --template laravel
keyseal edit production/platform/app
keyseal status
keyseal commit -m "Update production app secret"
keyseal doctor

# when .sops.yaml recipients change later, sync encrypted files
keyseal updatekeys --all --yes

# change keys without an editor: clone, set, unset, generate, import
# see the Command Reference for flags and examples

# every time you need to use secrets locally
keyseal exec production/platform/app -- your-command
# or
keyseal render production/platform/app --out /run/secrets/app.env
```


## Deployment-only usage

On a production/deploy machine that only needs read-only secrets, install Keyseal and provide the encrypted repo plus age private key material. Do not install `sops` or `age` just for `render` or `exec`:

```sh
cd /srv/my-app/secrets
SOPS_AGE_KEY_FILE=/etc/keyseal/age.key keyseal render production/platform/app --out /run/secrets/app.env
SOPS_AGE_KEY_FILE=/etc/keyseal/age.key keyseal exec production/platform/app --clean-env --keep-env PATH,HOME,LANG -- ./start.sh
```

`SOPS_AGE_KEY_FILE=... keyseal exec ...` without `--clean-env` remains valid for compatibility, and the child also receives that path unless `--clean-env` is set. The clean-env form above keeps age key material out of the child while still letting Keyseal decrypt.

Servers need the age key, not the age CLI.
