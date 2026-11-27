# Command Reference

Most commands read `keyseal.yaml` from the current working directory. Exceptions: `init` (creates it), `help`, `keyseal --version`, and `keyseal version` / `version --check` (build metadata and bootstrap checks only). Cobra's `SilenceUsage` and `SilenceErrors` are set - usage is not printed on errors, and errors are handled by `main()` directly.

---

## keyseal --version

Prints a single line with the version and short commit hash, then exits.

```sh
keyseal --version
# keyseal v1.0.0 (abc1234)
```

This is a root-level flag, not a subcommand. For more detail, use `keyseal version`.

---

## init

```
keyseal init [flags]
```

Initializes a Keyseal repository in the current directory.

Creates `keyseal.yaml` and `.sops.yaml`, then creates the default directory scaffold:

```
production/platform/
production/infra/
production/tenants/
staging/platform/
staging/infra/
staging/tenants/
```

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--profile string` | `default` | Profile name written into the generated `keyseal.yaml` |
| `--force` | false | Overwrite existing files; continue even if directories already exist |
| `--dry-run` | false | Print planned actions without writing anything |

### Behavior

Without `--force`, `init` fails if `keyseal.yaml` or `.sops.yaml` already exists, or if any of the six directories already exist. Use `--force` to re-initialize or update the scaffold.

`--dry-run` prints the profile name and a list of directories and files that would be created, then returns without writing.

### After init

The generated `.sops.yaml` contains placeholder age recipients (`age1REPLACE_ME`, `age1RECOVERY_REPLACE_ME`). These must be replaced with real age public keys before any encryption will work. Doctor will flag the placeholders until they are replaced.

### Example

```sh
keyseal init
keyseal init --profile production
keyseal init --force
keyseal init --dry-run
```

---

## add

```
keyseal add <logical-name> [flags]
```

Creates a new encrypted secret file for the given logical name.

The starter document is written to a secure temporary file (mode `0600`) and passed to `sops encrypt --filename-override <target>`. Only the ciphertext is written to the final path. The temp file is removed on exit.

If `sops.age_key_file` is configured in `keyseal.yaml`, Keyseal passes that path through automatically unless `SOPS_AGE_KEY_FILE` is already set in the shell.

### Arguments

| Argument | Description |
|----------|-------------|
| `logical-name` | The logical name of the secret (e.g. `production/platform/app`) |

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--kind string` | `env` | Document kind. Only `env` is supported; any other value returns an error |
| `--template string` | (empty) | Built-in template to use for the starter values |
| `--force` | false | Overwrite an existing file |
| `--commit` | false | Stage the new secret file and create a Git commit |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |
| `--no-commit` | false | Suppress commit even when `git.auto_commit` is enabled |

### Templates

If `--template` is not set, the starter document contains a single `EXAMPLE_KEY: REPLACE_ME` entry.

Available templates: `laravel`, `stripe`, `mail`, `mysql-app`. See [Templates](Templates) for the keys each template scaffolds.

### Behavior

1. Validates the logical name format
2. Loads `keyseal.yaml` and resolves the target file path
3. Builds the starter document from the template (or default single-key starter)
4. Validates the document against the config's validation rules
5. Calls `sops encrypt` via the configured binary
6. Writes the ciphertext atomically to the target path
7. Optionally stages only the new secret file and commits it

If a SOPS creation rule does not match the target path, SOPS will error out and no file is written.

### Common mistakes

- Passing a logical name that ends in `.yaml` or includes `.enc.` - Keyseal rejects this
- Running `add` before replacing placeholder recipients in `.sops.yaml` - SOPS will error
- Using a `--template` name that doesn't exist - returns `unknown template "<name>"`

### Example

```sh
keyseal add production/platform/app
keyseal add production/platform/mail --template mail
keyseal add production/platform/app -m "Add production app secret"
keyseal add staging/platform/app --template laravel --force
```

---

## edit

```
keyseal edit <logical-name> [flags]
```

Opens the encrypted file in SOPS's interactive editor. SOPS decrypts the file to a temp buffer, opens it in your `$EDITOR` (or its own default editor), and re-encrypts on save.

### Arguments

