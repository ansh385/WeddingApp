# Vivah Online — Wedding Meeting Website

A single-file wedding ceremony site: create a room as bride or groom, send your
partner a personal link, invite relatives with a separate link, and let an
AI Pandit chant the Saptapadi (with real voice, via your browser's built-in
text-to-speech) before generating a downloadable marriage certificate.

No build step, no server code, no signup required to run it.

## Deploy to GitHub Pages (5 minutes)

1. Create a new **public** GitHub repository (e.g. `our-wedding`).
2. Upload `index.html` to the root of that repository (drag-and-drop on
   github.com works fine, or `git add` + `git push` if you're using the CLI).
3. Go to **Settings → Pages**.
4. Under "Build and deployment", set **Source: Deploy from a branch**,
   branch **main**, folder **/(root)**. Save.
5. Wait ~1 minute, then your site is live at:
   `https://<your-username>.github.io/<repo-name>/`

That's it — open that URL and use "Start a new wedding" as the bride or groom.

## How the links work

When you create a wedding, you get three different links:

| Link | Who it's for | What happens when opened |
|---|---|---|
| Partner link | Your bride/groom | Shows the invite, they click Accept, both of you enter the room |
| Relative link | Anyone you invite | Asks for their name, then seats them as a guest tile |
| Your own link | You (the creator) | Bookmark it — reopening it takes you straight back into the room/ceremony/certificate, at whatever stage things are at |

Each link encodes a `b` (meeting ID) and `r` (role) in the URL, e.g.
`?b=AbC123xYz&r=bride`. That's what keeps everyone synced to the same
meeting without anyone having to type a code.

## How the syncing works (important to understand)

This site has **no backend of its own** — it's pure HTML/CSS/JS, which is
what makes it droppable straight into GitHub Pages. To let different
devices see the same meeting state, it uses **Pantry Cloud**
(getpantry.cloud), a free JSON storage API built for exactly this kind of
static-site use case.

There's a **one-time setup step**: the first person to open the site (the
bride or groom creating the wedding) needs a free Pantry ID. This takes
about 30 seconds:

1. Visit [getpantry.cloud](https://getpantry.cloud/) and sign up — email
   only, no password.
2. Copy the Pantry ID it gives you.
3. Paste it into the app when prompted (it only asks once, and remembers
   it on that device).

After that, every link the app generates has the Pantry ID baked in, so
the partner and relatives never see this step — they just click the link
they were sent.

Trade-offs worth knowing before your wedding day:
- Pantry is a free service — good for a personal event, not something to
  bet a mission-critical system on.
- Anyone who has a link can read/write that meeting's data (there's no
  password beyond possessing the link). Don't post links publicly — only
  send them to people you actually want in the ceremony.
- Free-tier storage services occasionally change their rules or have
  brief outages. If something stops syncing, the app will show an error
  banner with the actual failure reason rather than failing silently —
  that detail is worth sharing if you ask for help debugging it.
- Data isn't guaranteed to live forever; treat the certificate download as
  your permanent copy, not the live meeting state.

### Swapping in your own backend (optional, more robust)

If you want something you fully control, replace the two functions near
the top of the `<script>` block — `kvGet` and `kvSet` — with calls to your
own store (Firebase Realtime Database and Supabase both have free tiers
and generous client-side SDKs that work well from a static site).
Everything else in the app calls only those two functions, so that's the
only part you'd need to touch.

## Customizing

- **Names of the ceremony steps / mantras**: edit the `SHLOKAS` array in
  the script — each entry has `step`, `sanskrit`, and `meaning`.
- **Colors / fonts**: edit the CSS variables at the top of the `<style>`
  block (`--maroon`, `--marigold`, etc.) and the Google Fonts `@import`.
- **Pandit voice**: uses the Web Speech API (`speechSynthesis`), which
  picks a Hindi voice if the visitor's device/browser has one installed,
  otherwise falls back to the default system voice at a slower, more
  ceremonial pace. This runs locally per-device — it is not a shared
  audio stream, so everyone hears their own device speak the same text
  at roughly the same time.

## Known limitations

- No login/authentication — link possession = access.
- No mobile app, just a responsive webpage.
- Certificate is a generated image (PNG), not a legally binding document —
  it's a keepsake, not a government marriage certificate.

## Troubleshooting

**"Could not create the meeting" / "Detail: ..." error** — the banner now
always shows the real HTTP status or error message under "Detail:". If
you need help, share that exact text — it tells you (or me) precisely
what failed rather than guessing.

**A link only opens on the device that created it, not on others** — this
almost always means the link uses `localhost` or `127.0.0.1`. Those
addresses only ever mean "this exact device," on any computer — a second
device physically cannot reach them. Either deploy to GitHub Pages (real
URL, reachable from anywhere), or, for local testing across devices on
the same Wi-Fi, use your computer's LAN IP (something like
`192.168.x.x`) instead of `localhost` in the address.

**Opened the raw file by double-clicking and nothing works** — that loads
it as `file://...`, which browsers treat inconsistently for the kind of
cross-origin requests this app makes. Always serve it over `http://` or
`https://` — either a real deployment, or a local server
(`python3 -m http.server 8000`, then visit `http://localhost:8000/`).

**"Could not verify that Pantry ID"** — double-check you copied the whole
ID from getpantry.cloud with no extra spaces or missing characters.

**A relative's link doesn't show the wedding** — confirm the link was
copied in full. It carries three parts (`b`, `r`, and `p` in the URL) —
if any part got cut off by whatever app it was shared through, it won't
resolve. Re-copy and resend rather than retyping by hand.

