---
name: scan
description: Scan Chrome extension for Web Store compliance issues and rejection risks
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Chrome Web Store Compliance Scan

Perform a comprehensive scan of the Chrome extension for potential Web Store rejection issues.

## Scan Process

### 1. Detect Framework

Identify the project framework by checking for these markers:

| Check | Framework |
|-------|-----------|
| `package.json` with "plasmo" dependency | Plasmo |
| `wxt.config.ts` or `wxt.config.js` | WXT |
| `vite.config.ts` with `@crxjs/vite-plugin` | CRXJS/Vite |
| `manifest.json` alone | Vanilla |
| React/Vue/Angular files + `manifest.json` | Framework-based |

Report the detected framework to the user.

### 2. Locate Critical Files

Based on detected framework, find these files:

**Plasmo:**
- `package.json` - Plasmo config
- `build/chrome-mv3-prod/manifest.json` - Generated manifest
- `src/` - Source files

**WXT:**
- `wxt.config.ts` - WXT config
- `.output/chrome-mv3/manifest.json` - Generated manifest
- `entrypoints/` - Entry point files

**Vanilla/Other:**
- `manifest.json` - Main manifest
- `background.js` or `background/`
- `content.js` or `content/`
- `popup/` - Popup files

### 3. Run Compliance Checks

Execute each check category and track issues:

#### A. Manifest Version Check (Critical)
- [ ] `manifest_version` is 3
- [ ] Not using MV2 background pages

**Check for MV2 patterns:**
```json
// REJECT: MV2 background
"background": { "scripts": [...] }

// REQUIRE: MV3 service worker
"background": { "service_worker": "..." }
```

#### B. Permission Audit (Critical)

**Check permissions array:**
- [ ] No unnecessary permissions
- [ ] Permissions match actual usage
- [ ] High-risk permissions justified:
  - `tabs` - Tab info access
  - `history` - Browsing history
  - `cookies` - Cookie access
  - `webRequest` - Network monitoring
  - `management` - Extension management
  - `downloads` - Download access

**Check host_permissions:**
- [ ] No `<all_urls>` without justification
- [ ] Permissions narrowed to specific domains
- [ ] Optional permissions used where appropriate

#### C. Remote Code Check (Critical)

Search codebase for:
- External script loading: `createElement('script')` + external `src`
- Dynamic code patterns that execute strings as code
- `innerHTML` with untrusted content
- Remote script imports

#### D. Content Security Policy
- [ ] CSP doesn't include `unsafe-inline` for extension_pages
- [ ] CSP doesn't include `unsafe-eval` for extension_pages
- [ ] No inline scripts in HTML files

#### E. Single Purpose Check

Analyze extension functionality:
- [ ] One clear primary purpose
- [ ] Features support the main purpose
- [ ] No unrelated feature bundling

#### F. Service Worker Compliance

If background script exists:
- [ ] Using service worker, not background page
- [ ] No DOM access in service worker
- [ ] Using chrome.storage instead of localStorage
- [ ] Handling service worker lifecycle properly

#### G. Privacy and Data

Check for data collection:
- [ ] Privacy policy if collecting data
- [ ] Data collection disclosed
- [ ] No undisclosed tracking
- [ ] Analytics properly disclosed

#### H. Code Quality
- [ ] No obfuscated code
- [ ] Minified code is acceptable
- [ ] Source code readable if requested

#### I. Store Listing Readiness
- [ ] Icons present (16, 32, 48, 128px)
- [ ] Description clear and accurate
- [ ] No keyword stuffing
- [ ] No misleading claims

#### J. Framework-Specific Checks

**Plasmo:**
- [ ] Manifest overrides in package.json valid
- [ ] Content scripts properly configured
- [ ] Build output is MV3

**WXT:**
- [ ] Entry points properly configured
- [ ] Build targets MV3
- [ ] Cross-browser config correct

### 4. Generate Report

Categorize findings by severity:

**🔴 Critical** (will likely cause rejection):
- Manifest V2 usage
- Remote code execution
- Excessive permissions without justification
- Missing privacy policy (if collecting data)

**🟠 Warning** (may cause rejection):
- Broad host permissions
- Unused permissions
- Single purpose concerns
- CSP issues

**🟡 Info** (best practice):
- Permission optimization suggestions
- Store listing improvements
- Code quality recommendations

### 5. Output Format

Present results in this format:

```
## Chrome Extension Compliance Scan Results

**Framework:** [Detected Framework]
**Manifest Version:** [Version]
**Extension Name:** [Name]

### 🔴 Critical Issues ([count])

#### 1. [Issue Title]
- **Location:** `path/to/file:line`
- **Policy:** [Chrome Web Store Policy reference]
- **Issue:** [Description]
- **Fix:** [How to fix]

### 🟠 Warnings ([count])
[Same format]

### 🟡 Info ([count])
[Same format]

### ✅ Passed Checks
- [List of checks that passed]

### Permission Analysis
| Permission | Used | Justified |
|------------|------|-----------|
| storage | ✅ | Low risk |
| activeTab | ✅ | User-initiated |
| tabs | ❓ | Needs justification |

### Summary
- Critical: X issues
- Warnings: X issues
- Info: X items
- **Recommendation:** [Overall assessment]
```

### 6. Provide Fix Commands

After the report, suggest:
- Run `/chrome-gatekeeper:fix [issue-id]` to fix specific issues
- Run `/chrome-gatekeeper:check-framework [framework]` for framework-specific deep dive