| Argument | Description |
|----------|-------------|
| `logical-name` | The logical name of the secret to edit |

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--commit` | false | Stage the edited secret file and create a Git commit if the file changed |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |
| `--no-commit` | false | Suppress commit even when `git.auto_commit` is enabled |

### Behavior

The command resolves the logical name to a file path, then runs `sops <path>`. Your terminal is attached to the sops process directly - Keyseal does not intercept or buffer the interaction.

If the target file already exists but is empty or whitespace-only, Keyseal first bootstraps it with the standard encrypted starter document so SOPS has valid content to edit.

If `sops.age_key_file` is configured in `keyseal.yaml`, Keyseal passes that path through automatically unless `SOPS_AGE_KEY_FILE` is already set in the shell.

If commit behavior is enabled, Keyseal compares the encrypted file before and after SOPS exits. It only stages and commits the file if the contents actually changed.

If SOPS exits with a non-zero code, `edit` returns that error wrapped with context.

### Example

```sh
keyseal edit production/platform/app
keyseal edit production/platform/app --commit
keyseal edit production/platform/app -m "Update app secret"
```

---

## clone

```
keyseal clone <source> <destination> [flags]
```

Copies an encrypted document to a new logical name. Keyseal decrypts the source in memory, sets the document name to the destination, and re-encrypts it with the `.sops.yaml` creation rule for the destination path. Plaintext is not written to disk. The ciphertext is verified before it replaces anything: it must contain SOPS metadata, decrypt back to the intended document, and not leave values unencrypted. An existing destination is left alone unless `--force` is set. On failure the destination is not written.

`clone`, `set`, `unset`, `generate`, and `import` all need the external SOPS CLI. They print key names and actions (`added`, `updated`, `unchanged`, `removed`), never values. `--commit` commits only the file that command changed. `-m` implies `--commit`. `--no-commit` wins over `git.auto_commit`. `--commit` and `--no-commit` cannot be used together.

### Arguments

| Argument | Description |
|----------|-------------|
| `source` | Logical name of the document to copy |
| `destination` | Logical name to create |

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--force` | false | Replace an existing destination document |
| `--commit` | false | Stage the new document and create a Git commit |
| `--no-commit` | false | Do not commit, even when `git.auto_commit` is true |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |

### Example

```sh
keyseal clone production/platform/app production/platform/app-next
keyseal clone production/platform/app production/platform/app-next -m "Prepare app release candidate"
```

---

## set

```
keyseal set <logical-name> <KEY> (--stdin | --fd N) [flags]
```

Sets or replaces one key without opening an editor. The value is read from stdin or from an inherited file descriptor. It is never accepted as an argument. One trailing newline is removed. When stdin is a terminal, Keyseal prompts without echoing the value. Exactly one of `--stdin` or `--fd` is required. `--fd` must be 3 or higher.

The key must match `validation.key_pattern`. The document is re-encrypted and verified before it replaces the original. If verification fails, the original file is left unchanged.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--stdin` | false | Read the value from standard input |
| `--fd N` | unset | Read the value from this inherited file descriptor (3 or higher) |
| `--commit` | false | Stage this document and create a Git commit |
| `--no-commit` | false | Do not commit, even when `git.auto_commit` is true |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |

### Example

```sh
printf '%s' "$STRIPE_SECRET_KEY" | keyseal set production/platform/app-next STRIPE_SECRET_KEY --stdin
keyseal set production/platform/app-next STRIPE_SECRET_KEY --stdin
keyseal set production/platform/app-next STRIPE_SECRET_KEY --fd 3 3< ./stripe-key.txt
```

---

## unset

```
keyseal unset <logical-name> <KEY>... [flags]
```

Removes one or more keys in a single transaction. If any requested key is absent, the command fails and the file is not changed. Key names must match `validation.key_pattern` and must not be repeated.

Uses the same verify-before-replace rules as `set`.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--commit` | false | Stage this document and create a Git commit |
| `--no-commit` | false | Do not commit, even when `git.auto_commit` is true |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |

### Example

```sh
keyseal unset production/platform/app-next TWILIO_TOKEN
keyseal unset production/platform/app-next TWILIO_SID TWILIO_TOKEN -m "Remove Twilio credentials"
```

---

## generate

```
keyseal generate <logical-name> <KEY>... [flags]
```

Sets one or more keys to independent random values from the operating system's secure random source. Existing keys are replaced. Generated values are never printed.

Each value is `--bytes` random bytes, encoded as `base64url` (URL-safe, unpadded; the default), `base64` (standard, padded), or `hex` (lowercase). `--bytes` must be from 16 through 1024. The default is 32.

