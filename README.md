# E T H O S CORE

ETHOS is a browser-based secure messaging and file transfer app for people who want private peer-to-peer communication without creating an account. It uses hybrid quantum-safe encryption: today's standard elliptic-curve cryptography combined with ML-KEM, a post-quantum key exchange selected by NIST. Each browser becomes its own cryptographic node. Users share a node ticket, connect, then exchange messages and files through an encrypted tunnel.

The project is designed around one rule: user content must never fall back to plaintext. If direct peer-to-peer transport is unavailable, ETHOS uses encrypted relay transport instead of weakening the security model.

## What You Can Do

- Send end-to-end encrypted one-to-one messages.
- Embed a private, zero-server live chat widget (`widget.js`) on any website for instant visitor messaging.
- Receive serverless Web Notifications for background visitor messages.
- Create encrypted group chats with persisted group membership.
- Transfer encrypted files directly between devices when WebRTC is available.
- Continue communicating through encrypted Nostr relay fallback when a direct tunnel cannot be established.
- Optionally deploy your own authenticated private Nostr relay so mesh signaling and fallback avoid public relay defaults after E2EE handoff (see [Opt-in BYO Private Relay](#opt-in-byo-private-relay)).
- Use ETHOS from mobile Chrome/Safari and desktop browsers.
- Use the app without email, phone number, signup, or password account.
- Keep local chat history encrypted in the browser, with an optional passphrase lock.
- Copy mobile diagnostics from inside the app when a peer connection needs troubleshooting.
- Treat display-name discovery as unverified; direct peer tickets are the trusted connection path.
- On small screens, use the top-right menu for Network/Metrics, About, and Settings.

## Embeddable Live Chat Widget

ETHOS includes a zero-server, privacy-first live chat widget (Intercom/Crisp alternative) that can be embedded into any website with a single script tag. All messages are end-to-end encrypted between site visitors and the site owner's ETHOS app.

### How to Embed on Your Website

Add the following script tag before the closing `</body>` tag of your site:

```html
<script 
  src="https://aitherapp.github.io/ethos/widget.js?v=3.2.13" 
  data-owner-ticket="YOUR_ETHOS_NODE_TICKET_HERE"
  data-title="Support & Feedback"
  data-greeting="Hello! How can we help you today?"
  data-color="#000000"
  async>
</script>
```

> **Cache bust:** bump the `?v=` query to match each ETHOS release (`package.json` / `src/version.ts`). Without it, browsers may keep an old `widget.js`.

### Configuration Options

| Attribute | Required | Description | Default |
| :--- | :--- | :--- | :--- |
| `data-owner-ticket` | **Yes** | Your ETHOS node ticket (`ethos://node/...`) where visitor messages will be sent. Copy from **Share/Connect tickets** in ETHOS. | — |
| `data-title` | No | Title displayed in the widget header. | `Chat with us` |
| `data-greeting` | No | Initial greeting message displayed to visitors. | `Hello! How can we help you today?` |
| `data-color` | No | Hex color code for the widget launcher bubble and header. | `#000000` |
| `data-relay-url` | No | Private Nostr relay WebSocket URL (`wss://…`) for visitor signaling. When set together with `data-relay-token`, the widget uses this relay only (no public defaults). | — |
| `data-relay-token` | No | Auth token for the private relay (appended as `?token=` on the WebSocket URL). Use with `data-relay-url`. | — |

### Key Features
- **Zero Server Overhead:** Uses Nostr relays for end-to-end encrypted signaling. No central backend or database needed.
- **Shadow DOM Isolation:** Styles are completely isolated to prevent CSS leaks into or out of your website.
- **Context-Aware:** Captures current page path (`window.location.pathname`) so site owners know which page the visitor is viewing.
- **Serverless OS Web Push Notifications:** Uses W3C VAPID and Service Workers for native OS background notifications across macOS, Windows, Android, and iOS.

## Serverless OS Web Push Notifications (VAPID)

ETHOS uses the W3C Web Push VAPID standard and a Service Worker to show native OS notifications when you are not actively using the app. **Widget visitor chats and peer-to-peer chats share the same opt-in push pipeline** — senders call **your** HTTPS push gateway; ETHOS does not run a shared push server for you.

Delivery still goes through vendor push networks (Apple APNs, Google FCM, Microsoft WNS, and similar). Payloads use Web Push RFC 8291 encryption so those networks cannot read notification text.

### Enable your own push gateway

Background push is **off by default**. Turn it on when you want alerts while the ETHOS tab or PWA is in the background.

1. **Deploy a gateway** (pick one path):
   - **Cloudflare (quick):** Use the one-click **Deploy to Cloudflare** button in [`push-gateway/README.md`](push-gateway/README.md). After deploy, **open your Worker HTTPS URL**, copy the gateway URL and auth token from the setup page, then paste them into ETHOS Settings. (CLI secret generation is documented under Advanced in that README.)
   - **Any host:** Run any HTTPS service that implements the same ETHOS push-gateway HTTP API (`GET /v1/vapid-public-key`, subscription register/unregister, `POST /v1/push`). See [`push-gateway/README.md`](push-gateway/README.md) for the full route list and security defaults.
2. **Open ETHOS → Settings** (top-right menu on mobile) and scroll to **OS Notifications**.
3. Turn on **Enable background push**, paste **Gateway URL** and **Auth token**, choose **Content mode** and **Notify when**, then **Save Changes**. Saving registers this browser’s push subscription with your gateway.
4. Allow notification permission when the browser asks.
5. Tap **Test local notification** to confirm OS permissions, then **Test gateway push** (when enabled) to confirm end-to-end delivery through your gateway.

### Settings fields

| Field | Purpose |
| :--- | :--- |
| **Enable background push** | Opt-in switch; nothing is sent until this is on and settings are saved. |
| **Gateway URL** | HTTPS base URL of your push gateway (no path suffix). |
| **Auth token** | Bearer token your gateway expects (stored locally in the browser). |
| **Content mode** | **Minimal** — title `ETHOS`, body `New message`. **Sender** — title includes sender name, generic body. **Preview** — sender name plus a short preview (up to ~80 characters). |
| **Notify when** | **Background only** (default) — remote push unless a live **direct** tunnel is up (relay-only still wakes mobiles). **Always** — also request push for each new message (respects gateway rate limits). |

Your choices are shared with peers over the encrypted handshake so senders (including the embeddable widget) know which gateway URL and token to use when notifying you.

### iPhone and iPad

Add ETHOS to the **Home Screen** and open it from that icon. Web Push for installed PWAs is supported there; background alerts are unreliable if you only keep ETHOS in a regular Safari tab.

### Verify and troubleshoot

- **Test local notification** — browser/OS permission only.
- **Test gateway push** — full path through your gateway and vendor push network.
- If gateway tests fail, check HTTPS URL, token, and that you saved after enabling push (registration must succeed).

## Opt-in BYO Private Relay

Public Nostr relays bootstrap signaling and encrypted fallback, but operators can still see routing and timing metadata. **Private relay is off by default.** When you deploy your own authenticated relay, ETHOS can move owner ↔ peer and owner ↔ widget traffic off public defaults after an encrypted credential handoff.

Message and file payloads stay end-to-end encrypted on either path; a private relay mainly reduces dependence on shared public infrastructure.

v1 note: the active Nostr pool is **process-wide** (not per-relationship). The owner stays **dual-homed** (public defaults + private) after Save so new peers can still bootstrap; peers switch to **private-only** after a successful handoff.

### Enable for peer chat (owner + peer)

1. **Peer:** Open ETHOS → **Settings** and turn on **Pkarr DHT** (nickname discovery). Find the relay owner via DHT search or an existing node ticket.
2. **Owner:** Deploy a relay (pick one path):
   - **Cloudflare (quick):** Use the one-click **Deploy to Cloudflare** button in [`relay/README.md`](relay/README.md). After deploy, **open your Worker URL**, copy the relay WebSocket URL (`wss://…`) and auth token from the setup page, then paste them into ETHOS before the token is dismissed.
   - **Any host:** Run any `wss` service that implements the same ETHOS private-relay Nostr contract (auth token, kinds `41002` / `41003`, size and rate limits). See [`relay/README.md`](relay/README.md) for the wire protocol and security defaults.
3. **Owner:** In **Settings**, enable **private relay**, paste **Relay URL** and **Auth token**, then **Save Changes**. ETHOS probes the private relay first; on success the owner pool becomes **public defaults + private** (dual-homed). Credentials are advertised to peers only after that successful apply.
4. **Connect:** Peers bootstrap on **public Nostr** first (signaling only). After the secure session is up, the owner’s relay URL and token are sent over **E2EE handoff**; the **peer** then switches to the **private relay only**. (Owner remains dual-homed in v1 so further peers can still find them on public bootstrap.)
5. If handoff fails, ETHOS stays on the bootstrap session and shows a clear status — use **Retry private relay handoff** in Settings (manual retry; no silent forever-hybrid after a successful handoff). Disabling private relay restores the public default relay list.

Rotate tokens, observability notes, and non-Cloudflare hosting are documented under **Rotate secrets** and **Portable API** in [`relay/README.md`](relay/README.md).

### Website widget (owner only)

Visitors do not use Pkarr DHT. When both embed attributes are set, the widget uses **only** your private relay (no public Nostr defaults):

| Attribute | Purpose |
| :--- | :--- |
| `data-relay-url` | Private relay WebSocket URL (`wss://…`) |
| `data-relay-token` | Auth token (appended as `?token=` on the WebSocket URL) |

See [Embeddable Live Chat Widget](#embeddable-live-chat-widget) for the full attribute table and embed snippet.

## How Connections Work

ETHOS uses public relays only to help peers find and reach each other. Relays are not trusted with message contents.

1. Each device creates a local cryptographic identity.
2. A user shares their node ticket with another user.
3. The apps exchange encrypted signaling events through Nostr relays.
4. The peers establish a secure session using hybrid quantum-safe key exchange.
5. Messages use a Double Ratchet so message keys evolve over time.
6. Files are split into encrypted chunks for transfer.
7. If direct WebRTC fails, ETHOS can use encrypted relay fallback for resilience.

## Security Model

ETHOS combines classical and quantum-safe post-quantum cryptography. This protects messages against today's attackers while preparing for future quantum computers:

- **Hybrid quantum-safe key exchange**: ML-KEM-1024 plus ECDH P-256.
- **Message protection**: Double Ratchet with AES-256-GCM message encryption.
- **Forward secrecy**: message keys evolve so one message key does not unlock the full conversation.
- **No plaintext fallback**: messages and files remain encrypted even when relayed.
- **Local identity**: your node identity is generated and stored in your browser.

Relays can help deliver encrypted signaling and fallback transport, but they should only see encrypted blobs and routing metadata. They should not be able to read message text, file contents, or cryptographic private keys.

## Local Data

ETHOS stores some data in the browser so the app can work after reloads:

- Your local cryptographic identity.
- Known peer list.
- Encrypted peer display metadata in IndexedDB.
- Encrypted group metadata in IndexedDB.
- Encrypted chat history in IndexedDB.
- Optional history-lock state.
- Redacted diagnostics logs for troubleshooting.

Chat history, peer display names, and group metadata are encrypted at rest. Users can also enable a chat-history passphrase lock from Settings. When enabled, saved conversations remain hidden after reload until the passphrase is entered.

Important limitation: if a device, browser profile, or active app session is compromised, local encryption cannot fully protect data already available to that running app. Keep the device secure and use the history lock on shared devices.

## Reliability Notes

ETHOS tries direct WebRTC first because it is fast and efficient. Some mobile networks, corporate networks, NATs, and sleeping browser tabs can block or interrupt direct connections. ETHOS therefore also supports encrypted relay fallback.

When relay fallback is active, ETHOS pins messages to the established secure relay session so reconnect attempts do not silently deliver messages on an outdated session.

If a peer reloads or asks to resync while the other browser still has stale in-memory relay state, ETHOS starts a fresh encrypted relay handshake instead of trusting the old connection state.

File transfers are reassembled by chunk offset, so relay reordering or duplicate delivery should not corrupt downloaded files.

For best mobile reliability:

- Keep the browser tab open and foregrounded while connecting.
- Ask the peer to open ETHOS before retrying.
- Avoid repeatedly tapping reconnect; the app throttles retries to reduce relay rate limits.
- Use the in-app Diagnostics copy button when reporting connection problems.
- On restrictive networks, configure production TURN in Settings and run **Test ICE Config** until relay candidates appear. See [ICE / TURN Configuration](#ice--turn-configuration).

## ICE / TURN Configuration

Direct WebRTC tunnels use **ICE** to discover network paths between peers. **STUN** helps with simple NAT traversal. **TURN** relays media when UDP is blocked or symmetric NAT prevents a direct path.

Nostr relays in Settings are for **signaling only** (helping peers exchange WebRTC offers/answers). They do not replace TURN for direct tunnel setup.

### Configure in the app

1. Open the app and go to **Settings** (top-right menu on mobile).
2. Scroll to **ICE / TURN Servers**.
3. Choose a provider preset or paste your own `stun:`, `turn:`, or `turns:` URLs.
4. Add optional TURN username and credential if your provider requires them.
5. Click **Add ICE Server**.
6. Click **Test ICE Config** and confirm the result reports relay candidates on networks that need TURN.
7. Click **Save Changes**.

Presets are provided for:

- Metered.ca
- Twilio Network Traversal
- Xirsys
- Self-hosted coturn
- Metered Open Relay (demo only)

Custom entries are stored locally in the browser as `nexus_ice_servers`. TURN credentials stay on the device; they are not sent over Nostr or included in identity export.

### Server priority

When establishing a direct tunnel, ETHOS uses ICE servers in this order:

1. **Custom servers** saved in Settings
2. **Hosted deployment defaults** from build-time environment variables (see below)
3. **Public STUN** fallbacks
4. **Demo TURN** (Metered Open Relay shared credentials) only when no production TURN is configured

The bundled demo TURN is best-effort and not suitable for production traffic. Use your own TURN pool for reliable direct connections on corporate Wi‑Fi, carrier NAT, and similar networks.

If direct WebRTC still cannot connect, ETHOS can continue in **encrypted Nostr relay mode** for text and small files. That path remains end-to-end encrypted.

### Hosted / developer defaults

For deployments you build yourself, you can inject default TURN settings through `.env` (see `.env.example`):

```bash
VITE_TURN_USERNAME=your-username
VITE_TURN_CREDENTIAL=your-credential
VITE_TURN_URLS=turn:turn.example.com:3478,turns:turn.example.com:443?transport=tcp
```

These hosted defaults are used after any user-configured ICE servers and before the public STUN/demo fallbacks.

Local development:

```bash
cp .env.example .env
# optionally fill VITE_TURN_* for your TURN pool
npm install
npm run dev
```

### Troubleshooting direct tunnels

- **Test ICE Config shows no relay candidates:** verify TURN URLs, username, credential, and that your provider allows browser WebRTC traffic.
- **Signaling works but direct tunnel fails:** you likely need working TURN, not more Nostr relays.
- **Direct tunnel fails but chat still works:** ETHOS is probably using encrypted Nostr relay fallback; check the peer transport label in the app.

## What ETHOS Does Not Claim

ETHOS is experimental software. It is built for strong privacy goals, but it has not had the same time, review, or independent audit history as mature messengers.

ETHOS does not claim:

- That browser storage is safe against a fully compromised device.
- That relays hide all metadata, such as timing and relay routing.
- That every mobile browser will keep connections alive while backgrounded.
- That the implementation has been independently audited.
- That it replaces mature, audited messengers for high-risk users today.

Advanced users can add their own relay to reduce dependence on public relays, but the relay operator may still observe connection timing and routing metadata.

## Verify ETHOS

ETHOS should be judged by verifiable artifacts, not by trust-us marketing. Public users can inspect:

- [`/trust/canary.txt`](public/trust/canary.txt): warrant canary (every 14 days).
- [`/trust/canary-policy.md`](public/trust/canary-policy.md): what the canary means and what it cannot prove.
- [`/trust/cryptographic-design.md`](public/trust/cryptographic-design.md): public cryptographic design goals, relay limits, local-data limits, and audit status.
- [`/trust/reproducible-builds.md`](public/trust/reproducible-builds.md): how release receipts and GitHub artifact attestations are checked.
- `trust/release-manifest.json` and `trust/SHA256SUMS` in release builds: source, build, lockfile, and artifact hash receipts.

The source code is published on GitHub at [aitherapp/ethos-core](https://github.com/aitherapp/ethos-core). Anyone can inspect the implementation, verify the published trust artifacts, and reproduce release builds against the public hashes.

## Safe-Use Checklist

- Verify that you are using the expected node ticket for a peer.
- Keep ETHOS open while connecting or transferring files.
- Enable chat-history lock on shared or high-risk devices.
- Add a trusted relay if you want more control over the relay path.
- Export your identity only when you intend to move or back it up.
- Treat diagnostics logs as shareable troubleshooting data, but still review before sending.

## Support ETHOS

ETHOS is developed in the open under the AGPL-3.0 license. Voluntary Monero donations help sustain development.

Official Monero donation address:

```text
457gGJfBaW1KnE8xKorPQxFyrB6hkDvNtfS6JcGF77cDdfeQRKxuwTGNLKWrZohyym6KwKQ6DGJH52bYf4C5APwM4DPjUFD
```

Donations are voluntary support and do not unlock features. ETHOS does not verify payments in the browser. For better privacy, use Monero from a self-custody wallet instead of sending directly from a KYC exchange.

## Developer Notes

### Prerequisites

- Node.js 18+
- npm

### Install & Run

```bash
npm install
npm run dev
```

Open http://localhost:3000 to use the local development app.

### Useful Commands

```bash
npm run lint
npm test
npm run build
npm run build:release
```

For ICE/TURN setup in the running app, see [ICE / TURN Configuration](#ice--turn-configuration).

### Release Flow

ETHOS uses two GitHub Pages targets:

- **Staging:** pushes to the source `staging` branch, or manual runs of the staging workflow, deploy to `aitherapp/ethos-staging`.
- **Production:** version tags matching `v*`, or manual runs of the production workflow, deploy to `aitherapp/ethos`.

Pushing to `main` does not deploy production. Merge or push candidate work to `staging` first, test the staging Pages build, then promote a reviewed build with a version tag or a manual production workflow dispatch.

Required GitHub repository setup:

- Create a `staging` environment with `STAGING_DEPLOY_KEY` and optional `STAGING_TURN_URLS`, `STAGING_TURN_USERNAME`, and `STAGING_TURN_CREDENTIAL` secrets.
- Create a `production` environment with `PAGES_TOKEN` and optional `PRODUCTION_TURN_URLS`, `PRODUCTION_TURN_USERNAME`, and `PRODUCTION_TURN_CREDENTIAL` secrets.
- Protect the `production` environment with required reviewers so production deployments pause for approval before environment secrets are released.
- Enable GitHub Pages for the external staging repository, expected at `https://aitherapp.github.io/ethos-staging/`.

Staging builds intentionally use `npm run build` and do not create release receipts or GitHub artifact attestations. Production builds use `npm run build:release`, record release manifests, and verify artifact attestations before publishing.

### Tech Stack

- React + TypeScript + TailwindCSS
- Vite
- Web Crypto API
- ML-KEM-1024
- Nostr signaling
- WebRTC data channels

## Changelog
### v3.2.13 – Warrant Canary Update (2026-12-03)
- Updated the public warrant canary statement and expected next update (2026-12-17, every 14 days).
- Bumped the app, service-worker, and `widget.js?v=` cache keys so browsers fetch the refreshed canary.

### v3.2.12 – Security: Transitive Dep Pins (2026-10-17)
- Override `source-map-js` to 1.2.2 (Dependabot alert #25 — event-loop DoS via indexed source-map offsets).
- Override `sharp` to 0.35.5 in `push-gateway/` and `relay/` (alerts #26/#27 — librsvg CVE-2026-96889 via wrangler/miniflare).
- Remove unused `gh-pages` npm dependency (deploy is GitHub Actions only), clearing the unpatched `braces` chain (alert #24).
- Bumped the app, service-worker, and `widget.js?v=` cache keys.

### v3.2.11 – Biweekly Canary Cadence (2026-10-17)
- Changed the public warrant canary update cadence from weekly to every 14 days.
- Updated the canary statement date and expected next update (`2026-10-31`).
- Bumped the app, service-worker, and `widget.js?v=` cache keys so browsers fetch the refreshed canary.

### v3.2.10 – Security Deps & Warrant Canary (2026-10-02)
- Upgraded wrangler to 4.147.0 in `push-gateway/` and `relay/` so lockfiles pull undici 7.29.1 (fixes Dependabot alerts 22/23 — TLS certificate validation bypass).
- Refreshed `public/trust/canary.txt` statement date to 2026-10-02 and expected next update to 2026-10-09 (weekly warrant canary cadence).
- Bumped the app, service-worker, and `widget.js?v=` cache keys so browsers fetch the refreshed canary.

### v3.2.9 – About Soft-Resume Notes (2026-09-21)
- Put **v3.2.8 Mobile Soft Resume & Discreet Wake** at the top of About → What Changed Recently (fixed ordering so the latest work shows first).
- Updated About → Reliability Notes to describe soft resume, discreet wake pushes, and sender-side message queuing in English.
- Bumped the app, service-worker, and `widget.js?v=` cache keys.

### v3.2.8 – Mobile Soft Resume & Discreet Wake (2026-09-21)
- Background wake pushes say “Incoming connection…” instead of claiming a delivered “New message”.
- Foregrounding the app (or receiving a push while a client is open) soft-resumes relay sockets without tapping RECONNECT.
- Failed wake-and-send queues the message on the sender until the peer is reachable; handshakes are throttled to avoid private-relay rate limits.
- Bumped the app, service-worker, and `widget.js?v=` cache keys.

### v3.2.7 – Settings Docs Links (2026-09-20)
- Settings help for push gateway and private relay links to the GitHub `push-gateway/` and `relay/` folders.
- Bumped the app, service-worker, and `widget.js?v=` cache keys.

### v3.2.6 – Opt-in BYO Private Relay (2026-09-20)
- Added an opt-in BYO private Nostr relay reference Worker (`relay/`) with one-click Cloudflare deploy, auth token, and kind allowlist.
- Peers discover via Pkarr DHT, bootstrap on public Nostr, then receive relay credentials over E2EE handoff; widget supports `data-relay-url` / `data-relay-token`.
- Bumped the app, service-worker, and `widget.js?v=` cache keys.

### v3.2.5 – Wake Before Relay Ciphertext (2026-09-20)
- Widget always wakes the owner and clears zombie relay sessions before sending ciphertext, so push notifications are paired with chat messages again.
- Relay is only treated as usable when the peer has been recently active; the same wake-wait path applies to ethos→ethos when push is configured.
- Bumped app, service-worker, and `widget.js?v=` cache keys.

### v3.2.4 – Restore Removed Visitors (2026-09-20)
- Re-add deleted visitors via `#aa8f` / `Visitor #aa8f` using local contact labels (not DHT name search).
- Labels survive removal; a new message from a removed visitor restores the contact automatically.
- Refreshed app and service-worker cache versions.

### v3.2.3 – Contact List Hygiene (2026-09-20)
- Connecting to a peer no longer picks up their website widget visitors as your contacts.
- Deleted contacts stay deleted (removal blocklist + disconnect) instead of reappearing from mesh discovery.
- Refreshed app and service-worker cache versions.

### v3.2.2 – Unread Markers & Push Deep-Links (2026-09-20)
- Notification clicks always deliver the deep link via postMessage (and re-read the iOS stash on focus).
- Widget wake retries include the real message id; peer list unread dots plus a “New messages” divider in chat.
- Local widget notifications carry deep-link data; refreshed app and service-worker cache versions.

### v3.2.1 – Deploy Lint Fix (2026-09-20)
- Fixed TypeScript error in `widgetDeliverOutbound` test that blocked the v3.2.0 Pages deploy.
- Refreshed app and service-worker cache versions.

### v3.2.0 – BYO Push & Embeddable Widget (2026-09-20)
- Minor milestone: opt-in BYO push gateway, reliable iPhone wake-ups, and a production-ready site widget.
- Background push via your own HTTPS gateway; notification deep-links open the right chat on iOS PWA.
- Widget shows build version and live connection status; wakes the owner then retries delivery so notis and ciphertext stay paired.
- Embed snippet uses `widget.js?v=` for cache busting; deploy checklist covers all version touchpoints.

### v3.1.100 – Widget Wake Then Deliver (2026-09-20)
- If the owner is asleep, the widget wakes via push, waits for a usable tunnel, then retries send so notifications are not orphaned without ciphertext.
- Peer `sendMessage` only requests remote push after the encrypted payload is on a live direct/relay transport.
- Failed widget deliveries are marked in the visitor UI instead of looking successful.
- Refreshed app and service-worker cache versions.

### v3.1.99 – Widget Script Cache Bust (2026-09-20)
- Documented `widget.js?v=` on the README embed snippet (must match each release) so hotlinked widgets are not stuck on a cached bundle.
- Deploy checklist includes the widget embed query as a required cache-bust touchpoint.
- Refreshed app and service-worker cache versions.

### v3.1.98 – Widget Version & Connection Status (2026-09-20)
- Widget footer shows build version (`ETHOS widget v… · GitHub`); header polls owner transport for Connecting… / Direct / Relay / Offline.
- `APP_VERSION` is shared via `src/version.ts` for app and widget.
- Refreshed app and service-worker cache versions.

### v3.1.97 – Notification Deep-Link Opens Chat (2026-09-20)
- `#/chat/…` notification links mount the chat app (previously only `#app` did, so taps could land on the landing page).
- Service worker stashes deep-link peer/message ids for iOS PWA start_url opens.
- Refreshed app and service-worker cache versions.

### v3.1.96 – Widget Owner Wake-Up (2026-09-20)
- Widget → owner always requests a gateway push (does not trust zombie direct/relay flags on a backgrounded iPhone).
- Refreshed app and service-worker cache versions.

### v3.1.95 – Push Wake-Up Reliability (2026-09-20)
- Background-only mode still requests remote push when only relay appears connected (stale relay no longer blocks iPhone wake-ups).
- App startup reuses the existing Web Push subscription instead of rotating it every load; after enable, the endpoint is re-broadcast to peers.
- Service worker calls `clients.claim()` on activate after cache bumps.
- Refreshed app and service-worker cache versions.

### v3.1.94 – Deep-Link Jump & iOS Input Zoom (2026-09-20)
- Notification taps jump to the target message again (state-driven deep link, DOM retry, absolute open URL in the service worker).
- Composer input is 16px on phones so iOS does not zoom the viewport (which was pushing Send off-screen).
- Refreshed app and service-worker cache versions.

### v3.1.93 – Mobile Composer & Toast Fixes (2026-09-20)
- Status toasts auto-dismiss after a few seconds, dismiss on tap, and sit above the composer on phones so they do not cover Settings Save.
- Push enable/test feedback stays in the Settings panel while Settings is open (no overlapping global toast).
- Mobile chat bar keeps Send on-screen: ephemeral mode is icon-only on narrow viewports.
- Notification deep-links highlight the target message once, clear the URL hash, and stop re-locking scroll to that message.
- Refreshed app and service-worker cache versions.

### v3.1.92 – Push Settings Feedback & Gateway Fixes (2026-09-20)
- Settings shows in-panel status for local/gateway push tests and surfaces upstream `502` / `upstream_failed` details.
- Local notifications await the service worker and use absolute icon URLs (more reliable on Chrome/macOS).
- Push gateway one-click ships a valid default `VAPID_SUBJECT` for Chrome/FCM; pick a **new** project name if re-running Deploy to Cloudflare.
- Refreshed app and service-worker cache versions; weekly warrant canary dates updated.

### v3.1.91 – One-Click Push Gateway Setup (2026-09-19)
- After Cloudflare one-click deploy, open the Worker HTTPS URL to copy the gateway URL and auth token from the English setup page (token shown once).
- Default path needs no Wrangler or `generate-secrets`; CLI secrets remain under Advanced in [`push-gateway/README.md`](push-gateway/README.md).
- Deploy workflows now `npm ci` in `push-gateway/` so gateway setup tests resolve Worker dependencies.
- Refreshed app and service-worker cache versions.

### v3.1.90 – One-Click Push Gateway Setup (build) (2026-09-19)
- Prepared the setup-page release; production deploy failed on missing push-gateway packages and was superseded by v3.1.91.

### v3.1.89 – Opt-in BYO Push Gateway (2026-09-19)
- Added opt-in background OS push via a user-owned HTTPS push gateway (Cloudflare Workers one-click reference in `push-gateway/`, or any host that implements the same API).
- Settings: enable push, gateway URL, auth token, content mode (Minimal / Sender / Preview), and notify when (Background only / Always).
- Widget and peer chats share one push pipeline; notification clicks deep-link to the correct conversation and message.
- Refreshed app and service-worker cache versions.

### v3.1.88 – Secure VAPID Entropy & Private Peer Push (2026-09-19)
- Replaced insecure `Math.random` VAPID fallback with `crypto.getRandomValues` (Code Scanning insecure-randomness).
- Peer chat push notifies only when offline; body stays generic (`[chat] New message`) so E2E plaintext never reaches the OS notification.
- Refreshed app and service-worker cache versions.

### v3.1.87 – Web Push APNs Endpoint Exchange (2026-09-18)
- Exchanged Web Push subscription endpoints over signaling so `widget.js` can trigger background push alerts via Apple APNs / Google FCM when the ETHOS PWA is closed.
- Refreshed app and service-worker cache versions.

### v3.1.86 – iOS PWA Safe Area Fix (2026-09-18)
- Updated iOS PWA status bar style and top navigation padding so search icon and mobile menu sit cleanly below the iPhone clock/status bar.
- Refreshed app and service-worker cache versions.

### v3.1.85 – OS Push Testing & Documentation Update (2026-09-18)
- Added `Test Push` button under Settings -> Node Configuration to verify browser and OS notification settings.
- Documented Serverless OS Web Push (VAPID) section in README.
- Refreshed app and service-worker cache versions.

### v3.1.84 – Serverless Web Push VAPID Implementation (2026-09-18)
- Added W3C Web Push VAPID keypair generation and PushManager auto-subscription.
- Added background `push` event listener in Service Worker for OS notifications on macOS, Windows, Android, and iOS.
- Added direct Web Push HTTP trigger in `widget.js` for instant background alerts.
- Refreshed app and service-worker cache versions.

### v3.1.83 – Web Notifications Permission Prompt Fix (2026-09-18)
- Prompted browser notification permissions on app mount so background visitor alerts display reliably.
- Refreshed app and service-worker cache versions.

### v3.1.82 – Widget Visitor Formatting & Relay Optimization (2026-09-18)
- Auto-parsed `ethos_widget_init` payloads in ETHOS app to display clean chat messages with `Visitor #xxxx (/page)` labels.
- Updated `widget.js` to match owner reply sender IDs and render replies inside widget UI.
- Refreshed app and service-worker cache versions.

### v3.1.81 – Standalone IIFE Widget Bundle Fix (2026-09-18)
- Configured dedicated IIFE build target for `dist/widget.js` so it loads cleanly as a standalone script on any website without ES module import errors.
- Refreshed app and service-worker cache versions.

### v3.1.80 – Widget E2EE Signaling & Relay Throttling (2026-09-18)
- Connected `widget.js` directly to `iroh` signaling to enable two-way E2EE messaging between widget visitors and site owners.
- Throttled WebRTC candidate bursts in Nostr signaling to prevent Nostr relay rate-limiting/banning.
- Preserved optional Pkarr DHT toggle under Settings for nickname searching.
- Refreshed app and service-worker cache versions.

### v3.1.79 – Pkarr Toggle & Privacy Fixes (2026-09-18)
- Added settings toggle for Pkarr DHT peer discovery (disabled by default) to keep ETHOS 100% serverless and eliminate external proxy dependencies.
- Refreshed app and service-worker cache versions.

### v3.1.78 – CORS & PWA Meta Fixes (2026-09-18)
- Added `<meta name="mobile-web-app-capable" content="yes">` to fix browser deprecation warning.
- Fixed Pkarr DHT CORS errors by routing requests through proxy.
- Replaced unreliable Nostr relay `wss://relay.damus.io` with `wss://relay.nostr.band`.
- Refreshed app and service-worker cache versions.

### v3.1.77 – Embeddable Chat Widget & Local Notifications (2026-09-18)
- Introduced embeddable `widget.js` script for embedding ETHOS live chat on external websites with Shadow DOM style isolation.
- Added serverless Web Notifications API integration for background visitor message alerts.
- Refreshed app and service-worker cache versions.

### v3.1.76 – Security Update (Vitest) (2026-09-18)
- Updated Vitest to v4.1.11 to patch GHSA-82fw-gwwq-j7x9 path traversal vulnerability.
- Refreshed app and service-worker cache versions.

### v3.1.75 – Weekly Canary Update (2026-09-18)
- Updated the weekly canary statement.
- Refreshed app cache to prevent stale builds.

### v3.1.74 – Weekly Canary Update (2026-09-10)
- Updated the weekly canary statement.
- Refreshed app cache to prevent stale builds.
### v3.1.73 – Weekly Canary Update (2026-09-01)
- Updated the weekly canary statement.
- Refreshed app cache to prevent stale builds.
### v3.1.72 – Weekly Canary Update (2026-08-25)
- Updated the weekly canary statement.
- Refreshed app cache to prevent stale builds.
### v3.1.71 – Weekly Canary Update (2026-08-17)
- Updated the weekly warrant canary statement and expected next update date.
- Bumped the app and service-worker cache version so browsers fetch the refreshed canary.

### v3.1.70 – Security Update (2026-08-10)
- Applied security patch for postcss and bumped cache version to ensure all clients receive the fix.

### v3.1.69 – Weekly Canary Update (2026-08-10)
- Bumped the app and service-worker cache version so browsers fetch the refreshed canary.
- Updated weekly trust statement.

### v3.1.68 – Canary Update (2026-08-03)
- Updated the public warrant canary to the current weekly statement date.
- Updated canary expiry date to 2026-08-10.
- Bumped the app and service-worker cache version so browsers fetch the refreshed canary.

### v3.1.67 – Security: PostCSS Path Traversal Fix (2026-07-27)
- Pin transitive `postcss` to `8.5.18` to close the `sourceMappingURL` path-traversal issue.
- Keep weekly canary dates fresh and cache-busting aligned.

### v3.1.66 – Canary Update (2026-07-27)
- Updated the public warrant canary to the current weekly statement date.
- Updated canary expiry date to 2026-08-03.
- Bumped the app and service-worker cache version so browsers fetch the refreshed canary.

### v3.1.65 – Keyboard-Safe Mobile Input Bar (2026-07-21)
- Pin the footer to the viewport bottom when the iOS keyboard opens.
- Add keyboard-safe bottom padding in the chat area so messages are never hidden behind the input bar.

### v3.1.64 – Mobile Input Bar Fix (2026-07-21)
- Keeps the send button fully visible inside the mobile viewport so it no longer overflows the right edge.
- Accounts for the mobile safe area and viewport chrome while typing, so the input bar stays reachable.

### v3.1.62 – Canary Update (2026-07-16)

- Updated the public warrant canary to the current weekly statement date.
- Updated canary expiry date to 2026-07-23.

### v3.1.61 – Canary Refresh & Release Sync (2026-07-07)

- Updated the public warrant canary to the current weekly statement date.
- Merged latest staging features into the main production branch and bumped version for cache busting.

### v3.1.60 – Mobile Menu Tap Fix (2026-07-03)

- Keeps the hamburger dropdown above the mobile panel overlay so links remain tappable while Network / Metrics is open.

### v3.1.59 – Compact Mobile Header (2026-07-03)

- Shortened the secure transport badge on very small screens (`RELAY`, `DIRECT`, `GROUP`, `CHAT`) while preserving full labels on wider screens.
- Made the quantum-safe header status icon-only on the smallest screens so labels no longer collide.

### v3.1.58 – Mobile Panel Polish (2026-07-03)

- Made the mobile Network Diagnostics panel scrollable within the phone viewport so bottom content remains reachable.
- Removed the duplicate secure transport label from the chat header and tightened header spacing for mobile.

### v3.1.57 – Real Network Diagnostics (2026-07-03)

- Replaced the decorative Document Sync panel and fake sync speed with real diagnostics: relay count, active peers, selected transport mode, transfers, live relay sockets, reactions, and recent diagnostic entries.
- Made the mobile hamburger dropdown more solid, foregrounded, wider, and easier to click.

### v3.1.56 – Secure Relay Mode (2026-07-03)

**Encrypted relay fallback**
- Separated encrypted relay data events from signaling events with a dedicated Nostr kind and data topic.
- Added relay data envelopes with message IDs, nonces, session checks, and replay rejection.
- Bound relay fallback derivation to peer identity, relay session, and secure relay transport mode.
- Added explicit relay key confirmation before accepting fallback data.
- Limited relay-only file transfer to small files and tells users when direct files need TURN.

**Product status**
- Replaced protocol-heavy peer/header labels with `Secure direct tunnel`, `Secure relay mode`, and usable connection states.
- Relay-only success now clears the connecting state instead of leaving the UI stuck.

### v3.1.55 – Staging Release Flow (2026-07-03)

**Release workflow**
- Added a separate GitHub Pages staging deployment target for testing builds before production.
- Changed production deployment so `main` pushes no longer publish directly to users.
- Documented the staging-first release flow, required GitHub environments, and deployment secrets.

**Transport roadmap**
- Updated the reliable transport roadmap and progress notes to show Phase 1 and Phase 2 completion.
- Clarified that manual SDP pairing, encrypted fallback completion, product-friendly status, and final production verification remain open.

### v3.1.54 – Public Source Trust Copy (2026-07-02)

- Updated landing page and canary policy text so verification points to the public GitHub repository.
- Removed outdated language that implied only supporters could inspect source or reproduce builds.

### v3.1.53 – Production TURN Configuration (2026-07-02)

**Connection reliability**
- Added ICE/TURN server settings in the app with provider presets, local persistence, and ICE candidate testing.
- Direct WebRTC tunnels now prefer user-configured TURN before hosted and demo fallbacks.
- Documented ICE/TURN setup and troubleshooting in the README.

### v3.1.52 – Canary Date Refresh (2026-07-02)

**Trust model**
- Updated the public warrant canary to the current weekly statement date.
- Noted GitHub artifact attestation verification in the public canary text.
- Bumped the app and service-worker cache version so browsers fetch the refreshed canary.

### v3.1.51 – GitHub Artifact Attestations (2026-07-01)

**Release verification**
- Enabled signed GitHub artifact attestations in the public CI deploy workflow.
- Recorded attestation metadata in `trust/release-manifest.json` for deployed releases.
- Updated reproducible-build guidance with `gh attestation verify` instructions.

### v3.1.50 – Open Source Release (2026-07-01)

**Public repository**
- Published ETHOS Core on GitHub under AGPL-3.0 at [aitherapp/ethos-core](https://github.com/aitherapp/ethos-core).
- Updated README, trust docs, and in-app support copy for the open repository.
- Removed leftover AI Studio scaffolding and unused dependencies.
- Bumped the app and service-worker cache version for the release.

### v3.1.49 – Canary Verification Steps (2026-06-25)

**Trust model**
- Added SHA-256 verification instructions directly to the public warrant canary.
- Bumped the app and service-worker cache version so browsers fetch the updated canary text.

### v3.1.48 – Canary Date Refresh (2026-06-25)

**Trust model**
- Updated the public warrant canary to the current weekly statement date.
- Bumped the app and service-worker cache version so browsers fetch the refreshed canary.

### v3.1.47 – Private Repo Deploy Fix (2026-06-14)

**Release verification**
- Skipped GitHub artifact attestation on private source repositories where GitHub does not support it.
- Clarified that SHA-256 release receipts are the active verification path until attestations are available.
- Bumped the app and service-worker cache version so browsers fetch the corrected transparency release.

### v3.1.46 – Transparency Receipts (2026-06-14)

**Trust model**
- Added public canary, canary policy, cryptographic design, and reproducible-build guidance.
- Added release receipts with SHA-256 artifact hashes and CI provenance attestation wiring where GitHub supports it.
- Bumped the app and service-worker cache version so browsers fetch the transparency release.

### v3.1.45 – Landing Slogan Cleanup (2026-06-14)

**Public wording**
- Updated the landing-page slogan to “Secure peer-to-peer messaging” for clearer public positioning.

### v3.1.44 – Security Hardening (2026-06-14)

**Trust fixes**
- Bound claimed peer IDs to handshake public keys before accepting secure relay/WebRTC handshakes.
- Added bounded signaling queues and inbound file-transfer quotas to reduce public-topic and peer-level DoS risk.
- Upgraded locked chat history to a salted PBKDF2 envelope and raised passphrase guidance.
- Made display-name discovery explicitly unverified and added confirmation before connecting.
- Redacted peer/session/name/relay metadata from diagnostics exports by default.

### v3.1.43 – Landing Page Comparison (2026-06-14)

**Discovery**
- Added a public comparison section for ETHOS, Signal, and WhatsApp.
- Kept the copy careful about ETHOS being experimental while Signal and WhatsApp are mature messengers.

### v3.1.42 – Landing Copy Cleanup (2026-06-14)

**Public wording**
- Replaced the awkward server-focused slogan with clearer no-signup messaging.

### v3.1.41 – Public Landing Page (2026-06-14)

**Discovery**
- Added a public landing page at `/` for search engines and first-time visitors.
- Kept the full messaging app available at `/#app` and updated the PWA start URL to open the app directly.
- Added stronger SEO metadata, Open Graph/Twitter tags, and software application JSON-LD.

### v3.1.40 – Donation Action Cleanup (2026-06-14)

**Support ETHOS**
- Removed the Monero wallet-opening button because desktop browsers may not have a `monero:` handler installed.
- Kept the reliable address and wallet URI copy actions.

### v3.1.39 – Local ETHOS App Icon (2026-06-14)

**PWA assets**
- Replaced external `picsum.photos` manifest and favicon references with a local ETHOS SVG icon.
- Added the local icon to the service worker asset cache.

### v3.1.38 – Monero Support Donations (2026-06-14)

**Support ETHOS**
- Added a Monero-only donation card to the About modal with the official ETHOS support address.
- Added copy actions for the address and `monero:` wallet URI.
- Replaced the old donation placeholder copy with clear voluntary-support and privacy notes.

### v3.1.37 – ETHOS Branding Cleanup (2026-06-14)

**User-facing copy**
- Replaced old visible Iroh wording with ETHOS tunnel and peer-ticket language in the app shell.
- Updated the visible transport label from `iroh_hybrid/1` to `ethos_hybrid/1`.

### v3.1.36 – Styled Group Delete Confirmation (2026-06-14)

**Group UI polish**
- Replaced the browser-native group deletion confirmation with an ETHOS-styled modal.
- Clarified the difference between owner delete-for-everyone and local-only removal.

### v3.1.35 – Reliable Group Chat (2026-06-14)

**Group reliability**
- Sends group invites and group messages through the same encrypted per-peer WebRTC-or-secure-relay path used by one-to-one chat.
- Persists group metadata in encrypted IndexedDB storage and migrates legacy `nexus_groups` data out of plaintext localStorage.

**Group ownership**
- Adds an owner field to groups.
- Lets the owner delete a group for every member through encrypted group-delete control events.
- Lets non-owners remove a group locally.

### v3.1.34 – In-App Changelog (2026-06-13)

**User-facing release notes**
- Added a readable changelog to the About modal so users can see recent changes without visiting GitHub.
- Kept the entries focused on user-visible reliability, security, storage, and usability changes.

### v3.1.33 – Relay Resync & Chat Scroll Fixes (2026-06-13)

**Connection reliability**
- Responds to relay resync requests with a fresh secure relay handshake, even when stale in-memory state says an older relay is still connected.
- Keeps relay recovery end-to-end encrypted; no plaintext fallback was added.

**Chat usability**
- Stops forcing the chat view to the newest message while a user is scrolling up to read older messages.
- Keeps automatic scrolling when the user is already near the bottom of the conversation.

### v3.1.3 – Web of Trust Cleanup & Docs Sync (2026-04-28)

**Dead Code Removal**
- Removed all `webOfTrust` code: `verifyNIP26Event()`, `addToWebOfTrust()`, `removeFromWebOfTrust()`, `getWebOfTrust()`, `persistWebOfTrust()`, localStorage loading
- Removed NIP-26 event verification gate in signaling handler (was a no-op with empty Set, added latency to every incoming signal)
- Cleaned up `nexus_web_of_trust` localStorage key from version mismatch reset

**Test Fixes**
- Fixed signaling tests referencing old kind 20202 (now correctly 41002)
- Skipped relay integration tests (require browser WebSocket, not available in Node.js)

**Documentation**
- Synced README changelog with v3.1.0–v3.1.2 changes
- Updated PROGRESS.md with signaling kind fix and webOfTrust removal

### v3.1.2 – Signaling Kind Fix & Trickle Re-enable (2026-04-27)

**Critical Signaling Fix**
- Changed Nostr signaling kind from 20000 → 41002 (regular, non-replaceable)
- Kind 20000 is in the 20000-29999 parameterized replaceable range (NIP-33): relays only keep the latest event per (pubkey, d-tag), causing ICE candidates to overwrite offers
- Kind 41002 is in the 40000-49999 regular range: all events stored independently

**Trickle ICE Re-enabled**
- Re-enabled `trickle: true` on both initiator and responder
- With kind 41002 (non-replaceable), trickle candidates no longer overwrite offers/answers
- Restores proper ICE candidate delivery for NAT traversal

### v3.1.1 – Signaling Topic Routing Fix (2026-04-26)

**Signaling Flow Fix**
- Fixed offerer subscribing to `ticket` instead of own `peerId` for receiving answers
- Answerer now correctly sends responses to offerer's peerId (where offerer is listening)
- This was the root cause of "offer sent but answer never received"

### v3.1.0 – Non-Replaceable Event Kind (2026-04-26)

**Signaling Kind Migration**
- Changed signaling kind from 20000 to 20202 to avoid parameterized replaceable behavior
- Note: 20202 was later found to also be in the replaceable range (20000-29999), superseded by v3.1.2's kind 41002 fix

### v3.0.9 – Bug Fixes from Code Review (2026-04-25)

**Bug Fixes**
- Fix `peer.on('error')` handler missing `handshakeStatus.delete()` causing stale state
- Fix unbounded recursive reconnect on ICE failure – now bounded to 3 retries with 3s delay
- Fix `publishToNostrDiscovery()` fire-and-forget causing unhandled promise rejections
- Fix `reconnect()` not destroying peer connections or cleaning up per-peer crypto state
- Fix `handleNostrOffer()` error path not cleaning up all per-peer Maps

**Cache Invalidation**
- Bumped service worker cache name to `ethos-v3.0.9`
- Incremented manifest query param to ?v=1.6

### v3.1.7 – Signaling Session Isolation (2026-06-11)

**WebRTC signaling fixes**
- Added per-connection `sessionId` values to offers, answers, and ICE candidates
- Ignores stale relay-retained answers/candidates from previous connection attempts
- Prevents `setRemoteDescription(...answer...)` from running after the peer is already stable
- Each retry creates a fresh signaling session, so TURN retries are isolated from older direct attempts

### v3.1.6 – ICE Fallback Retry Fix (2026-06-11)

**WebRTC tunnel fixes**
- Fixed ICE retry hook to use SimplePeer's actual `iceStateChange` event and `ERR_ICE_CONNECTION_FAILURE` error path
- Preserved retry counters across reconnect attempts instead of resetting them on each retry
- Escalates later retries to TURN relay-only mode (`iceTransportPolicy: 'relay'`) when direct/STUN paths fail
- Added `VITE_TURN_URLS` override for production TURN pools

### v3.1.5 – Connection Reliability & Soft Failure (2026-06-11)

**P2P tunnel fixes**
- Restored pending-signal flush (answers/candidates that arrive before WebRTC is ready)
- Added TURN fallback via Open Relay Project for symmetric NAT / UDP-blocked networks
- Bounded ICE retry (3 attempts) for outbound connections
- Extended signaling TTL to 5 minutes; setup failures now mark peers as FAILED

**Soft failure UX**
- Disconnected peers stay in the sidebar with a FAILED badge instead of disappearing
- Click a failed peer to retry the tunnel; peer names and metadata are preserved

**Optional TURN credentials** — set in `.env` for production:
```
VITE_TURN_USERNAME=your-username
VITE_TURN_CREDENTIAL=your-credential
VITE_TURN_URLS=turn:turn.example.com:3478,turns:turn.example.com:443?transport=tcp
```

### v3.0.8 – Reconnection & Pkarr Fixes (2026-04-25)

**Reconnection Fixes**
- Clean up all per-peer crypto state (secrets, ratchet, keys) on connection close/error
- Clean up stale state in `connectByTicket` and `handleNostrOffer` before reconnecting
- Ensure dead connections are properly destroyed and removed from all maps
- Fix relay connections to always attempt all relays (removed unhealthy gate that prevented connections)

**Pkarr Discovery Fix**
- Reverted pkarr DHT to simple direct fetch (CORS errors caught and ignored as best-effort)
- Removed broken CORS proxy code that caused 404s and unhandled rejections
- Pkarr now works reliably on GitHub Pages without third-party proxies

**Cache Invalidation**
- Bumped service worker cache name to `ethos-v3.0.8`
- Incremented manifest query param to ?v=1.5

### v3.0.6 – WebRTC Reliability & Rate Limiting (2026-04-25)

**WebRTC Tunnel Fixes**
- Fixed "Failed to set remote description: Called in wrong state" errors by implementing signal queuing and proper connection lifecycle management
- Resolved "No connection found" errors by registering connections before signaling and flushing pending signals
- Added out-of-order ICE candidate buffering to prevent race conditions
- Disabled ICE trickle (`trickle: false`) to send all candidates in offer/answer, reducing signaling load by ~95% and preventing relay rate-limiting

**Relay & Signaling Improvements**
- Implemented relay health monitoring with automatic failover to healthy relays
- Added proper async error handling for Nostr publish rejections (rate-limit, policy violations)
- Version mismatch detection now triggers hard reload to avoid stale in-memory state

**Cache Invalidation**
- Bumped service worker cache name to `ethos-v3.0.6` for clean upgrade
- Updated localStorage version check to force migration and reload
- Incremented manifest query param to ?v=1.3 to bypass browser cache

### v3.0.5 – Initial Beta Release (2026-04-25)

Initial beta release with post-quantum hybrid key exchange, Double Ratchet, and Nostr signaling.

## License

AGPL-3.0 license
