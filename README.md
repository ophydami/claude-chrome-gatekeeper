# Chrome Gatekeeper

Scan your Chrome extension for Chrome Web Store rejection risks before you submit. Get actionable fixes for compliance issues.

## Features

- **Full Compliance Scan** - Check all Chrome Web Store policies
- **Framework Support** - Vanilla JS/TS, Plasmo, WXT, React/Vue/Angular extensions
- **Manifest V3 Ready** - Ensure MV3 compliance and migration
- **Guided Fixes** - Step-by-step instructions to resolve issues

## Commands

| Command | Description |
|---------|-------------|
| `/chrome-gatekeeper:scan` | Scan project for all compliance issues |
| `/chrome-gatekeeper:fix [issue]` | Fix a specific issue with guidance |
| `/chrome-gatekeeper:check-framework [name]` | Deep check for specific framework |

## What It Checks

### Chrome Web Store Policies

- **Single Purpose** - Extension scope and focus
- **Permissions** - Over-requesting, justification required
- **User Privacy** - Data handling, remote code execution
- **Content Policies** - Deceptive behavior detection
- **API Use** - Deprecated APIs, incorrect usage
- **Manifest V3** - Migration requirements
- **Host Permissions** - Overly broad access patterns
- **Content Security Policy** - Unsafe configurations
- **Code Readability** - Obfuscation policies

### Technical Requirements

- manifest.json configuration
- Permissions justification
- Content Security Policy
- Background service workers (MV3)
- Content scripts configuration
- Web accessible resources
- External messaging setup

### Framework-Specific

| Framework | Files Checked |
|-----------|--------------|
| Vanilla | manifest.json, background.js, content.js |
| Plasmo | package.json, plasmo.config.ts, manifest overrides |
| WXT | wxt.config.ts, manifest.json |
| React/Vue/Angular | manifest.json, build configs, CSP settings |

## Usage

```bash
# Full scan
/chrome-gatekeeper:scan

# Fix specific issue
/chrome-gatekeeper:fix broad-host-permissions

# Framework-specific check
/chrome-gatekeeper:check-framework plasmo
```

## Installation

Add this plugin to your Claude Code configuration or use:

```bash
claude --plugin-dir /path/to/chrome-gatekeeper
```

## License

MIT