Uses the same verify-before-replace and commit flags as `set`.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--bytes N` | 32 | Random bytes per value (16-1024) |
| `--encoding string` | `base64url` | `base64url`, `base64`, or `hex` |
| `--commit` | false | Stage this document and create a Git commit |
| `--no-commit` | false | Do not commit, even when `git.auto_commit` is true |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |

### Example

```sh
keyseal generate production/platform/app-next APP_SIGNING_KEY --bytes 32
keyseal generate production/platform/app-next DB_PASSWORD REDIS_PASSWORD --encoding hex
```

---

## import

```
keyseal import <logical-name> --from-env-file <path> --keys KEY[,KEY...] [flags]
```

Copies the listed keys from a dotenv file into an encrypted document as one transaction. Only keys named in `--keys` are read. If any listed key is missing or empty in the file, nothing is changed. Keyseal does not modify or delete the source file.

Supported lines are `KEY=value`, `KEY="escaped"`, `KEY='literal'`, an optional `export` prefix, and `#` comments.

Uses the same verify-before-replace and commit flags as `set`.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--from-env-file string` | (required) | Dotenv file to read |
| `--keys KEY[,KEY...]` | (required) | Keys to import |
| `--commit` | false | Stage this document and create a Git commit |
| `--no-commit` | false | Do not commit, even when `git.auto_commit` is true |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |

### Example

```sh
keyseal import production/platform/app-next --from-env-file ./intake.env --keys STRIPE_SECRET_KEY,STRIPE_PUBLIC_KEY
keyseal import production/platform/app-next --from-env-file ./intake.env --keys STRIPE_SECRET_KEY -m "Prepare app candidate"
```

---

## updatekeys

```
keyseal updatekeys [logical-name...] [flags]
```

Runs `sops updatekeys` for Keyseal-managed encrypted files so their recipients match the current `.sops.yaml` creation rules.

This command syncs recipients only. It does not rotate secret values and does not rotate the SOPS data encryption key.

### Arguments

| Argument | Description |
|----------|-------------|
| `logical-name...` | One or more secrets to update. Omit only when using `--all` |

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--all` | false | Discover every encrypted file under `repository.root` |
| `--yes` | false | Pass `-y` to `sops updatekeys` for non-interactive confirmation |
| `--commit` | false | Stage changed encrypted files and create a Git commit if the full batch succeeds |
| `-m, --message string` | (empty) | Git commit message. Implies `--commit` |

### Behavior

Before changing files, Keyseal validates `keyseal.yaml`, `repository.root`, `.sops.yaml`, SOPS recipient readiness, placeholder recipients, and the configured SOPS binary. This command requires the external SOPS CLI.

For each target file:

- empty or whitespace-only placeholder files are skipped
- missing files fail
- non-empty plaintext files at encrypted paths fail
- encrypted files run through `sops updatekeys`

The command continues after per-file failures, prints a final summary, and exits non-zero if any file failed. If commit behavior is enabled, Keyseal commits only when the whole batch succeeded and at least one file changed.

Unlike `add`, `edit`, and `rollback`, `updatekeys` does not honor `git.auto_commit`; commits are explicit only.

### Example

```sh
keyseal updatekeys production/platform/app
keyseal updatekeys production/platform/app staging/platform/app --yes
keyseal updatekeys --all --yes
keyseal updatekeys --all --yes -m "Sync SOPS recipients"
```

---

## status

```
keyseal status [logical-name]
```

Shows Git status for Keyseal-managed files only.

That includes:

- encrypted secret files that match the configured encrypted extension
- `keyseal.yaml`
- `.sops.yaml`

The output uses Git's short two-column status format (`XY path`) so staged vs unstaged changes remain visible without showing unrelated repo noise.

If you pass a logical name, the output is narrowed to that single encrypted secret file.

### Example

```sh
keyseal status
keyseal status production/platform/app
keyseal status --json
```

---

## diff

```
keyseal diff <logical-name> [flags]
```

Resolves the logical name to an encrypted file path, then runs `git diff -- <file>`. This is read-only and works in a dirty repository. The default diff is ciphertext. It does not decrypt and does not show values as plaintext beyond whatever Git prints from the encrypted file.

