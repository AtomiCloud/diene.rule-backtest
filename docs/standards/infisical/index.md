# Infisical

Secret management with [Infisical](https://secrets.atomi.cloud).

## Usage

Always use the subprocess form with a trailing `-- ` to propagate secrets to the
command:

```bash
infisical run --env=dev -- env | grep MY_SECRET
infisical run --env=dev -- pls lint
```

The bare form `infisical run --env=dev` (without `-- <command>`) does **not** propagate
secrets to the parent shell — secrets are only available inside the Infisical subprocess.
This is a common footgun; always include `-- <command>` when you need secrets in your
current shell environment.

## Setup

Run `pls secret:fetch` to fetch the selected environment into `.env`, or
`pls secret:scan` to scan tracked content for secrets. Both tasks run
[`scripts/local/secrets.sh`](../../../scripts/local/secrets.sh) (wired in
[`tasks/Taskfile.secret.yaml`](../../../tasks/Taskfile.secret.yaml)); read that
script for the authoritative fetch and scan behavior.
