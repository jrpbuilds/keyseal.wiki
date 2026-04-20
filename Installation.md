# Installation

## Prerequisites

**SOPS** must be installed and on your `PATH`. Keyseal delegates all encryption and decryption to the SOPS binary - it does not implement cryptography itself. Install SOPS from the [official releases](https://github.com/getsops/sops/releases) or via your package manager.

```sh
# verify sops is available
sops --version
```

**age** (the key type) is required if you are using age-based encryption, which is what Keyseal's default `.sops.yaml` template assumes. Install age from [github.com/FiloSottile/age](https://github.com/FiloSottile/age) or via your package manager.

```sh
# verify age is available (needed for key generation, not for runtime decrypt if sops handles it)
age --version
```

**Go 1.22 or later** is required to build from source.

---

## Release binaries

Pre-built archives for the four supported platforms are attached to each tagged GitHub release:

```
keyseal_<version>_linux_amd64.tar.gz
keyseal_<version>_linux_arm64.tar.gz
keyseal_<version>_darwin_amd64.tar.gz
keyseal_<version>_darwin_arm64.tar.gz
keyseal_<version>_checksums.txt
```

Each archive contains the `keyseal` binary, `README.md`, and `LICENSE`.

```sh
# example: linux amd64
curl -LO https://github.com/Barkway-app/keyseal/releases/download/v0.1.0/keyseal_v0.1.0_linux_amd64.tar.gz
tar xzf keyseal_v0.1.0_linux_amd64.tar.gz
sudo mv keyseal /usr/local/bin/

# verify checksum before moving the binary
sha256sum -c keyseal_v0.1.0_checksums.txt --ignore-missing
```

---

## Build from source

```sh
git clone https://github.com/Barkway-app/keyseal
cd keyseal
make build
```

The binary lands at `./bin/keyseal`. The build embeds version metadata from Git tags and the current HEAD commit. A clean tag produces a version string like `v0.1.0 (abc1234)`; a build with no tags produces `dev (abc1234)`.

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
# keyseal v0.1.0 (abc1234)
```

For a more detailed version output:

```sh
keyseal version
# keyseal v0.1.0 (abc1234)
# tag: v0.1.0
# commit: abc1234
# built: 2026-04-19T13:10:00Z
```

---

## SOPS binary path

By default Keyseal expects `sops` on your `PATH`. If SOPS is installed elsewhere, you can override the binary path in `keyseal.yaml`:

```yaml
sops:
  binary: /usr/local/bin/sops
```

See [Configuration Reference](Configuration-Reference) for details.

---

## The age key file

The `sops.age_key_file` field in `keyseal.yaml` is informational context - Keyseal does not read it directly. SOPS reads the age private key via the `SOPS_AGE_KEY_FILE` environment variable at runtime. The default path in `keyseal.yaml` (`~/.config/sops/age/keys.txt`) matches the SOPS default, so setting them consistently avoids confusion in `doctor` output.