`--semantic` decrypts the working tree and a Git revision in memory and reports each key as `equal`, `different`, `added`, or `removed` without showing values. The revision is the baseline (left) and the working tree is the candidate (right). The default revision is `HEAD`. Staged and unstaged edits both appear. Semantic diff needs your age key. A file that exists on only one side is treated as a document with no keys, so an added or deleted file can still be compared. If both sides are absent, the command fails.

`--to`, `--json`, `--key`, `--show-length`, `--show-type`, `--fingerprint`, `--assert-equal`, and `--assert-unequal` require `--semantic`.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--semantic` | false | Compare decrypted key states instead of printing `git diff` |
| `--to <revision>` | `HEAD` with `--semantic` | Git revision to compare against |
| `--json` | false | Emit structured JSON. Requires `--semantic` |
| `--key <name>` | unset | Limit the report to this key. Repeat for several keys. Requires `--semantic` |
| `--show-length` | false | Also report each value's length in characters. Requires `--semantic` |
| `--show-type` | false | Also report each value's YAML type. Requires `--semantic` |
| `--fingerprint` | false | Also report a keyed fingerprint of each value. Requires `--semantic` and `KEYSEAL_FINGERPRINT_KEY_FILE` |
| `--assert-equal` | false | Exit 1 unless every compared key is equal. Requires `--semantic` |
| `--assert-unequal` | false | Exit 1 unless at least one compared key differs. Requires `--semantic` |

`--assert-equal` and `--assert-unequal` cannot be used together. A failed assertion or a read problem exits 1 after the report is printed. Values are never included.

See [inspect](#inspect) for fingerprint key file rules and report states.

### Example

```sh
keyseal diff production/platform/app
keyseal diff production/platform/app --semantic
keyseal diff production/platform/app --semantic --to abc1234 --json --assert-equal
```

---

## inspect

```
keyseal inspect <logical-name> [flags]
```

Decrypts one secret document in memory and reports each key without its value. A key is `present` (non-empty text, including whitespace), `empty` (exactly `""`), `missing`, or `non_scalar` (a mapping, sequence, or alias).

`--redacted` defaults to true and cannot be turned off. `--redacted=false` is rejected.

A missing file, an empty placeholder, plaintext at an encrypted path, or a decrypt failure exits 1. `--to` reads the document as it was at a Git revision instead of the working tree, and therefore needs a Git repository.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--redacted` | true | Report states only. Accepted for clarity; redaction cannot be turned off |
| `--to <revision>` | (working tree) | Git revision to read |
| `--json` | false | Emit structured JSON |
| `--key <name>` | unset | Limit the report to this key. Repeat for several keys |
| `--show-length` | false | Also report each value's length in characters |
| `--show-type` | false | Also report each value's YAML type (`str`, `int`, `bool`, `float`, `null`, `binary`, `timestamp`, `non_scalar`, or `unknown`) |
| `--fingerprint` | false | Also report a keyed fingerprint of each value |

`--fingerprint` reads the key from `KEYSEAL_FINGERPRINT_KEY_FILE`. That file must exist and contain at least 32 bytes and at most 64 KiB. The fingerprint is metadata about the value. It is not the value.

`compare` and `diff --semantic` use the same `--json`, `--key`, `--show-length`, `--show-type`, and `--fingerprint` flags.

Text output is one header line (`name=`, `source=worktree` or `source=revision`) and one line per key, for example `APP_KEY state=present`. JSON reports `keys` as an array after a successful read and `null` when the document was not read. `passed` is false when the command will exit 1.

### Example

```sh
keyseal inspect production/platform/app
keyseal inspect production/platform/app --json --key DATABASE_URL --show-length --show-type
keyseal inspect production/platform/app --to abc1234
```

---

## compare

```
keyseal compare <left-logical-name> <right-logical-name> [flags]
```

Decrypts two secret documents in memory and reports each key as `equal`, `different`, `added`, or `removed`. The left document is the baseline and the right document is the candidate. Values are never printed.

