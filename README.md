# vaultrot

A CLI tool for rotating secrets in HashiCorp Vault with dry-run support and audit logging.

---

## Installation

```bash
go install github.com/yourorg/vaultrot@latest
```

Or build from source:

```bash
git clone https://github.com/yourorg/vaultrot.git && cd vaultrot && go build -o vaultrot .
```

---

## Usage

```bash
# Rotate all secrets under a given path
vaultrot rotate --path secret/myapp --addr https://vault.example.com

# Preview changes without applying them
vaultrot rotate --path secret/myapp --dry-run

# Rotate with audit log output
vaultrot rotate --path secret/myapp --audit-log /var/log/vaultrot/audit.log
```

### Common Flags

| Flag | Description |
|-------------|--------------------------------------|
| `--path` | Vault secret path to rotate |
| `--addr` | Vault server address |
| `--dry-run` | Preview rotation without making changes |
| `--audit-log` | Path to write the audit log |
| `--token` | Vault token (or set `VAULT_TOKEN`) |

---

## Environment Variables

| Variable | Description |
|----------------|--------------------------|
| `VAULT_ADDR` | Vault server address |
| `VAULT_TOKEN` | Authentication token |

---

## Requirements

- Go 1.21+
- HashiCorp Vault 1.12+

---

## License

MIT © yourorg