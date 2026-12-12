## Summary
- Target Submodule / Repository:
- Taxonomy ID (`[ACTION]-[SUBSYSTEM][TASK].[VARIANT]`):

## Checklist
- [ ] Script is idempotent and safe to re-run non-interactively
- [ ] `README.md` includes `category` and `script number` at the top and a `## Package Dependencies` section
- [ ] Required Debian packages are listed in `# Depends:` and `metadata/manifest.json`
- [ ] `.git/hooks/post-commit` / `re-index.sh` updates `dependencies.md`, `INDEX.md`, and `MANIFEST.sha256`
