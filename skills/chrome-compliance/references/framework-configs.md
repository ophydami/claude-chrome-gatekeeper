# Framework-Specific Configuration Guide for Chrome Extensions

Detailed configuration requirements for Chrome extension frameworks.

## Plasmo

### Overview

Plasmo is a modern framework for building Chrome extensions with React, Vue, or Svelte.

### Configuration Files

**package.json:**
```json
{
  "name": "my-extension",
  "version": "1.0.0",
  "description": "Extension description",
  "author": "Your Name",
  "plasmo": {
    "manifest": {
      "permissions": ["storage", "activeTab"],
      "host_permissions": ["https://api.example.com/*"]
    }
  },
  "dependencies": {
    "plasmo": "^0.84.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  }
}
```

### Directory Structure

```
my-extension/
├── package.json
├── src/
│   ├── popup.tsx          # Popup page
│   ├── options.tsx        # Options page
│   ├── background.ts      # Service worker
│   ├── contents/          # Content scripts
│   │   └── main.ts
│   └── components/        # React components
├── assets/
│   └── icon.png
└── build/
    └── chrome-mv3-prod/
        └── manifest.json  # Generated
```

### Manifest Configuration via package.json

```json
{
  "plasmo": {
    "manifest": {
      "name": "My Extension",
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
      "content_security_policy": {
        "extension_pages": "script-src 'self'; object-src 'self'"
      }
    }
  }
}
```

### Content Scripts in Plasmo

**src/contents/main.ts:**
```typescript
import type { PlasmoCSConfig } from "plasmo"

export const config: PlasmoCSConfig = {
  matches: ["https://example.com/*"],
  run_at: "document_idle"
}

// Content script code
console.log("Content script loaded")
```

### Background Service Worker

**src/background.ts:**
```typescript
export {}

chrome.runtime.onInstalled.addListener(() => {
  console.log("Extension installed")
})

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  // Handle messages
  return true
})
```

### Common Plasmo Issues

1. **Permissions not in manifest**
   - Add to `plasmo.manifest.permissions` in package.json

2. **Build not MV3**
   - Plasmo defaults to MV3, ensure no MV2 overrides

3. **Content script not loading**
   - Check `config.matches` pattern
   - Verify host permissions include target site

---

## WXT

### Overview

WXT is a framework for building cross-browser extensions with TypeScript.

### Configuration Files

**wxt.config.ts:**
```typescript
import { defineConfig } from 'wxt';

export default defineConfig({
  manifest: {
    name: 'My Extension',
    description: 'Extension description',
    permissions: ['storage', 'activeTab'],
    host_permissions: ['https://api.example.com/*'],
  },
  runner: {
    startUrls: ['https://example.com'],
  },
});
```

### Directory Structure

```
my-extension/
├── wxt.config.ts
├── package.json
├── entrypoints/
│   ├── popup/
│   │   ├── index.html
│   │   └── main.ts
│   ├── background.ts
│   └── content.ts
├── public/
│   └── icon/
│       ├── 16.png
│       ├── 48.png
│       └── 128.png
└── .output/
    └── chrome-mv3/
        └── manifest.json
```

### Entry Points

**entrypoints/background.ts:**
```typescript
export default defineBackground(() => {
  console.log('Background script loaded');

  chrome.runtime.onInstalled.addListener(() => {
    console.log('Extension installed');
  });
});
```

**entrypoints/content.ts:**
```typescript
export default defineContentScript({
  matches: ['https://example.com/*'],
  main() {
    console.log('Content script loaded');
  },
});
```

### Common WXT Issues

1. **Output directory different from expected**
   - Check `.output/chrome-mv3/` for built extension

2. **Cross-browser compatibility**
   - WXT builds for multiple browsers
   - Use `wxt build -b chrome` for Chrome-only

---

## CRXJS with Vite

### Configuration Files

**vite.config.ts:**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { crx } from '@crxjs/vite-plugin';
import manifest from './manifest.json';

export default defineConfig({
  plugins: [
    react(),
    crx({ manifest }),
  ],
});
```

**manifest.json:**
```json
{
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0.0",
  "description": "Extension description",
  "permissions": ["storage", "activeTab"],
  "background": {
    "service_worker": "src/background.ts",
    "type": "module"
  },
  "action": {
    "default_popup": "src/popup/index.html"
  },
  "content_scripts": [{
    "matches": ["https://example.com/*"],
    "js": ["src/content/main.ts"]
  }]
}
```

### Common CRXJS Issues

1. **HMR issues in development**
   - Some features may not hot reload properly

2. **Build path issues**
   - Ensure paths in manifest are relative to project root

---

## Vanilla (No Framework)

### Directory Structure

```
my-extension/
├── manifest.json
├── background.js
├── content.js
├── popup/
│   ├── popup.html
│   ├── popup.js
│   └── popup.css
├── options/
│   ├── options.html
│   └── options.js
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

