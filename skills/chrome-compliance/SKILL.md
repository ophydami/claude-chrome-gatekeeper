---
name: Chrome Compliance
description: This skill should be used when the user asks about "Chrome Web Store rejection", "extension compliance", "manifest.json permissions", "Chrome extension rejected", "Manifest V3", "content security policy", "extension permissions", "host permissions", "Chrome extension review", or mentions preparing a Chrome extension for Web Store submission. Provides comprehensive knowledge of Chrome Web Store policies and rejection prevention.
version: 1.0.0
---

# Chrome Web Store Compliance

Comprehensive guidance for ensuring Chrome extensions pass Chrome Web Store review. Covers all major policy violations, framework-specific configurations, and fix patterns.

## Framework Detection

Identify the project framework by checking for these files:

| Framework | Detection Files |
|-----------|-----------------|
| Plasmo | `package.json` with "plasmo" dependency |
| WXT | `wxt.config.ts` or `wxt.config.js` |
| CRXJS/Vite | `vite.config.ts` with `@crxjs/vite-plugin` |
| Vanilla | `manifest.json` without framework markers |
| React/Vue Extension | Framework files + `manifest.json` |

## Critical Files to Check

### Always Required
- **manifest.json** - Extension configuration, permissions, resources

### Framework-Specific Locations

**Plasmo:**
- `package.json` - Plasmo configuration
- `src/` - Source files
- `build/chrome-mv3-prod/manifest.json` - Generated manifest

**WXT:**
- `wxt.config.ts` - WXT configuration
- `entrypoints/` - Entry point files
- `.output/chrome-mv3/manifest.json` - Generated manifest

**Vanilla:**
- `manifest.json` - Main manifest
- `background.js` or `background/service-worker.js`
- `content.js` or content scripts
- `popup.html` / `popup.js`

## Key Policy Categories

### 1. Single Purpose Policy (Critical)

**Requirement:** Extension must have a single, clear purpose.

**Violations:**
- Combining unrelated features (ad blocker + screenshot tool)
- Feature creep beyond original scope
- Kitchen sink extensions

**Compliance:**
- Focus on one primary function
- Related features must support the main purpose
- Clear description of what extension does

### 2. Permission Policy (Critical)

**Principle of Least Privilege:**
- Request only permissions you need
- Justify each permission in description
- Use optional permissions when possible

**High-Risk Permissions (Extra Scrutiny):**
- `<all_urls>` or broad host permissions
- `tabs` with sensitive URL access
- `webRequest` / `webRequestBlocking`
- `cookies`
- `history`
- `downloads`
- `management`
- `privacy`

**Permission Justification Required:**
Each permission should be justified in:
1. Extension description
2. Privacy policy
3. Code comments (for reviewers)

### 3. Manifest V3 Requirements (Critical)

**MV3 is now required for new submissions.**

**Key MV3 Changes:**
| MV2 | MV3 |
|-----|-----|
| Background pages | Service workers |
| `webRequestBlocking` | `declarativeNetRequest` |
| Remote code execution | No remote code |
| Dynamic code execution | CSP restrictions |
| Persistent background | Event-driven |

**Service Worker Requirements:**
```json
{
  "manifest_version": 3,
  "background": {
    "service_worker": "background.js",
    "type": "module"
  }
}
```

### 4. Content Security Policy

**MV3 Default CSP:**
```json
{
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'",
    "sandbox": "sandbox allow-scripts allow-forms allow-popups allow-modals; script-src 'self' 'unsafe-inline' 'unsafe-eval'; child-src 'self';"
  }
}
```

**Restrictions:**
- No `unsafe-eval` in extension pages
- No inline scripts (use separate .js files)
- No remote script loading

### 5. User Privacy Policy

**Requirements:**
- Clear privacy policy if collecting data
- Disclose all data collection
- Minimum data collection
- Secure data handling
- User control over data

**Prohibited:**
- Collecting data without disclosure
- Selling user data
- Fingerprinting users
- Tracking without consent

