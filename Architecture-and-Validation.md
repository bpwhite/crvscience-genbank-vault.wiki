# GenBankVault — Architecture, Modules & Validation

**Version**: `1.1.0`  
**Repository**: `crvscience-genbank-vault`

## Source Modules (`src/`)
- `src/exporter.rs`
- `src/gui.rs`
- `src/icon.rs`
- `src/lib.rs`
- `src/main.rs`
- `src/models.rs`
- `src/ncbi_client.rs`
- `src/parsers.rs`
- `src/query_router.rs`
- `src/seed_catalog.rs`
- `src/vault_sqlite.rs`

## Test Suites (`tests/`)
- `tests/integration_tests.rs`

## Preprints & Documentation
- Preprint PDF: `Preprints/crv-science-public-apps-network.pdf`
- Preprint PDF: `Preprints/genbank-vault-ncbi-5gate-multifasta.pdf`
- Doc: `docs/SCIENTIFIC_METHODS.md`
- Doc: `docs/USER_GUIDE.md`

## Standard Build & Test
```bash
cargo test --release
```
