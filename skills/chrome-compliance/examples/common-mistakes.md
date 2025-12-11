# Common Chrome Web Store Rejection Mistakes

Real-world examples of rejections and their fixes.

## Manifest Version Issues

### Using Manifest V2

**Rejection message:**
> Manifest V2 is deprecated. Please update to Manifest V3.

**Cause:** Extension still uses `"manifest_version": 2`

**Fix:**
1. Update manifest version
2. Convert background page to service worker
3. Replace `webRequestBlocking` with `declarativeNetRequest`
4. Update CSP if needed

```json
{
  "manifest_version": 3,
  "background": {
    "service_worker": "background.js"
  }
}
```

### Background Page Instead of Service Worker

**Rejection message:**
> MV3 extensions must use a service worker for background scripts.

**Bad (MV2 style):**
```json
{
  "background": {
    "scripts": ["background.js"],
    "persistent": false
  }
}
```

**Good (MV3):**
```json
{
  "background": {
    "service_worker": "background.js",
    "type": "module"
  }
}
```

## Permission Issues

### Over-Requesting Permissions

**Rejection message:**
> Your extension requests more permissions than necessary for its functionality.

**Bad:**
```json
{
  "permissions": [
    "tabs",
    "history",
    "bookmarks",
    "cookies",
    "<all_urls>"
  ]
}
```

**Good:**
```json
{
  "permissions": ["storage", "activeTab"],
  "optional_permissions": ["tabs"],
  "host_permissions": ["https://api.myservice.com/*"]
}
```

### No Permission Justification

**Rejection message:**
> Please explain why your extension needs the [permission] permission.

**Fix:** Add clear justification in:
1. Extension description
2. Privacy policy
3. Update submission notes

**Example justification in description:**
> "Permissions used:
> - Storage: Save your preferences and settings locally
> - ActiveTab: Access page content only when you click our icon"

### Broad Host Permissions Without Justification

**Rejection message:**
> Please narrow your host permissions or provide justification for all-sites access.

**Bad:**
```json
{
  "host_permissions": ["<all_urls>"]
}
```

**Better:**
```json
{
  "host_permissions": ["https://api.example.com/*"],
  "optional_host_permissions": ["https://*/*"]
}
```

**If you truly need all URLs:**
Add justification: "This extension needs to work on any website because [specific reason]. We only access page content when the user clicks our icon."

## Single Purpose Issues

### Multiple Unrelated Features

**Rejection message:**
> Your extension includes multiple unrelated features that don't serve a single, clear purpose.

**Examples of violations:**
- Ad blocker + screenshot tool
- Tab manager + password manager
- Bookmark tool + weather widget

**Fix:**
1. Remove unrelated features
2. Create separate extensions for different features
3. Ensure all features support one main purpose

**Good single purpose examples:**
- "Tab management" - tab search, grouping, saving all support this
- "Reading experience" - reader mode, text-to-speech, highlighting all support this

## Remote Code Issues

### Loading External Scripts

**Rejection message:**
> Your extension loads or executes remotely hosted code.

**Bad - loading external script:**
```javascript
const script = document.createElement('script');
script.src = 'https://external.com/script.js';
document.head.appendChild(script);
```

**Fix:** Bundle all code with extension.

### Dynamic Code Execution

**Rejection message:**
> Your extension uses dynamic code execution which is not allowed in MV3.

**Bad - dynamic execution:**
```javascript
// Various forms of executing strings as code are prohibited
```

**Fix:**
- Use static code
- For sandboxed pages, use sandbox in manifest with appropriate CSP
- Refactor to avoid dynamic code

## Privacy Policy Issues

### Missing Privacy Policy

**Rejection message:**
> Your extension collects user data but doesn't have a privacy policy.

**When required:**
- Any data collection
- Any network requests
- Any analytics
- Any user accounts

