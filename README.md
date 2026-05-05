# MeowPass GitHub Action

Inject E2E encrypted vault secrets into your CI/CD workflows. Zero .env files in your repo.

## Usage

```yaml
- uses: meowrithm/meowpass-action@v1
  with:
    vault_id: ${{ secrets.MEOWPASS_VAULT_ID }}
    token: ${{ secrets.MEOWPASS_TOKEN }}
    master_key: ${{ secrets.MEOWPASS_MASTER_KEY }}
    salt: ${{ secrets.MEOWPASS_SALT }}
```

This exports all vault secrets to `$GITHUB_ENV`, making them available as environment variables in subsequent steps.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `vault_id` | Yes | | Vault ID to pull secrets from |
| `token` | Yes | | MeowPass API key (starts with `mp_`) |
| `master_key` | Yes | | Pre-derived master key (hex-encoded) |
| `salt` | Yes | | Key salt (base64) |
| `mode` | No | `export` | `export` writes to GITHUB_ENV, `env` writes a .env file |
| `env_file` | No | `.env` | Output filename when mode=env |

## Outputs

| Output | Description |
|--------|-------------|
| `count` | Number of secrets injected |

## Setup

1. Create an API key:
   ```bash
   meowpass apikey create ci-key
   ```

2. Get your master key and salt — run `meowpass doctor` to see cached values, or derive from your master password.

3. Add these as GitHub repository secrets:
   - `MEOWPASS_VAULT_ID` — your vault ID
   - `MEOWPASS_TOKEN` — the API key (`mp_...`)
   - `MEOWPASS_MASTER_KEY` — hex-encoded derived key
   - `MEOWPASS_SALT` — base64-encoded salt

## Example: Deploy with secrets

```yaml
name: Deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: meowrithm/meowpass-action@v1
        with:
          vault_id: ${{ secrets.MEOWPASS_VAULT_ID }}
          token: ${{ secrets.MEOWPASS_TOKEN }}
          master_key: ${{ secrets.MEOWPASS_MASTER_KEY }}
          salt: ${{ secrets.MEOWPASS_SALT }}

      - run: npm ci && npm run deploy
        # All vault secrets are now in the environment
```

## Example: Write .env file

```yaml
      - uses: meowrithm/meowpass-action@v1
        with:
          vault_id: ${{ secrets.MEOWPASS_VAULT_ID }}
          token: ${{ secrets.MEOWPASS_TOKEN }}
          master_key: ${{ secrets.MEOWPASS_MASTER_KEY }}
          salt: ${{ secrets.MEOWPASS_SALT }}
          mode: env
          env_file: .env.production
```

## Security

- Secrets are E2E encrypted — decrypted only in the runner
- API key + master key required (two-factor access)
- No secrets stored in action logs
- [Security architecture](https://meowpass.dev/security)

## Links

- [MeowPass](https://meowpass.dev) — CLI-first secret manager
- [Documentation](https://meowpass.dev/integrations)
- [Discord](https://discord.gg/GTZcZKRQu7)