Comparing two working-tree documents does not need a Git repository. A missing file, an empty placeholder, plaintext at an encrypted path, or a decrypt failure exits 1.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--json` | false | Emit structured JSON |
| `--key <name>` | unset | Limit the report to this key. Repeat for several keys |
| `--show-length` | false | Also report each value's length in characters |
| `--show-type` | false | Also report each value's YAML type |
| `--fingerprint` | false | Also report a keyed fingerprint. Needs `KEYSEAL_FINGERPRINT_KEY_FILE`; see [inspect](#inspect) |
| `--assert-equal` | false | Exit 1 unless every compared key is equal |
| `--assert-unequal` | false | Exit 1 unless at least one compared key differs |

`--assert-equal` and `--assert-unequal` cannot be used together. An assertion needs two encrypted documents that were read successfully. A missing side cannot satisfy it. The report is printed before the exit code is set.

### Example

```sh
keyseal compare production/platform/app production/platform/app-next
keyseal compare production/platform/app production/platform/app-next --key CENTRAL_API_SECRET --assert-equal
keyseal compare production/platform/app production/platform/app-next --assert-unequal --json
```

---

## history

```
keyseal history <logical-name>
```

Resolves the logical name to an encrypted file path, then runs file-scoped Git history for that file.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--oneline` | false | Show compact one-line Git history |

### Example

```sh
keyseal history production/platform/app
keyseal history production/platform/app --oneline
```

---

## commit

```
keyseal commit [logical-name...] [flags]
```

Stages current Keyseal-managed changes and creates a Git commit.

With no logical names, it stages only:

- encrypted secret files
- `keyseal.yaml`
- `.sops.yaml`

With one or more logical names, it stages only those documents. Config files are not included unless they are selected through the no-argument path.

It does not run `git add .`. Unrelated staged and unstaged files stay untouched.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-m, --message string` | generated | Commit message. If omitted, Keyseal uses a blunt count-based default |
| `--dry-run` | false | List the exact repo-relative paths that would be staged, then exit without changing Git |

### Behavior

If no Keyseal-managed files are changed, the command fails with `nothing to commit`.

Named commits refuse the whole operation before touching Git when any name is missing, unchanged, ambiguous, or invalid. On success they print the commit message, then the committed logical names. They never print decrypted content.

`--dry-run` works with or without logical names and does not create a commit.

### Example

```sh
keyseal commit
keyseal commit -m "Rotate Stripe webhook secret"
keyseal commit production/app-next.env production/provisioner-next.env \
  -m "chore(secrets): prepare production release"
keyseal commit production/app-next.env --dry-run
```

---

## rollback

```
keyseal rollback <logical-name> --to <commit> [flags]
```

Restores the encrypted file for the logical name from the specified Git commit.

Rollback is Git-based file restore. Keyseal does not reconstruct decrypted state manually.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--to string` | (required) | Git commit to restore from |
| `--dry-run` | false | Show the target rollback without changing the working tree |
| `--commit` | false | Stage the restored file and create a Git commit |
| `-m, --message string` | generated | Git commit message. Implies `--commit` |
| `--no-commit` | false | Suppress commit even when `git.auto_commit` is enabled |

### Safety

- If the target file has local changes, rollback fails
- If the specified commit does not contain the file, rollback fails
- `--dry-run` prints the intended action without modifying the working tree, even if the target file currently has local changes

### Example

```sh
keyseal rollback production/platform/app --to abc1234
keyseal rollback production/platform/app --to abc1234 --dry-run
keyseal rollback production/platform/app --to abc1234 -m "Rollback app secret"
```

---

## render

```
keyseal render <logical-name...> [flags]
```

Decrypts one or more secrets with the official SOPS Go decrypt library, merges their `values` maps, and writes the result to a file or stdout. This command does not require external `sops` or `age` binaries; it requires age private key material.

If `sops.age_key_file` is configured in `keyseal.yaml`, Keyseal passes that path to the decrypt library unless `SOPS_AGE_KEY_FILE` is already set in the shell.

