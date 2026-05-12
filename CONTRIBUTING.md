# Contributing to NEXUS DFIR Workspace

Thank you for your interest in contributing! 🎉

## How to Contribute

### Reporting Bugs
1. Check [existing issues](https://github.com/Aslamiya818/nexus-dfir-workspace/issues) first.
2. Open a new issue with:
   - Browser and version
   - Operating system
   - Steps to reproduce
   - Expected vs actual behavior

### Suggesting Features
Open an issue with the `[Feature Request]` prefix in the title and describe your idea.

### Submitting Code Changes

1. **Fork** this repository
2. **Create a branch**: `git checkout -b feature/your-feature-name`
3. **Make your changes** — all code lives in `nexus-dfir-workspace.html`
4. **Test** in Chrome, Firefox, and Edge before submitting
5. **Commit** with a clear message using [Conventional Commits](https://www.conventionalcommits.org/):
   ```
   feat: add hex viewer to evidence loader
   fix: resolve YARA scan crash on large files
   docs: update README with new browser support info
   ```
6. **Push** and open a **Pull Request**

## Code Style

- Keep all code within the single `nexus-dfir-workspace.html` file
- Use CSS custom properties (`var(--...)`) for all colors
- Follow existing naming conventions for IDs, classes, and functions
- Comment non-obvious forensic logic

## Important

- **Never** commit real evidence files or sensitive data
- Keep the tool **100% offline** — no external API calls
- Maintain browser compatibility (Chrome 90+, Firefox 88+, Edge 90+)

## License

By contributing, you agree that your contributions will be licensed under the **MIT License**.
