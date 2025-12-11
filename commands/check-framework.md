---
name: check-framework
description: Deep compliance check for a specific Chrome extension framework
argument-hint: "[plasmo|wxt|crxjs|vanilla|react|vue]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
---

# Framework-Specific Deep Check for Chrome Extensions

Perform detailed compliance checking specific to the extension framework being used.

## Supported Frameworks

- `plasmo` - Plasmo framework
- `wxt` - WXT framework
- `crxjs` - CRXJS with Vite
- `vanilla` - No framework (plain JS)
- `react` - React-based extension
- `vue` - Vue-based extension

## Framework-Specific Checks

### Plasmo

**Configuration Files:**
- `package.json` - Plasmo configuration
- `src/` - Source files
- `build/chrome-mv3-prod/` - Build output

**Checks:**

1. **Manifest Configuration in package.json**
   ```json
   {
     "plasmo": {
       "manifest": {
         "permissions": [...],
         "host_permissions": [...]
       }
     }
   }
   ```
   - [ ] Permissions properly declared
   - [ ] Host permissions narrowed

2. **Content Script Configuration**
   ```typescript
   // src/contents/main.ts
   export const config: PlasmoCSConfig = {
     matches: ["https://example.com/*"],
     run_at: "document_idle"
   }
   ```
   - [ ] Matches are specific, not `<all_urls>`
   - [ ] run_at appropriately set

3. **Background Service Worker**
   - [ ] `src/background.ts` uses service worker patterns
   - [ ] No DOM access
   - [ ] Using chrome.storage, not localStorage

4. **Build Output**
   - [ ] `build/chrome-mv3-prod/manifest.json` is MV3
   - [ ] No MV2 patterns in output

5. **Plasmo Version**
   - [ ] Using recent Plasmo version
   - [ ] No deprecated APIs

**Common Plasmo Issues:**
- Manifest overrides not applied correctly
- Content script matches too broad
- Build configuration issues

---

### WXT

**Configuration Files:**
- `wxt.config.ts` - WXT configuration
- `entrypoints/` - Entry point files
- `.output/chrome-mv3/` - Build output

**Checks:**

1. **WXT Configuration**
   ```typescript
   // wxt.config.ts
   export default defineConfig({
     manifest: {
       permissions: ['storage', 'activeTab'],
       host_permissions: ['https://api.example.com/*']
     }
   });
   ```
   - [ ] Permissions minimal
   - [ ] Host permissions specific

2. **Entry Points**
   ```typescript
   // entrypoints/background.ts
   export default defineBackground(() => {
     // Service worker code
   });

   // entrypoints/content.ts
   export default defineContentScript({
     matches: ['https://example.com/*'],
     main() { }
   });
   ```
   - [ ] Content script matches specific
   - [ ] Background uses service worker pattern

3. **Build Output**
   - [ ] `.output/chrome-mv3/manifest.json` is MV3
   - [ ] Correct permissions in output

4. **Cross-Browser Support**
   - [ ] Building for correct target (chrome-mv3)
   - [ ] No browser-specific issues

**Common WXT Issues:**
- Wrong build target
- Entry point configuration errors
- Cross-browser compatibility issues

---

### CRXJS with Vite

**Configuration Files:**
- `vite.config.ts` - Vite configuration
- `manifest.json` - Extension manifest
- `src/` - Source files

**Checks:**

1. **Vite Configuration**
   ```typescript
   // vite.config.ts
   import { crx } from '@crxjs/vite-plugin';
   import manifest from './manifest.json';

   export default defineConfig({
     plugins: [crx({ manifest })]
   });
   ```
   - [ ] CRXJS plugin configured
   - [ ] Manifest imported correctly

2. **Manifest Configuration**
   - [ ] MV3 manifest
   - [ ] Permissions appropriate
   - [ ] Paths in manifest correct for Vite

3. **Build Output**
   - [ ] `dist/` contains MV3 extension
   - [ ] All files bundled correctly

**Common CRXJS Issues:**
- Path resolution issues
- HMR complications
- Build output structure

---

### Vanilla (No Framework)

**Configuration Files:**
- `manifest.json` - Extension manifest
- `background.js` - Service worker
- `content.js` - Content scripts
- `popup/` - Popup files

**Checks:**

1. **Manifest Structure**
   ```json
   {
     "manifest_version": 3,
     "background": {
       "service_worker": "background.js"
     }
   }
   ```
   - [ ] MV3 manifest version
   - [ ] Service worker, not background page
   - [ ] Permissions minimal

2. **Service Worker**
   ```javascript
   // background.js
   // Must not use DOM APIs
   // Must use chrome.storage, not localStorage
   // Must handle lifecycle events
   ```
   - [ ] No DOM access
   - [ ] Using chrome.storage
   - [ ] Event-driven architecture

3. **Content Scripts**
   - [ ] Matches specific
   - [ ] No remote code loading
   - [ ] Proper message passing

4. **Popup/Options Pages**
   - [ ] No inline scripts
   - [ ] External JS files
   - [ ] CSP compliant

**Common Vanilla Issues:**
- MV2 patterns in code
- Inline scripts in HTML
- Service worker lifecycle issues

---

### React-Based Extension

**Configuration Files:**
- `manifest.json` - Extension manifest
- `package.json` - Dependencies
- `webpack.config.js` or `vite.config.ts` - Build config
- `src/` - React source files

**Checks:**

1. **Build Configuration**
   - [ ] Outputs MV3 extension
   - [ ] Separate entry points for popup, background, content
   - [ ] Manifest copied to dist

2. **React in Content Scripts**
   ```javascript
   // If injecting React into pages
   import { createRoot } from 'react-dom/client';
   ```
   - [ ] Shadow DOM if needed for style isolation
   - [ ] Proper cleanup on unmount

3. **State Management**
   - [ ] Using chrome.storage for persistent state
   - [ ] Not relying on in-memory state in service worker

4. **Build Output**
   - [ ] All React code bundled
   - [ ] No external dependencies loaded at runtime

**Common React Issues:**
- Build configuration complexity
- State persistence in service worker
- Style conflicts in content scripts

---

### Vue-Based Extension

**Configuration Files:**
- `manifest.json` - Extension manifest
- `package.json` - Dependencies
- `vite.config.ts` - Build config
- `src/` - Vue source files

**Checks:**

1. **Build Configuration**
   - [ ] Multi-page setup for popup, options
   - [ ] Content script compilation
   - [ ] Background service worker

2. **Vue Components**
   - [ ] Using chrome.storage for state
   - [ ] Proper component lifecycle

3. **Build Output**
   - [ ] MV3 manifest
   - [ ] All Vue code bundled
   - [ ] No external runtime loading

**Common Vue Issues:**
- Similar to React issues
- Vue runtime loading concerns
- Build configuration complexity

---

## Output Format

```
## Framework Deep Check: [Framework Name]

### Configuration Analysis
[Framework-specific configuration review]

### Issues Found

#### 🔴 Critical
[Critical framework-specific issues]

#### 🟠 Warning
[Framework-specific warnings]

#### 🟡 Recommendations
[Framework best practices]

### Framework-Specific Fixes
[Targeted fix instructions]

### Build Verification
- [ ] Build output is MV3
- [ ] Permissions correct in output
- [ ] All code bundled (no remote loading)

### Next Steps
- [Framework-specific recommendations]
```