At least one logical name is required unless `--profile` is set. Multiple names are allowed - later names win on key conflicts.
Empty or whitespace-only `.enc.yaml` files are treated as uninitialized placeholders and skipped. If every requested file is an empty placeholder, `render` fails with a clear error instead of producing empty output.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--format string` | `defaults.output_format` | Output format: `dotenv`, `json`, or `yaml`. Prefer `json` for automation |
| `--out string` | (none) | Write output to this file path |
| `--stdout` | false | Write decrypted secret data to stdout (explicit acknowledgement) |
| `--mode string` | `defaults.file_mode` | File mode for `--out` (4-digit octal, e.g. `0600`) |
| `--force` | false | Allow unsafe file modes; overwrite existing output file |
| `--select KEY[,KEY...]` | unset | After merge, emit only these keys (comma-separated or repeatable). Filters output only; documents are still decrypted in full |
| `--require-all` | false | With `--select`, fail if any selected key is absent. Writes nothing |
| `--profile string` | unset | Execute every render defined by this profile in `keyseal.yaml`. Cannot combine with positional names, `--format`, `--out`, `--stdout`, `--mode`, `--select`, or `--require-all` |
| `--dry-run` | false | With `--profile` only: resolve and validate all inputs, print the plan, write nothing |

`--out` and `--stdout` are mutually exclusive. One is required for explicit renders (not `--profile`).

### Selected keys

Without `--select`, the full merged map is rendered.

With `--select`:

- Only named keys that are present after the merge are emitted
- Empty-string values are present and are rendered
- Absent keys are omitted unless `--require-all` is set
- Without `--require-all`, selecting only missing keys succeeds with an empty object (`{}` / empty dotenv / empty YAML mapping)
- With `--require-all`, any absent selected key exits 2, prints key names only (never values), and writes no body and no `--out` file
- An empty `--select` list (for example `--select ,,,`) fails before decrypt
- `--select` does not shrink the decrypt surface: each requested document is still decrypted in full into memory, then filtered before emit

Diagnostics such as skipped-placeholder notices go to stderr so stdout stays parseable.

### Formats

**dotenv**: `KEY="VALUE"\n` per entry, sorted alphabetically. Escape sequences applied: `\` → `\\`, newline → `\n`, `"` → `\"`.

**json**: JSON object with string keys and values, indented with 2 spaces. Keys are sorted alphabetically by Go's `json.MarshalIndent`. This is the recommended format for automation because names are preserved.

**yaml**: YAML mapping with all values tagged `!!str` (explicit string type). Keys are sorted alphabetically.

### Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success, including soft omit of missing selected keys when `--require-all` is absent |
| 1 | Usage or operational failure (bad flags, missing file, plaintext at encrypted path, all placeholders, unsafe mode, unknown profile) |
| 2 | `--require-all` and at least one selected key is absent |
| 3 | Decryption failed |
| 4 | File decrypted, but parsing or schema validation failed |

Error text may include logical names, key names, and paths. It never includes decrypted values.

### Safety check

When writing to a file, the mode is checked for group or world bits. If the mode is not owner-only (e.g. `0644`) and `--force` is not set, `render` refuses with:

```
mode 0644 is not owner-only; use --force to override
```

### Merge behavior

When multiple logical names are provided, their `values` maps are merged in order. If `staging/platform/app` has `APP_ENV: staging` and `production/platform/app` has `APP_ENV: production`, then:

```sh
keyseal render staging/platform/app production/platform/app --stdout
# APP_ENV will be "production" (last wins)
```

### Example

```sh
# dotenv to file
keyseal render production/platform/app --out /run/secrets/app.env

# json to stdout
keyseal render production/platform/app --stdout --format json

# selected keys for automation (prefer --require-all when credentials are mandatory)
keyseal render production/platform/app \
  --select TENANT_DB_USERNAME,TENANT_DB_PASSWORD \
  --format json \
  --require-all \
  --stdout

# merge two secrets, yaml output
keyseal render production/platform/app production/platform/mail \
  --out /run/secrets/combined.yaml --format yaml

# allow unsafe mode
keyseal render production/platform/app --out ./app.env --mode 0644 --force

# profile renders from keyseal.yaml
keyseal render --profile production
keyseal render --profile production --dry-run
```

### Ansible

Prefer `--format json --select ... --require-all --stdout` and mark every task that touches the result with `no_log: true`. Do not `debug` the registered variable.

```yaml
- name: Render selected database credentials
  ansible.builtin.command: >-
    keyseal render production/platform/app
    --select TENANT_DB_USERNAME,TENANT_DB_PASSWORD
    --format json
    --require-all
    --stdout
  args:
    chdir: /srv/my-app/secrets
  register: keyseal_db
  changed_when: false
  no_log: true

- name: Use selected credentials
  ansible.builtin.set_fact:
    tenant_db_username: "{{ (keyseal_db.stdout | from_json).TENANT_DB_USERNAME }}"
    tenant_db_password: "{{ (keyseal_db.stdout | from_json).TENANT_DB_PASSWORD }}"
  no_log: true
```

---

## exec

