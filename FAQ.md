# FAQ

## Why does Keyseal shell out to SOPS instead of embedding encryption?

SOPS already handles encryption well, supports multiple key backends, and has its own audit history. Embedding a crypto library would make Keyseal responsible for algorithm choices, key management, SOPS format compatibility, and security patches. Staying at the workflow layer means you can upgrade SOPS independently and Keyseal does not become a crypto maintenance burden.

## Why store secrets in Git at all?

For teams that use GitOps or want secrets to be version-controlled alongside application config, encrypted-in-Git is a practical pattern. Changes are auditable, rollback is possible, and there is no separate secrets server to operate.

The tradeoff is that the ciphertext is accessible to anyone with repository access. That is acceptable if your key management is sound - if your age private keys are protected, the ciphertext in Git has no value to someone without those keys.

This pattern is not appropriate for every organization. If you have specific audit, access control, or rotation requirements, a dedicated secrets platform is the right tool.

## Why doesn't `keyseal add` have a `--plaintext` option?

By design. `add` is the entry point for getting a new secret into the repository, and the only acceptable outcome is an encrypted file. Offering a plaintext scaffolding mode means one wrong flag away from committing unencrypted secrets - a mistake that is easy to make under time pressure and hard to fully undo once pushed. The `add` command intentionally has no escape hatch here.

If you need to inspect the document schema before encrypting, read [Secret File Format](Secret-File-Format) directly. To modify an existing secret's values, use `keyseal edit`, which keeps everything inside SOPS.

## Is Keyseal production-ready?

Yes. It was built to solve real production issues with Git-backed SOPS secret workflows, and the core workflow (init, add, edit, updatekeys, render, exec, doctor, verify) is production-ready. The v1 `keyseal.yaml` configuration and the `kind: env` secret document shape are stable.

`keyseal render --profile` runs the `profiles` section. Those render profiles are separate from `access_profiles`, which only choose which documents `doctor` and `verify` check. Declarative `contracts`, redacted `inspect` / `compare` / `diff --semantic`, and the non-interactive mutation commands are documented in the [Command Reference](Command-Reference) and [Configuration Reference](Configuration-Reference).

## Why not use Vault, AWS Secrets Manager, or similar?

Those systems provide access control, dynamic credentials, audit logs, and rotation - things Keyseal does not provide. They also require infrastructure to operate (a Vault cluster, an AWS account with IAM, etc.).

Keyseal is for teams that want version-controlled, encrypted secrets with no additional infrastructure. If you need the properties that secrets servers provide, use one. Keyseal does not compete with them.

## Does Keyseal support KMS, GCP, Azure, or other SOPS backends?

Not directly. Keyseal's `keyseal.yaml` and the generated `.sops.yaml` assume age-based encryption. Read-only decrypt uses the official SOPS Go library, and mutating commands use the external SOPS CLI. Other SOPS backends may work where the SOPS library and CLI support them, but Keyseal's documented deployment model is age key material for read-only servers and SOPS CLI for developer/admin mutation workflows.

The doctor placeholder check and the generated `.sops.yaml` template are age-specific. Other backends will not produce false positive placeholder warnings.

## Does Keyseal support Kubernetes Secrets or Helm?

No. The outputs are dotenv files, JSON, YAML, or subprocess environments. Keyseal has no concept of Kubernetes resources, Helm values, or cloud-native secret injection. You can render to a file and consume it from a deployment script, but that wiring is outside Keyseal's scope.

## What happens if I use `keyseal exec` and the command fails?

Keyseal exits with the subprocess's exit code and prints nothing. Your process manager or CI system sees the child's exit code directly.

## Can I have multiple `keyseal.yaml` files in one repo?

No. Keyseal looks for `keyseal.yaml` in the current working directory only. There is no support for nested configurations, workspace-style setups, or multiple roots.

## How do I require a minimum Keyseal version?

Set `requirements.keyseal` in `keyseal.yaml`:

```yaml
requirements:
  keyseal: ">=1.1.0"
```

Config-backed commands fail before decrypting if the installed binary is too old. For bootstrap tooling that runs before the repo is available, use:

```sh
keyseal version --check ">=1.1.0"
```

Prefer simple `>=X.Y.Z` constraints. See [Configuration Reference](Configuration-Reference) and [Installation](Installation) for CI, Ansible, and deployment-controller examples.

## Why does `render` require `--out` or `--stdout` explicitly?

To prevent implicit writes to unexpected locations. The `defaults.output_dir` in `keyseal.yaml` exists as a reference value and is checked by doctor, but `render` does not silently write there. Requiring an explicit destination flag means the output location is always visible at the point of invocation. Selected-key output (`--select`) still requires `--stdout` or `--out` for the same reason: printing or writing decrypted values must be intentional.

## Why does `--require-all` exist?

Without it, `--select` soft-omits absent keys and can succeed with an empty object. That is useful when some keys are optional. For credential fetches where every named key must be present, pass `--require-all` so a missing key exits 2 and writes nothing.

## What do `render` exit codes 2, 3, and 4 mean?

- **2**: `--require-all` and at least one selected key was absent
- **3**: decryption failed
- **4**: the file decrypted, but parsing or schema validation failed

Other failures (bad flags, missing files, placeholders, unsafe modes) still exit 1.
