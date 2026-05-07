# Private Copilot Plugin Template

This directory is a minimal private marketplace template for GitHub Copilot plugins in VS Code.

It is preconfigured for the repository `alexlee84/my-copilot-plugin`.

It gives you:

- a private marketplace manifest at `.github/plugin/marketplace.json`
- one installable plugin at `plugins/team-dev-helper/`
- one starter skill at `plugins/team-dev-helper/skills/private-repo-helper/SKILL.md`
- VS Code settings examples for marketplace registration and auto-update

## Intended use

1. Copy this directory into the `alexlee84/my-copilot-plugin` repository.
2. Push the repository to GitHub.
3. Add the marketplace repository to VS Code by using the example in `examples/vscode.settings.json`.
4. Optionally commit the example in `examples/copilot.settings.json` as `.github/copilot/settings.json` in a workspace that should recommend the plugin to the team.

## Layout

```text
 my-copilot-plugin/
├── .github/plugin/marketplace.json
├── examples/
│   ├── copilot.settings.json
│   └── vscode.settings.json
└── plugins/
    └── team-dev-helper/
        ├── plugin.json
        └── skills/
            └── private-repo-helper/
                └── SKILL.md
```

## Likely customizations

- plugin name and skill description if you want a different internal focus
- the SSH URL in `examples/vscode.settings.json` if you prefer HTTPS instead of SSH

## Update behavior

- Bump the plugin version in `plugins/team-dev-helper/plugin.json` when you publish changes.
- Keep `extensions.autoUpdate` enabled in VS Code so plugin update checks run automatically.
- Users can also run `Extensions: Check for Extension Updates` to force a refresh.