### 6. Remote Code Execution (Prohibited)

**Violations:**
- Loading scripts from external URLs
- Using dynamic code execution functions (like string-to-code converters)
- `innerHTML` with untrusted content
- Dynamic script injection from remote sources

**Allowed:**
- All code bundled with extension
- Fetching data (JSON, text) from APIs
- Dynamically generated CSS (with caution)

### 7. Host Permissions

**Avoid overly broad permissions:**

**Bad:**
```json
{
  "host_permissions": ["<all_urls>"]
}
```

**Better:**
```json
{
  "host_permissions": [
    "https://api.example.com/*",
    "https://www.specific-site.com/*"
  ]
}
```

**Best (when possible):**
```json
{
  "optional_host_permissions": ["https://*/*"],
  "host_permissions": []
}
```

### 8. Code Readability (Obfuscation Policy)

**Requirements:**
- Code must be human-readable
- No obfuscation
- Minification is allowed but must be mappable
- Source code may be requested

**Allowed:**
- Minified code (webpack, rollup)
- TypeScript compilation
- Standard bundling

**Not Allowed:**
- Code obfuscation tools
- Encrypted code
- Intentionally unreadable code

### 9. Deceptive Behavior

**Prohibited:**
- Misleading description
- Hidden functionality
- Fake reviews/ratings
- Impersonation
- Clickjacking
- Unexpected behavior

### 10. Store Listing Compliance

**Name:**
- Must describe extension function
- No keyword stuffing
- No misleading claims

**Description:**
- Accurate feature description
- Permission justification
- Privacy information

**Screenshots:**
- Actual extension UI
- No misleading images

## manifest.json Structure (MV3)

```json
{
  "manifest_version": 3,
  "name": "Extension Name",
  "version": "1.0.0",
  "description": "Clear, accurate description",

  "permissions": [
    "storage",
    "activeTab"
  ],

  "optional_permissions": [
    "tabs"
  ],

  "host_permissions": [
    "https://api.example.com/*"
  ],

  "optional_host_permissions": [
    "https://*/*"
  ],

  "background": {
    "service_worker": "background.js",
    "type": "module"
  },

  "action": {
    "default_popup": "popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },

  "content_scripts": [{
    "matches": ["https://example.com/*"],
    "js": ["content.js"]
  }],

  "web_accessible_resources": [{
    "resources": ["images/*"],
    "matches": ["https://example.com/*"]
  }],

  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  }
}
```

## Common Permission Patterns

### Minimal Permissions
```json
{
  "permissions": ["activeTab", "storage"]
}
```
- `activeTab`: Only access current tab when user clicks
- `storage`: Local storage for settings

### API Access
```json
{
  "permissions": ["storage"],
  "host_permissions": ["https://api.yourservice.com/*"]
}
```

### Reading Page Content
```json
{
  "permissions": ["activeTab"],
  "content_scripts": [{
    "matches": ["<all_urls>"],
    "js": ["content.js"],
    "run_at": "document_idle"
  }]
}
```

## Scan Checklist

When scanning a Chrome extension, verify:

1. [ ] Manifest version is 3
2. [ ] Permissions are minimal and justified
3. [ ] No `<all_urls>` without justification
4. [ ] Service worker instead of background page
5. [ ] No remote code execution
6. [ ] CSP is restrictive
7. [ ] No obfuscated code
8. [ ] Single, clear purpose
9. [ ] Icons and screenshots present
10. [ ] Privacy policy if collecting data

## Additional Resources

### Reference Files

For detailed information, consult:
- **`references/rejection-categories.md`** - All Chrome Web Store policies
- **`references/framework-configs.md`** - Framework-specific configuration
- **`references/permission-requirements.md`** - Complete permission reference

### Example Files

Working examples in `examples/`:
- **`compliant-manifest.example`** - Properly configured manifest.json
- **`common-mistakes.md`** - Real rejection scenarios and fixes
