# Installation

## Prerequisites

Keyseal has two different installation profiles. Do not install extra tools on production servers unless that machine actually mutates encrypted files.

Keyseal uses the official SOPS Go decrypt library for read-only decryption in render, exec, and validation paths. The external SOPS binary is still required for commands that create, edit, or rotate encrypted files.

### Developer/admin machine

Required:
- `keyseal`
- external `sops` binary on `PATH` or configured with `sops.binary`
- age key material for files you need to decrypt/edit

Used for:
- `keyseal add`
- `keyseal edit`
- `keyseal updatekeys`
- `keyseal clone`, `set`, `unset`, `generate`, and `import`
- encrypting, editing, or rotating encrypted files

Keyseal's supported SOPS baseline is 3.9 or newer. The CLI checks that `sops --version` runs. It does not reject an older binary that still answers that check. CI tests with SOPS 3.13.3.

The age CLI is useful here for key generation and inspection:

```sh
sops --version
age --version
age-keygen -o ~/.config/sops/age/keys.txt
```

Modern `age-keygen` (age 1.4+) defaults to post-quantum hybrid keys (`age1pq1...` / `AGE-SECRET-KEY-PQ-1...`). Legacy X25519 keys still decrypt and work with Keyseal. See [age and post-quantum cryptography](https://age-encryption.org/pq-warning) for rotation guidance.

### Production/server/CI/deploy machine

Required:
- `keyseal`
- encrypted secrets files/repo
- age private key material, usually via `SOPS_AGE_KEY_FILE` or `sops.age_key_file`

Not required for read-only operations:
- external `sops` binary
- external `age` binary

Used for:
- `keyseal render`
- `keyseal exec`
- `keyseal doctor` decrypt validation
- `keyseal verify`

Servers need the age key, not the age CLI.

**Go 1.27 or later** is required to build from source.

---

## Release binaries

Each tagged GitHub release includes archives, Linux packages, and one checksum file. Archive names keep the `v` from the tag. Package filenames drop that `v` because the packager stores a numeric version.

Archives, for v1.2.0:

```
keyseal_v1.2.0_linux_amd64.tar.gz
keyseal_v1.2.0_linux_arm64.tar.gz
keyseal_v1.2.0_darwin_amd64.tar.gz
keyseal_v1.2.0_darwin_arm64.tar.gz
```

Each archive contains `keyseal`, `README.md`, and `LICENSE` inside a directory of the same name as the archive without `.tar.gz`.

Linux packages, for v1.2.0:

```
keyseal_1.2.0_amd64.deb
keyseal_1.2.0_arm64.deb
keyseal-1.2.0-1.x86_64.rpm
keyseal-1.2.0-1.aarch64.rpm
```

`keyseal_v1.2.0_checksums.txt` covers the archives and the packages.

```sh
# example: linux amd64 archive
curl -LO https://github.com/jrpbuilds/keyseal/releases/download/v1.2.0/keyseal_v1.2.0_linux_amd64.tar.gz
curl -LO https://github.com/jrpbuilds/keyseal/releases/download/v1.2.0/keyseal_v1.2.0_checksums.txt
sha256sum -c keyseal_v1.2.0_checksums.txt --ignore-missing
tar xzf keyseal_v1.2.0_linux_amd64.tar.gz
sudo mv keyseal_v1.2.0_linux_amd64/keyseal /usr/local/bin/
```

```sh
# Debian/Ubuntu amd64
sudo dpkg -i keyseal_1.2.0_amd64.deb

# RHEL/Fedora/SUSE x86_64
sudo rpm -i keyseal-1.2.0-1.x86_64.rpm
```

Arm64 packages are `keyseal_1.2.0_arm64.deb` and `keyseal-1.2.0-1.aarch64.rpm`. Verify those against the same checksum file before installing.

---

## Build from source

```sh
git clone https://github.com/jrpbuilds/keyseal
cd keyseal
make build
```

The binary lands at `./bin/keyseal`. The build embeds version metadata from Git tags and the current HEAD commit. A clean tag produces a version string like `v1.0.0 (abc1234)`; a build with no tags produces `dev (abc1234)`.

To install it system-wide:

```sh
sudo cp ./bin/keyseal /usr/local/bin/
```

---

## Verification

```sh
# check binary is accessible
keyseal --version

# expected output format:
# keyseal v1.0.0 (abc1234)
```

For a more detailed version output:

```sh
keyseal version
# keyseal v1.0.0 (abc1234)
# tag: v1.0.0
# commit: abc1234
# built: 2026-04-19T13:10:00Z
```

---

## SOPS binary path

`sops.binary` is only used for mutating SOPS CLI operations (`add`, `edit`, `updatekeys`, `clone`, `set`, `unset`, `generate`, and `import`). Read-only decrypt, render, exec, inspect, compare, semantic diff, and validation paths do not use this binary.

If SOPS is installed outside `PATH` on a developer/admin machine, override it in `keyseal.yaml`:

```yaml
sops:
  binary: /usr/local/bin/sops
```

See [Configuration Reference](Configuration-Reference) for details.

If the age CLI is installed outside `PATH` on a developer/admin machine, configure it too. This is not required on production servers that only decrypt with existing age key material:

```yaml
sops:
  age_binary: /usr/local/bin/age
```

---

## The age key file

Set `sops.age_key_file` in `keyseal.yaml` to the private key path you want Keyseal to use by default. Keyseal passes that path to the SOPS Go decrypt library for read-only operations and to the SOPS CLI for mutating operations.

If `SOPS_AGE_KEY_FILE` is already set in the shell, the environment variable wins. That makes it easy to keep a stable local default in config while still overriding it for CI or one-off commands.


---

## Production deployment example

A read-only deploy host can intentionally contain only Keyseal, the encrypted repo, and the age private key material:

```text
/usr/local/bin/keyseal
/srv/my-app/secrets/keyseal.yaml
/srv/my-app/secrets/production/platform/app.enc.yaml
/etc/keyseal/age.key
```

Bootstrap the controller or deploy script with a repository-independent version check before loading config:

```sh
keyseal version --check ">=1.1.0"
```

Optional repository gate in `keyseal.yaml`:

```yaml
requirements:
  keyseal: ">=1.1.0"
```

No external `sops` or `age` binaries are required for this server-side render:

```sh
cd /srv/my-app/secrets
SOPS_AGE_KEY_FILE=/etc/keyseal/age.key \
  /usr/local/bin/keyseal render production/platform/app --out /run/secrets/app.env
```

The same host can run `keyseal exec` or `keyseal verify` with the same age key material. If that host ever needs to run `keyseal add`, `keyseal edit`, `keyseal updatekeys`, or the mutation commands (`clone`, `set`, `unset`, `generate`, `import`), install the external SOPS binary first.

### CI and Ansible

```sh
# CI after installing Keyseal, before or after checkout
keyseal version --check ">=1.1.0"
keyseal verify
```

```yaml
# Ansible preflight
- name: Ensure Keyseal meets repo requirement
  ansible.builtin.command: keyseal version --check ">=1.1.0"
  changed_when: false
```

For selected-key renders in Ansible (`--select` / `--require-all` / `--format json` / `--stdout`), see the Ansible recipe under [render in the Command Reference](Command-Reference#render). Mark every task that touches the registered result with `no_log: true`.