**Fix:**
1. Create privacy policy page
2. Host at accessible URL (not Google Docs)
3. Link in Chrome Web Store listing
4. Include in extension (options page)

**Privacy policy must include:**
- What data is collected
- How data is used
- Who data is shared with
- Data retention period
- How to request data deletion
- Contact information

### Privacy Policy Not Matching Behavior

**Rejection message:**
> Your privacy policy doesn't accurately describe your extension's data practices.

**Fix:** Audit all data collection including:
- Analytics SDKs
- Error reporting
- Feature usage tracking
- API calls with user data

Update privacy policy to match actual behavior.

## Code Quality Issues

### Obfuscated Code

**Rejection message:**
> Your extension contains obfuscated code which violates our policies.

**Not allowed:**
- Code obfuscation tools
- Encrypted JavaScript
- Deliberately unreadable code

**Allowed:**
- Minification (webpack, terser, rollup)
- TypeScript compilation
- Source maps

**If using minification:**
- Keep source maps available
- Be prepared to provide original source

## Content Security Policy Issues

### Unsafe CSP

**Rejection message:**
> Your extension's content security policy is too permissive.

**Bad:**
```json
{
  "content_security_policy": {
    "extension_pages": "script-src 'self' 'unsafe-inline'; object-src 'self'"
  }
}
```

**Good:**
```json
{
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  }
}
```

### Inline Scripts

**Rejection message:**
> Your extension uses inline scripts which violate CSP.

**Bad:**
```html
<button onclick="doSomething()">Click</button>
<script>
  function doSomething() { }
</script>
```

**Good:**
```html
<button id="myButton">Click</button>
<script src="popup.js"></script>
```

```javascript
// popup.js
document.getElementById('myButton').addEventListener('click', doSomething);
function doSomething() { }
```

## Store Listing Issues

### Misleading Name/Description

**Rejection message:**
> Your extension's name or description is misleading about its functionality.

**Bad names:**
- "BEST Tab Manager - Fast Speed Boost" (keyword stuffing)
- "Google Chrome Helper" (impersonation)
- "Free Premium VPN" (misleading)

**Good names:**
- "Tab Manager Pro"
- "Quick Notes"
- "Page Highlighter"

### Missing or Wrong Screenshots

**Rejection message:**
> Your screenshots don't accurately represent your extension.

**Requirements:**
- Show actual extension UI
- Correct dimensions (1280x800 or 640x400)
- No fake UI elements
- No misleading content

## Service Worker Issues

### Persistent State Assumptions

**Problem:** Service worker terminated, state lost.

**Bad:**
```javascript
// This will be lost when service worker terminates
let userSettings = {};

chrome.runtime.onInstalled.addListener(() => {
  userSettings = { theme: 'dark' };
});
```

**Good:**
```javascript
chrome.runtime.onInstalled.addListener(() => {
  chrome.storage.local.set({ userSettings: { theme: 'dark' } });
});

// When needed
chrome.storage.local.get(['userSettings'], (result) => {
  const settings = result.userSettings;
});
```

### DOM Access in Service Worker

**Problem:** Service workers don't have DOM access.

**Bad:**
```javascript
// This will fail in service worker
document.createElement('div');
localStorage.setItem('key', 'value');
```

**Good:**
```javascript
// Use Chrome APIs instead
chrome.storage.local.set({ key: 'value' });
```

## Deceptive Behavior

### Hidden Functionality

**Rejection message:**
> Your extension has functionality not disclosed in the description.

**Violations:**
- Tracking not mentioned in description
- Features that activate without user action
- Data collection not disclosed

**Fix:**
- Disclose all functionality
- Be transparent about data collection
- Only activate features user explicitly requests

### Misleading UI

**Rejection message:**
> Your extension displays misleading UI elements.

**Violations:**
- Fake system notifications
- UI mimicking Chrome browser
- Fake error messages

**Fix:**
- Use standard extension UI patterns
- Clearly identify notifications as from your extension