### manifest.json

```json
{
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0.0",
  "description": "Clear, accurate description",

  "permissions": [
    "storage",
    "activeTab"
  ],

  "background": {
    "service_worker": "background.js",
    "type": "module"
  },

  "action": {
    "default_popup": "popup/popup.html",
    "default_icon": {
      "16": "icons/icon16.png",
      "48": "icons/icon48.png",
      "128": "icons/icon128.png"
    }
  },

  "content_scripts": [{
    "matches": ["https://example.com/*"],
    "js": ["content.js"],
    "css": ["content.css"],
    "run_at": "document_idle"
  }],

  "options_page": "options/options.html",

  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  }
}
```

### background.js (Service Worker)

```javascript
// Service worker - no DOM access
// Use chrome.storage instead of localStorage

chrome.runtime.onInstalled.addListener((details) => {
  if (details.reason === 'install') {
    // First install
    chrome.storage.local.set({ settings: defaultSettings });
  }
});

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === 'getData') {
    chrome.storage.local.get(['data'], (result) => {
      sendResponse(result.data);
    });
    return true; // Keep channel open for async response
  }
});

// Alarm for periodic tasks (service worker may be terminated)
chrome.alarms.create('periodic-task', { periodInMinutes: 30 });

chrome.alarms.onAlarm.addListener((alarm) => {
  if (alarm.name === 'periodic-task') {
    // Do periodic work
  }
});
```

### content.js

```javascript
// Content script - runs in page context

(function() {
  // Check if already injected
  if (window.myExtensionInjected) return;
  window.myExtensionInjected = true;

  // DOM manipulation
  const element = document.querySelector('.target');
  if (element) {
    // Modify page
  }

  // Communicate with background
  chrome.runtime.sendMessage({ type: 'pageLoaded', url: window.location.href });

  // Listen for messages
  chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
    if (message.type === 'getPageData') {
      const data = extractPageData();
      sendResponse(data);
    }
    return true;
  });
})();
```

---

## React Extension (Manual Setup)

### Directory Structure

```
my-extension/
├── manifest.json
├── package.json
├── webpack.config.js
├── src/
│   ├── popup/
│   │   ├── index.tsx
│   │   └── Popup.tsx
│   ├── background/
│   │   └── index.ts
│   ├── content/
│   │   └── index.ts
│   └── components/
└── dist/           # Built extension
```

### webpack.config.js

```javascript
const path = require('path');
const CopyPlugin = require('copy-webpack-plugin');
const HtmlPlugin = require('html-webpack-plugin');

module.exports = {
  mode: 'production',
  entry: {
    popup: './src/popup/index.tsx',
    background: './src/background/index.ts',
    content: './src/content/index.ts',
  },
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: '[name].js',
    clean: true,
  },
  module: {
    rules: [
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader'],
      },
    ],
  },
  resolve: {
    extensions: ['.tsx', '.ts', '.js'],
  },
  plugins: [
    new CopyPlugin({
      patterns: [
        { from: 'manifest.json' },
        { from: 'icons', to: 'icons' },
      ],
    }),
    new HtmlPlugin({
      template: './src/popup/popup.html',
      filename: 'popup.html',
      chunks: ['popup'],
    }),
  ],
};
```

---

## Common Issues Across Frameworks

### 1. Manifest Version

All frameworks should output MV3:
```json
{
  "manifest_version": 3
}
```

### 2. Service Worker vs Background Page

Ensure background is configured as service worker:
```json
{
  "background": {
    "service_worker": "background.js"
  }
}
```

NOT:
```json
{
  "background": {
    "scripts": ["background.js"]
  }
}
```

### 3. Content Security Policy

Default MV3 CSP is restrictive. If you need customization:
```json
{
  "content_security_policy": {
    "extension_pages": "script-src 'self'; object-src 'self'"
  }
}
```

### 4. Web Accessible Resources

MV3 requires specifying which origins can access resources:
```json
{
  "web_accessible_resources": [{
    "resources": ["images/*", "styles/*"],
    "matches": ["https://example.com/*"]
  }]
}
```

### 5. Host Permissions Separate from Permissions

MV3 separates host permissions:
```json
{
  "permissions": ["storage", "activeTab"],
  "host_permissions": ["https://api.example.com/*"]
}
```