```
keyseal exec <logical-name...> [flags] -- <command...>
```

Decrypts one or more secrets with the official SOPS Go decrypt library, merges their values, and injects them as environment variables into a subprocess. The `--` separator is required. Flags belong before `--`. This command does not require external `sops` or `age` binaries; it requires age private key material.

If `sops.age_key_file` is configured in `keyseal.yaml`, Keyseal passes that path to the decrypt library unless `SOPS_AGE_KEY_FILE` is already set in the shell.

### Arguments

At least one logical name before `--` and at least one command token after `--`.

### Flags

| Flag | Description |
|------|-------------|
| `--clean-env` | Start the child from an empty environment instead of inheriting the full parent environment |
| `--keep-env <names>` | With `--clean-env`, copy only these parent variables into the child. Accepts a comma-separated list or repeated flags. Requires `--clean-env`. Names match the parent environment exactly, including case. |

### Behavior

1. Validates inheritance flags against the current parent environment before decrypting. `--keep-env` without `--clean-env`, invalid variable names, and missing keep names all fail with a clear error and never launch the child
2. Classifies the named files: empty or whitespace-only placeholders are skipped, non-empty files without SOPS metadata fail immediately as plaintext-at-encrypted-path errors
3. Decrypts and merges the remaining usable secrets
4. Builds the child environment:
   - Default: inherit the full parent environment, then overlay secret values (secrets win on matching keys)
   - `--clean-env`: start from an empty environment, copy any `--keep-env` parent variables, then overlay secret values (secrets still win)
5. Runs the command with that environment, with stdin/stdout/stderr attached to the current terminal
6. If the subprocess exits non-zero, `exec` exits with the same code (no error message is printed)

If every requested file is an empty placeholder, `exec` fails with a clear error instead of launching the child process with no secret values.

A missing name in `--keep-env` fails closed. A parent variable that is set but empty (`HOME=`) is kept. Keyseal does not silently inject platform variables.

### Essential platform variables

`--clean-env` does not add `PATH`, `HOME`, or locale settings for you. Commands that look up other programs from the child environment usually need an explicit keep list. Operators commonly keep:

- `PATH` - find binaries launched by the child process
- `HOME` - user profile and tool config paths
- `USER` / `LOGNAME` - identity-aware tools
- `LANG` / `LC_ALL` - locale and encoding
- `TERM` - interactive terminal behavior
- `TMPDIR` - temporary files
- `TZ` - timezone

Keyseal resolves a slash-free command name (for example `php`) using Keyseal's own `PATH` before starting the child. The child process still has no `PATH` unless you keep it, so programs that the child itself launches may fail until `PATH` is listed in `--keep-env`.

Leave these out of `--keep-env` unless the child truly needs them:

- `SOPS_AGE_KEY` - inline age private key material; keeping it copies the private key into the child
- `SOPS_AGE_KEY_FILE` - path to age private key material
- `SSH_AUTH_SOCK` - SSH agent access
- Cloud and GitHub tokens (`AWS_*`, `GITHUB_TOKEN`, and similar)
- `http_proxy` / `https_proxy` when they embed credentials
- `LD_PRELOAD` / `LD_LIBRARY_PATH` - library injection paths

### Example

```sh
keyseal exec production/platform/app -- php artisan migrate
keyseal exec production/platform/app --clean-env -- /usr/bin/env
keyseal exec production/platform/app --clean-env --keep-env PATH,HOME,LANG -- php artisan migrate
keyseal exec production/platform/app production/platform/mail -- ./start.sh
keyseal exec staging/platform/app -- env | grep APP_
```

### Common mistakes

- Forgetting the `--` separator: Keyseal cannot distinguish between logical names and command arguments without it
- Putting flags after `--`: they are passed to the child command instead of Keyseal
- Expecting `exec` to write a file: it does not; secrets exist only in the subprocess's environment
- Using bare `--clean-env` and expecting the child to find helper binaries: keep `PATH` explicitly when needed
- Using `--keep-env` without `--clean-env`: the allowlist only applies to a cleaned environment

---

## doctor

```
keyseal doctor [flags]
```

Runs health checks against the repository and reports findings. See [Doctor](Doctor) for detailed coverage of each check.

