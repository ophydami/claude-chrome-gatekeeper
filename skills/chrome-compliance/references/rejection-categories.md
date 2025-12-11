# Chrome Web Store Rejection Categories

Complete reference for all major Chrome Web Store policy violations that cause rejections.

## Single Purpose Policy

### Single Purpose Requirement

**Policy:** Extensions must have a single purpose that is clear to users.

**Violations:**
- Multiple unrelated features
- Feature creep beyond original description
- "Swiss army knife" extensions
- Bundling unrelated functionality

**Examples of rejection:**
- Ad blocker that also has a screenshot tool
- Password manager with built-in VPN
- Tab manager that also blocks trackers

**How to comply:**
- One primary function
- Supporting features must relate to primary
- Clear description of purpose
- Remove unrelated features

### Narrow and Easy-to-Understand

Extensions must have:
- Clear, descriptive name
- Accurate description
- Single, obvious use case
- Intuitive functionality

## Permission Policy

### Minimum Permissions

**Policy:** Request only permissions necessary for functionality.

**High-risk permissions requiring justification:**
| Permission | Risk Level | Justification Required |
|------------|------------|------------------------|
| `<all_urls>` | Very High | Why all sites? |
| `tabs` | High | Why tab info? |
| `webRequest` | High | Network modification? |
| `cookies` | High | Why cookies? |
| `history` | High | Why browsing history? |
| `downloads` | Medium | Why download access? |
| `management` | High | Why manage extensions? |
| `clipboardRead` | Medium | Why clipboard? |
| `geolocation` | Medium | Why location? |

### Permission Justification

For each permission, provide:
1. **Why needed** - Technical reason
2. **What it enables** - User benefit
3. **Data handling** - How data is used/protected

### Optional Permissions

Use optional permissions when possible:
```json
{
  "optional_permissions": ["tabs", "bookmarks"],
  "optional_host_permissions": ["https://*/*"]
}
```

Benefits:
- Less intimidating install prompt
- Users grant when needed
- Builds trust

## Manifest V3 Requirements

### Background Service Workers

**MV2 (rejected):**
```json
{
  "background": {
    "scripts": ["background.js"],
    "persistent": true
  }
}
```

**MV3 (required):**
```json
{
  "background": {
    "service_worker": "background.js",
    "type": "module"
  }
}
```

### Service Worker Limitations

- No DOM access
- No persistent state (use chrome.storage)
- Event-driven (may be terminated)
- Must handle lifecycle events

### declarativeNetRequest

Replace `webRequestBlocking` with `declarativeNetRequest`:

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

### Content Security Policy

**MV3 restrictions:**
- No remote code
- No `unsafe-eval` in extension pages
- Stricter default CSP

## Remote Code Policy

### Prohibited Practices

**Remote script loading:**
```javascript
// REJECTED - Loading external scripts
const script = document.createElement('script');
script.src = 'https://external.com/code.js';
document.head.appendChild(script);
```

**Dynamic code execution:**
```javascript
// REJECTED - Dynamic code from strings
// Using functions that convert strings to executable code
```

**Remote configuration affecting behavior:**
```javascript
// CAREFUL - May be rejected if config changes functionality
fetch('https://api.com/config')
  .then(r => r.json())
  .then(config => {
    // If config significantly changes behavior, this is risky
  });
```

### Allowed Practices

**Bundled code:**
- All JavaScript included in extension package
- Minified/bundled code is fine
- TypeScript compiled to JS is fine

**Fetching data:**
```javascript
// ALLOWED - Fetching data (not code)
fetch('https://api.com/data')
  .then(r => r.json())
  .then(data => {
    // Use data to populate UI, make decisions
    // Do NOT execute data as code
  });
```

## User Data Privacy

### Privacy Policy Requirements

Required if extension:
- Collects personal data
- Transmits data to servers
- Uses analytics
- Has user accounts

**Must include:**
- What data is collected
- How data is used
- Who data is shared with
- How to delete data
- Contact information

### Data Collection Restrictions

**Prohibited:**
- Collecting data without disclosure
- Collecting more than necessary
- Selling user data
- Fingerprinting without consent
- Hidden tracking

**Required:**
- Clear disclosure
- User consent
- Minimum collection
- Secure transmission
- Deletion mechanism

### Sensitive Data

Extra restrictions for:
- Financial data
- Health data
- Authentication credentials
- Personal communications
- Location data

## Deceptive Behavior

### Misleading Functionality

**Rejections for:**
- Hidden features not in description
- Functionality different from description
- Undisclosed behavior
- Unexpected side effects

### Misleading Installation

**Rejections for:**
- Unclear permission reasons
- Forced installation
- Bundled with other software
- Misleading install prompts

### Impersonation

**Rejections for:**
- Copying another extension's branding
- Pretending to be Google/official
- Using trademarked names
- Confusingly similar names

### Fake Engagement

**Rejections for:**
- Fake reviews
- Paid reviews without disclosure
- Rating manipulation
- Artificial downloads

## Store Listing Policy

### Name Requirements

- Descriptive of functionality
- No keyword stuffing
- No misleading claims
- No excessive punctuation
- No ALL CAPS
- Max 45 characters

**Bad:** "BEST Tab Manager - Fast Tabs Speed Boost Performance"
**Good:** "Tab Manager Pro"

### Description Requirements

- Accurate functionality description
- Permission justification
- No keyword stuffing
- No competitor mentions
- No unverifiable claims

### Screenshots

- Must show actual extension UI
- No misleading mockups
- No fake notifications
- Current version screenshots
- Required sizes: 1280x800 or 640x400

### Icons

Required sizes:
- 128x128 (store listing)
- 48x48 (extension management)
- 16x16 (favicon)

## Code Quality

### Obfuscation Policy

**Prohibited:**
- Code obfuscation tools
- Encrypted code
- Deliberately unreadable code
- Hidden functionality

**Allowed:**
- Minification (webpack, terser)
- TypeScript compilation
- Standard bundling
- Source maps (recommended)

### Code Review

Google may request:
- Source code access
- Build process documentation
- Explanation of functionality
- Deobfuscated code

## Malware and Unwanted Software

### Automatic Rejection

- Mining cryptocurrency
- Stealing data
- Installing additional software
- Modifying browser without consent
- Redirecting searches
- Injecting ads

### Unwanted Behavior

- Difficult to uninstall
- Blocks other extensions
- Modifies new tab without disclosure
- Changes homepage without consent

## API Abuse

### Chrome API Restrictions

Properly use:
- `chrome.tabs` - Only for tab management
- `chrome.webRequest` - Only for declared purposes
- `chrome.cookies` - Only for authentication/functionality
- `chrome.storage` - For legitimate data storage

### Rate Limiting

Don't abuse APIs:
- Respect rate limits
- Don't spam API calls
- Cache when appropriate

## Regional and Legal

### Legal Compliance

- GDPR (EU users)
- CCPA (California users)
- Age restrictions
- Local laws

### Prohibited Content

- Illegal activities
- Gambling (where prohibited)
- Adult content (without rating)
- Hate speech
- Violence

## Appeal Process

### If Rejected

1. Read rejection reason carefully
2. Review specific policy cited
3. Make necessary changes
4. Submit appeal with explanation

### Appeal Tips

- Be specific about changes
- Reference exact policy
- Provide evidence of compliance
- Be professional
- Don't argue, explain

### Common Appeal Scenarios

**Permission justification:**
"We need [permission] because [specific reason]. We only use it for [specific purpose]. See our privacy policy at [URL] for details."

**Single purpose clarification:**
"Our extension's single purpose is [purpose]. The features [A] and [B] both support this purpose by [explanation]."
