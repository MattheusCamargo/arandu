# arandu

CLI installer and safe lifecycle manager for **Arandu** — an opinionated 360° AI agent engineering framework.

## Usage

```bash
npx arandu init
arandu update --dry-run
arandu update
arandu update --strategy replace
arandu rollback
arandu status
```

Managed metadata lives in `.agents/.arandu/` and backups in `.arandu-backups/`.

## License

MIT License — derived from `vudovn/ag-kit`. See [`LICENSE`](./LICENSE) and [`THIRD_PARTY_NOTICES.md`](../THIRD_PARTY_NOTICES.md).
