# wavelink-website

Public landing, privacy and support pages for the **Wavelink Intercom** iOS / iPadOS / watchOS
app. Hosted on GitHub Pages; the privacy and support URLs are the ones registered in App Store
Connect.

## URLs

| Page | URL | Used for |
|---|---|---|
| Landing | https://astorms44.github.io/wavelink-website/ | Marketing URL (optional) |
| Privacy | https://astorms44.github.io/wavelink-website/privacy.html | App Store Connect &rarr; App Privacy &rarr; Privacy Policy URL |
| Support | https://astorms44.github.io/wavelink-website/support.html | App Store Connect &rarr; Support URL |

## Files

- `index.html` — landing page
- `privacy.html` — privacy policy
- `support.html` — support / troubleshooting
- `style.css` — shared styles, matching the `wavelink-releases` dark theme (accent `#4fb3ff`)

## Conventions

- Publisher: Austin Storms (individual Apple Developer enrollment)
- Contact: stormsunity@gmail.com
- Effective date on the privacy policy: August 20, 2026

Mirrors the structure of `gutbook-website`, `trailstation-website` and `northpace-website`, but
uses Wavelink's own visual style rather than the shared green one.

## The privacy story is different from the other apps

The other apps are "Data Not Collected, no servers anywhere." Wavelink **does** involve a server —
but it is one the **customer** installs and operates. So the policy distinguishes two parties:

- **Us**, the app developer: no backend, no analytics, receives nothing.
- **The server operator** (the customer's employer / production company / venue): controls
  accounts, channels and any retained data, and is the data controller for intercom use.

Access and deletion requests therefore go to the customer's Wavelink administrator, not to us.
Keep that distinction if you edit the policy — collapsing it into "we collect nothing" would be
misleading, and collapsing it into "we collect this" would be wrong.

## What the Security section may and may not claim

TLS is **unconditional** on the server (`DeploymentConfig.tlsEnabled` is a hard-coded `true`,
commented "Always on, not configurable"), so the policy must NOT say TLS is an operator choice.

But do not over-claim either: the server accepts cleartext on the same port by design
(`tlsSharePort` first-byte sniffing), and the client only infers `https` for a literal `:443`
(`WavelinkAPI.normalizeUserTypedHost`) — so a hand-typed `host:20101` connects in cleartext.
Invite-link sign-ins do get TLS, because the link provisions the https address *and* the
certificate pin together.

The published text therefore says what is unconditionally true — audio is always AES-256-GCM
encrypted, TLS is always enabled server-side, the certificate is pinned — and does not assert
that every session is TLS. Revisit once the client scheme-persistence fix (R5) ships.

## Updating

```bash
cd ~/Developer/wavelink-website
# edit
git add . && git commit -m "..." && git push
```

GitHub Pages rebuilds in about a minute. Verify the deploy with:

```bash
gh api repos/astorms44/wavelink-website/pages/builds/latest --jq '.status, .created_at'
```

(`curl` to `*.github.io` is blocked from some sandboxed environments, so prefer the `gh api` check.)
