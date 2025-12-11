# Chrome Extension Permission Requirements

Complete reference for Chrome extension permissions and their justification requirements.

## Permission Categories

### API Permissions

Declared in `permissions` array:

| Permission | Purpose | Risk Level | Justification |
|------------|---------|------------|---------------|
| `activeTab` | Access current tab when user clicks | Low | Minimal, user-initiated |
| `storage` | Store extension data | Low | Standard functionality |
| `alarms` | Schedule periodic tasks | Low | Background processing |
| `notifications` | Show notifications | Low | User alerts |
| `contextMenus` | Add context menu items | Low | UI enhancement |
| `tabs` | Access tab URLs/titles | Medium | Explain what tab info used for |
| `bookmarks` | Read/write bookmarks | Medium | Bookmark management |
| `history` | Access browsing history | High | Why need history? |
| `cookies` | Access cookies | High | Authentication/session |
| `webRequest` | Monitor network | High | Network analysis |
| `downloads` | Access downloads | Medium | File handling |
| `management` | Manage extensions | High | Extension management |
| `privacy` | Control privacy settings | High | Privacy tools |
| `proxy` | Control proxy settings | High | Proxy management |
| `system.cpu/memory/storage` | System info | Medium | Resource monitoring |
| `topSites` | Access top sites | Medium | New tab pages |
| `geolocation` | Access location | Medium | Location features |
| `clipboardRead` | Read clipboard | Medium | Clipboard tools |
| `clipboardWrite` | Write clipboard | Low | Copy functionality |

### Host Permissions

Declared in `host_permissions` array:

| Pattern | Scope | Risk Level |
|---------|-------|------------|
| `<all_urls>` | All websites | Very High |
| `*://*/*` | All HTTP/HTTPS | Very High |
| `https://*/*` | All HTTPS | High |
| `https://*.example.com/*` | Domain + subdomains | Medium |
| `https://example.com/*` | Specific domain | Low |
| `https://example.com/api/*` | Specific path | Very Low |

### Optional Permissions

Use `optional_permissions` and `optional_host_permissions` for:
- Features not needed immediately
- Permissions users might not want
- Sensitive permissions

```json
{
  "permissions": ["storage"],
  "optional_permissions": ["tabs", "bookmarks"],
  "host_permissions": ["https://api.myservice.com/*"],
  "optional_host_permissions": ["https://*/*"]
}
```

## Permission Justification Guide

### activeTab

**What it does:** Grants temporary access to current tab when user activates extension.

**When to use:**
- Reading current page content
- Modifying current page
- Getting current URL

**Justification example:**
> "We use activeTab to read the current page when you click our extension, allowing us to extract article content for summarization."

### tabs

**What it does:** Access to `chrome.tabs` API, including URLs and titles of all tabs.

**When to use:**
- Tab management features
- Finding specific tabs
- Tab grouping

**Why high scrutiny:**
- Can see all browsing activity
- Privacy sensitive

**Justification example:**
> "Tab permission is required to search across your open tabs and group related tabs together. We never collect or transmit tab URLs."

### cookies

**What it does:** Read/write cookies for specified domains.

**When to use:**
- Authentication
- Session management
- Cookie editing tools

**Justification example:**
> "Cookie access for example.com is required to maintain your login session. We only access cookies for this specific domain."

### webRequest / webRequestBlocking (MV2)

**What it does:** Monitor and modify network requests.

**MV3 alternative:** Use `declarativeNetRequest`

**When to use:**
- Ad blocking
- Request modification
- Security scanning

**Justification example:**
> "Network request monitoring is required to block tracking requests. We use declarativeNetRequest rules that are transparent and auditable."

### history

**What it does:** Access to browsing history.

**When to use:**
- History search
- History cleanup
- Analytics tools

**Why high scrutiny:**
- Complete browsing record
- Very privacy sensitive

**Justification example:**
> "History access is required to help you find previously visited pages. All processing is done locally; we never transmit your history."

### downloads

**What it does:** Access to download management.

**When to use:**
- Download managers
- Save page content
- File organization

**Justification example:**
> "Download permission allows us to save exported data to your Downloads folder."

### management

**What it does:** Manage other extensions.

**When to use:**
- Extension managers
- Security tools
- Developer tools

**Why high scrutiny:**
- Can disable other extensions
- Security implications

### Host Permission Patterns

**`<all_urls>` justification:**
> "All-sites access is required because our extension works on any webpage you visit to [specific functionality]. We only activate when you click our icon."

**Specific domain justification:**
> "Access to example.com is required to interact with your account and retrieve data from the API."

## Manifest V3 Permission Changes

### Removed/Changed Permissions

| MV2 | MV3 Equivalent |
|-----|----------------|
| `webRequestBlocking` | `declarativeNetRequest` |
| `background` (persistent) | Service worker |
| Unlimited host permissions | More scrutiny |

### declarativeNetRequest

Replace `webRequestBlocking` with declarative rules:

```json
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

**rules.json:**
```json
[
  {
    "id": 1,
    "priority": 1,
    "action": { "type": "block" },
    "condition": {
      "urlFilter": "tracking.example.com",
      "resourceTypes": ["script"]
    }
  }
]
```

## Best Practices

### 1. Principle of Least Privilege

Request minimum permissions needed:

**Bad:**
```json
{
  "permissions": ["tabs", "history", "bookmarks", "<all_urls>"]
}
```

**Good:**
```json
{
  "permissions": ["activeTab", "storage"],
  "optional_permissions": ["tabs"]
}
```

### 2. Use Optional Permissions

Request sensitive permissions only when needed:

```javascript
// Request permission when feature is used
async function enableAdvancedFeature() {
  const granted = await chrome.permissions.request({
    permissions: ['tabs'],
    origins: ['https://*/*']
  });

  if (granted) {
    // Enable feature
  }
}
```

### 3. Narrow Host Permissions

**Instead of:**
```json
{
  "host_permissions": ["<all_urls>"]
}
```

**Use:**
```json
{
  "host_permissions": ["https://api.yourservice.com/*"],
  "optional_host_permissions": ["https://*/*"]
}
```

### 4. Document Permission Usage

In extension description:
> "Permissions used:
> - Storage: Save your preferences locally
> - ActiveTab: Read page content when you click our icon
> - API access (api.example.com): Sync your data"

### 5. Privacy Policy

If collecting any data, include privacy policy explaining:
- What data is collected
- How it's used
- Who it's shared with
- How to delete it

## Permission Request UI

### Install Prompt

Users see permissions at install. Minimize scary permissions:
- `<all_urls>` shows "Read and change all your data on all websites"
- `tabs` shows "Read your browsing history"
- `history` shows "Read and change your browsing history"

### Runtime Permission Request

For optional permissions, users see a prompt when requested:

```javascript
chrome.permissions.request({
  permissions: ['tabs'],
  origins: ['https://example.com/*']
}, (granted) => {
  if (granted) {
    console.log('Permission granted');
  } else {
    console.log('Permission denied');
  }
});
```

## Common Rejection Scenarios

### Over-Requesting Permissions

**Rejection:** "Your extension requests more permissions than necessary."

**Fix:** Remove unused permissions, use optional permissions.

### No Justification

**Rejection:** "Please explain why your extension needs [permission]."

**Fix:** Add clear justification in description and privacy policy.

### Broad Host Permissions

**Rejection:** "Please narrow your host permissions or explain why all-sites access is needed."

**Fix:** Use specific domains or make host permissions optional.

### Privacy Concerns

**Rejection:** "Your extension collects user data but doesn't have a privacy policy."

**Fix:** Add comprehensive privacy policy, minimize data collection.
