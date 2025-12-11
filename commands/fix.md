---
name: fix
description: Fix a specific Chrome extension compliance issue with guided assistance
argument-hint: "[issue-id or category]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Glob
  - Grep
---

# Fix Chrome Extension Compliance Issue

Guide the user through fixing a specific Chrome Web Store compliance issue.

## Arguments

Accept one of:
- **Issue ID** from scan results (e.g., `mv2-background`, `permission-excessive`)
- **Category** (e.g., `permissions`, `manifest`, `csp`)

## Fix Process

### 1. Identify the Issue

Parse the argument to determine what needs fixing:

**Issue IDs:**
- `mv2-background` - Convert to MV3 service worker
- `mv2-manifest` - Update manifest version
- `permission-unused-[name]` - Remove unused permission
- `permission-broad-hosts` - Narrow host permissions
- `remote-code` - Remove remote code execution
- `csp-unsafe` - Fix content security policy
- `inline-script` - Remove inline scripts
- `obfuscated-code` - Deobfuscate code
- `missing-icons` - Add required icons
- `single-purpose` - Address single purpose concerns

**Categories:**
- `permissions` - All permission issues
- `manifest` - Manifest configuration issues
- `csp` - Content security policy issues
- `code` - Code quality issues

### 2. Show Current State

Display the current problematic configuration:

```
## Current State

**File:** `path/to/file`
**Issue:** [Description of what's wrong]

Current content:
```[language]
[Current code/config]
```
```

### 3. Explain the Problem

Provide context on why this is a problem:

```
## Why This Causes Rejection

- **Policy:** [Chrome Web Store Policy reference]
- **Rejection Message:** "[Typical rejection message]"
- **Impact:** [What happens if not fixed]
```

### 4. Show the Fix

Present the solution:

```
## Solution

[Explanation of what needs to change]

Updated content:
```[language]
[Fixed code/config]
```
```

### 5. Apply Fix

Ask for confirmation, then apply the fix:

1. Confirm with user before making changes
2. Use Edit tool to update the file
3. Show diff of changes made
4. Verify fix was applied correctly

### 6. Validate Fix

After applying:

1. Re-check the specific issue
2. Confirm it's resolved
3. Check for any new issues introduced
4. Suggest running full scan to verify

## Common Fixes Reference

### Convert MV2 Background to MV3 Service Worker

**Change in manifest.json:**
```json
// Before (MV2)
{
  "manifest_version": 2,
  "background": {
    "scripts": ["background.js"],
    "persistent": false
  }
}

// After (MV3)
{
  "manifest_version": 3,
  "background": {
    "service_worker": "background.js",
    "type": "module"
  }
}
```

**Update background.js:**
```javascript
// Before - using localStorage
localStorage.setItem('key', 'value');

// After - using chrome.storage
chrome.storage.local.set({ key: 'value' });
```

### Remove Unused Permission

**Edit manifest.json:**
```json
// Before
{
  "permissions": ["storage", "tabs", "history", "bookmarks"]
}

// After (if tabs, history, bookmarks unused)
{
  "permissions": ["storage"],
  "optional_permissions": ["tabs"]
}
```

### Narrow Host Permissions

**Edit manifest.json:**
```json
// Before
{
  "host_permissions": ["<all_urls>"]
}

// After
{
  "host_permissions": ["https://api.yourservice.com/*"],
  "optional_host_permissions": ["https://*/*"]
}
```

### Fix Content Security Policy

**Edit manifest.json:**
```json
// Before (too permissive)
{
  "content_security_policy": {
    "extension_pages": "script-src 'self' 'unsafe-inline'; object-src 'self'"
  }
}

// After (restrictive)
{
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  }
}
```

### Remove Inline Scripts

**Before (popup.html):**
```html
<button onclick="handleClick()">Click</button>
<script>
  function handleClick() {
    alert('Clicked!');
  }
</script>
```

**After (popup.html):**
```html
<button id="myButton">Click</button>
<script src="popup.js"></script>
```

**Create popup.js:**
```javascript
document.getElementById('myButton').addEventListener('click', () => {
  alert('Clicked!');
});
```

### Convert webRequestBlocking to declarativeNetRequest

**Edit manifest.json:**
```json
// Before (MV2)
{
  "permissions": ["webRequest", "webRequestBlocking", "<all_urls>"]
}

// After (MV3)
{
  "permissions": ["declarativeNetRequest"],
  "declarative_net_request": {
    "rule_resources": [{
      "id": "ruleset_1",
      "enabled": true,
      "path": "rules.json"
    }]
  }
}
```

**Create rules.json:**
```json
[
  {
    "id": 1,
    "priority": 1,
    "action": { "type": "block" },
    "condition": {
      "urlFilter": "tracking.example.com",
      "resourceTypes": ["script", "image"]
    }
  }
]
```

### Add Required Icons

Create icons at these sizes:
- `icons/icon16.png` - 16x16
- `icons/icon32.png` - 32x32
- `icons/icon48.png` - 48x48
- `icons/icon128.png` - 128x128

**Add to manifest.json:**
```json
{
  "icons": {
    "16": "icons/icon16.png",
    "32": "icons/icon32.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  },
  "action": {
    "default_icon": {
      "16": "icons/icon16.png",
      "32": "icons/icon32.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  }
}
```

### Use Optional Permissions

**Edit manifest.json:**
```json
{
  "permissions": ["storage", "activeTab"],
  "optional_permissions": ["tabs", "bookmarks"]
}
```

**Request at runtime:**
```javascript
async function requestTabsPermission() {
  const granted = await chrome.permissions.request({
    permissions: ['tabs']
  });

  if (granted) {
    // Use tabs API
  } else {
    // Handle denial
  }
}
```

## Output Format

```
## Fixing: [Issue Name]

### Current State
[Show current problematic state]

### Problem
[Explain why this causes rejection]

### Solution
[Show the fix]

### Changes Applied
[Show diff or summary of changes]

### Verification
✅ Issue resolved
[Any additional notes]

### Next Steps
- Run `/chrome-gatekeeper:scan` to verify all issues fixed
- [Any additional recommendations]
```