Doctor validates config, SOPS availability, age availability warnings, `.sops.yaml` readiness, repository layout, plaintext mistakes, placeholder files, and decrypted document shape. By default it checks the full repository. Use a document selector to validate only the documents a role is meant to decrypt.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--json` | false | Emit structured JSON instead of human-readable text |
| `--scope <glob>` | unset | Limit document checks to logical-name globs (repeatable; OR-ed). Exclusive with `--profile` and `--identity-profile` |
| `--profile <name>` | unset | Limit document checks to an `access_profiles` entry. Exclusive with `--scope` and `--identity-profile`. This is not a render `profiles` name |
| `--identity-profile <name>` | unset | Same path filter as `--profile`, plus a local age identity availability check. Exclusive with `--scope` and `--profile` |

### Exit codes

- `0`: all checks passed or produced only warnings or exclusions
- `1`: one or more checks failed, or an `--identity-profile` identity was unavailable

### Example

```sh
keyseal doctor
keyseal doctor --json
keyseal doctor --scope production/**
keyseal doctor --profile app-server
keyseal doctor --identity-profile controller
keyseal doctor --json | jq '.checks[] | select(.status == "fail")'
```

---

## verify

```
keyseal verify [flags]
```

Runs the same non-mutating repository checks as `doctor`, but treats every warning as a failure. It also evaluates every declarative secret contract against decrypted values and does not print those values. For a contract that decoded successfully, verify replaces doctor's definition check with that evaluation. A contract whose definition failed to load keeps the definition failure. Decrypt validation uses the official SOPS Go decrypt library, so read-only CI/deploy runners need age key material but not external `sops` or `age` binaries. The same `--scope`, `--profile`, and `--identity-profile` selectors are supported, and only one of those families may be set.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--json` | false | Emit structured JSON instead of concise text |
| `--scope <glob>` | unset | Limit document checks to logical-name globs (repeatable; OR-ed). Exclusive with `--profile` and `--identity-profile` |
| `--profile <name>` | unset | Limit document checks to an `access_profiles` entry. Exclusive with `--scope` and `--identity-profile` |
| `--identity-profile <name>` | unset | Same path filter as `--profile`, plus a local age identity availability check. Exclusive with `--scope` and `--profile` |

### Exit codes

- `0`: all checks passed with no warnings, failures, or unavailable identities (exclusions are allowed)
- `1`: one or more checks warned, failed, or reported an unavailable identity

### Example

```sh
keyseal verify
keyseal verify --json
keyseal verify --profile app-server
keyseal verify --identity-profile controller --json
```

---

## validate

```
keyseal validate <contract> [flags]
```

Evaluates one named contract from `keyseal.yaml` against decrypted values. Output names keys and failed rules. It does not display secret values.

`doctor` checks that contract definitions and listed documents exist. `validate` and `verify` evaluate the rules. A missing contract, a definition problem, a document that cannot be loaded, or any rule violation exits 1. The report is still printed.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--json` | false | Emit structured JSON with `contract`, `passed`, `violations`, and `error` |

### Example

```sh
keyseal validate production-app
keyseal validate production-app --json
```

See [Configuration Reference](Configuration-Reference) for the `contracts` schema.

---

## version

```
keyseal version [flags]
```

Prints build metadata, or checks a version constraint without loading `keyseal.yaml`. Safe to call from CI, Ansible, and deployment controllers before repository config is available.

### Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--short` | false | Print only the version string |
| `--check <constraint>` | unset | Check that the running binary satisfies a Masterminds-style constraint (for example `>=1.1.0`) |

`--check` and `--short` cannot be used together.

### Output

Without flags:

```
keyseal v1.0.0 (abc1234)
tag: v1.0.0
commit: abc1234
built: 2026-04-19T13:10:00Z
```

With `--short`:

```
v1.0.0
```

With `--check` on success:

```
ok: v1.2.0 satisfies >=1.1.0
```

On failure, the error names both the running Keyseal binary version and the required constraint, and the command exits non-zero. Unstamped values such as `dev` fail closed when a constraint is given.

For builds without a Git tag, `Version` is `"dev"`. For builds without a known commit, the commit is `"unknown"` and is omitted from the one-line format.

Repositories can also declare the same constraint in `keyseal.yaml` as `requirements.keyseal`. See [Configuration Reference](Configuration-Reference). Doctor and verify report a dedicated `keyseal version` check when that field is set.

### Example

```sh
keyseal version
keyseal version --short
keyseal version --check ">=1.1.0"
```
