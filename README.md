# oauth-callback-success

Static landing page for OAuth popup flows. Hosted on GitHub Pages, intentionally **outside** the CPS / Centile infrastructure to avoid being affected by Java/Restlet response headers (CSP, COOP, …) that can sever `window.opener` or block inline scripts.

Used by:

- IntraSwitch personal-contacts OAuth gateway (Microsoft + Google) — restletapi `MicrosoftAuthCallback` / `GoogleAuthCallback` redirect (302) here after token exchange.
- Mirrors the Supabase reference page at [`third-party-contacts-gateway/test/oauth-success.html`](https://github.com/centile/third-party-contacts-gateway) — must stay in sync.

## How it works

1. Customer browser opens an OAuth popup via `window.open(...)`.
2. Popup goes through the IdP (Microsoft / Google) and lands on the IntraSwitch callback.
3. IntraSwitch exchanges the code for tokens, stores them, then `302` redirects the popup here with one of:
   - `?microsoft_linked=success`
   - `?google_linked=success`
   - no param ⇒ failure / cancelled
4. This page reads the query param, calls `window.opener.postMessage({type:"oauth_success", provider:"..."}, "*")`, then `window.close()` after 1 s.
5. The parent window receives the postMessage (origin-checked on its side) and refreshes its connection state.

## Deploy

```bash
gh repo create ericblanquercentile/oauth-callback-success --public --source=. --remote=origin --push
# Then: Settings → Pages → Source: deploy from main / root → Save
```

After publication, the page is reachable at `https://ericblanquercentile.github.io/oauth-callback-success/`.

## Notes

- `targetOrigin = "*"` because parents are on customer-specific domains; the parent enforces `event.origin === window.location.origin`.
- No external dependencies, no inline `innerHTML` injection (XSS-safe).
- Keep the postMessage payload shape (`{type, provider}`) stable — myxpad's `third-party-{microsoft,google}.js` depends on it.
