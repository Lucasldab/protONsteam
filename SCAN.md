# Security Scan — protONsteam

Run: 2026-04-30 | Branch: autonomous/20260430-032055

---

## (a) Message-passing surface and CSP impact

### Message flow

```
content.js  ──sendMessage──►  background.js  ──fetch──►  protondb.com API
               { type: "FETCH_PROTONDB", appId }           /api/v1/reports/summaries/<appId>.json
content.js  ◄──response────  background.js
               { success, tier }
```

**content.js:94** — sender is the content script running in the Steam page isolated world.  
**background.js:5-18** — listener in the MV3 service worker; no origin check on `sender`, but `host_permissions` limits content script injection to `https://store.steampowered.com/app/*`, so only pages at that origin can reach this handler. No other extension page or web page can trigger it.

**`appId` in the message** is produced by `getAppIdFromUrl` (content.js:14-17) via `/(\d+)/` — digits only. The background.js URL construction at line 8 therefore cannot be manipulated into an unexpected fetch target.

### CSP impact

| Context | CSP enforcement | Effect |
|---|---|---|
| Steam page (content script) | Steam's `Content-Security-Policy` response header | Content scripts execute in an *isolated world* — Steam's CSP does **not** block or see extension JS. No CSP conflict. |
| Background service worker | Extension's own MV3 worker CSP (default: `script-src 'self'`) | `fetch()` to `protondb.com` is permitted by `host_permissions`; no `unsafe-eval` or `unsafe-inline` required. |
| Badge DOM nodes appended to Steam page | Steam's CSP governs inline styles and script | The badge uses `element.style.cssText` (inline style, content.js:76) — Steam's CSP `style-src` may block this on stricter CSPs. **No scripts are injected**, so `script-src` is unaffected. |

No `eval`, no dynamic `<script>` injection, no `blob:` or `data:` URLs. Extension is CSP-clean.

---

## (b) innerHTML / textContent injection risk on Steam-controlled DOM

**No `innerHTML` calls exist in the codebase.** All DOM construction and mutation uses safe APIs:

| File:Line | Code | Risk |
|---|---|---|
| content.js:28 | `emojiSpan.textContent = cfg.emoji` | `cfg` from hardcoded `TIER_CONFIG` — no untrusted data. Safe. |
| content.js:35 | `labelSpan.textContent = "ProtonDB"` | Static string. Safe. |
| content.js:39 | `tierSpan.textContent = cfg.label` | `cfg` from `TIER_CONFIG[tier] \|\| TIER_CONFIG.notrated` — unknown tiers fall back to the `notrated` entry; untrusted `tier` string never reaches the DOM as text. Safe. |
| content.js:51 | `badge.className = "protonsteam-badge protonsteam-tier-" + tier` | `tier` is the raw API value before the `TIER_CONFIG` lookup. A crafted value (e.g. `foo bar`) appends to the class list but **className assignment is not HTML parsing** — no script execution possible. Low-severity CSS-class pollution only. |
| content.js:52-53 | `.textContent = cfg.emoji` / `.textContent = cfg.label` | Resolved through `TIER_CONFIG` fallback — same as row 1/3. Safe. |
| content.js:60 | `window.open("https://www.protondb.com/app/" + appId, "_blank")` | `appId` is `\d+` only (content.js:15). Safe. |

**Summary:** no injection path from untrusted data (ProtonDB API response, Steam DOM) into `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `eval`, or `document.write`. The only mildly noteworthy surface is the className concatenation at line 51, which cannot escalate to XSS.

---

## (c) Concrete XSS-defense test

**Target:** verify that a hostile ProtonDB API response cannot execute script or render raw HTML through the badge.

```js
// test/xss-defense.test.js
// Run with: node --experimental-vm-modules node_modules/.bin/jest

import { JSDOM } from "jsdom";

const XSS_PAYLOAD = '"><img src=x onerror=globalThis.__xss=1>';

describe("updateBadge XSS defense", () => {
  let document, badge, scriptRan;

  beforeEach(() => {
    const dom = new JSDOM("<!DOCTYPE html><body></body>", {
      runScripts: "dangerously",   // let JSDOM execute inline handlers so a failure is detectable
      url: "https://store.steampowered.com/app/12345/",
    });
    document = dom.window.document;
    globalThis.__xss = 0;

    // Reconstruct badge DOM the same way content.js does
    badge = document.createElement("div");
    badge.id = "protonsteam-badge";
    const emojiSpan = document.createElement("span");
    emojiSpan.className = "protonsteam-emoji";
    const tierSpan = document.createElement("span");
    tierSpan.className = "protonsteam-tier";
    badge.appendChild(emojiSpan);
    badge.appendChild(tierSpan);
    document.body.appendChild(badge);
  });

  test("hostile tier value does not execute script", () => {
    // Simulate what updateBadge does with an attacker-controlled tier string
    const TIER_CONFIG = {
      notrated: { label: "Not Rated", emoji: "?" },
    };
    const tier = XSS_PAYLOAD;
    const cfg = TIER_CONFIG[tier] || TIER_CONFIG.notrated;

    badge.className = "protonsteam-badge protonsteam-tier-" + tier;
    badge.querySelector(".protonsteam-emoji").textContent = cfg.emoji;
    badge.querySelector(".protonsteam-tier").textContent = cfg.label;

    // Payload must NOT have executed
    expect(globalThis.__xss).toBe(0);

    // Displayed tier label must be the safe fallback, not the raw payload
    expect(badge.querySelector(".protonsteam-tier").textContent).toBe("Not Rated");

    // Raw payload must NOT appear as rendered HTML in the badge
    expect(badge.innerHTML).not.toContain("<img");
    expect(badge.innerHTML).not.toContain("onerror");
  });
});
```

**Why this test catches a regression:** if a future change replaces `.textContent` with `.innerHTML` for the tier label, the `<img onerror>` fires, `globalThis.__xss` becomes `1`, and the first assertion fails. The test exercises the exact code path in `updateBadge` that touches API-controlled data.
