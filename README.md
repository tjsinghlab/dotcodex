# dotcodex

Minimal Codex configuration for team work around genetic data.

This repository publishes a small, reviewable `config.toml` template that keeps
Codex work inside a narrower local sandbox. The intent is to make routine agent
work useful without normalizing broad filesystem access.

## Files

- `config.toml`: shared Codex permission profile template.
- `.gitignore`: guardrails for keeping data, secrets, and local state out of
  Git.

## Using The Template

Review `config.toml`, then copy it into a named Codex profile:

```bash
mkdir -p ~/.codex
cp config.toml ~/.codex/team.config.toml
```

Start Codex with that profile when you want to use the template:

```bash
codex --profile team
```

Adjust any home-directory paths for that user's machine before relying on this
profile. The template is intentionally conservative about repository contents:
workspace files are writable, common environment files are denied, and `data/`
under the workspace is denied.

## Scope

Do not put genetic data, clinical data, credentials, access tokens, or
identifiable participant information in this repository. This repo should stay
limited to configuration, documentation, and small text examples that are safe
to publish.

The template allows network access by default so normal developer tools can
work. For regulated or more sensitive workflows, review the network section and
consider adding domain rules or disabling network access by default.
