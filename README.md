# Barriers, Tactics & Strategies — Interactive Worksheet

A single-page microsite for the National Network for Racial and Social Justice (Denver 2026).
Participants read a worked example on each card, flip it over to write their own response,
and close with the strategy that ties the four levels together. Everything they type
**autosaves to their browser**, and **Hand in my notebook** compiles it all into a
composition-notebook journal they can print, save as PDF, or submit.

Runs entirely on **Netlify**. No other service required.

## Files
- `index.html` — the entire site (HTML, CSS, JS, fonts, and cover art in one file). No build step.
- `netlify.toml` — Netlify config.

## Deploy with GitHub + Netlify
1. Create a new GitHub repo and add `index.html` and `netlify.toml`.
2. In Netlify: **Add new site → Import an existing project → GitHub**, and pick the repo.
3. Build command: leave blank. Publish directory: `.`
4. Deploy. Your site is live.

(You can also skip GitHub entirely: in Netlify choose **Add new site → Deploy manually**
and drag the folder containing `index.html` and `netlify.toml` onto the page.)

## Collecting responses (Netlify Forms)
The page contains a hidden form named `levels-of-action`. Netlify detects it automatically
at deploy time — no plugin, no code changes.

1. Deploy the site (above).
2. Open your site and submit one test entry (fill a card or two, click **Hand in my
   notebook → Submit to facilitator**).
3. In Netlify, go to your site → **Forms**. You should see `levels-of-action` listed with
   your test submission. Each submission includes the participant's name plus their six
   responses (barrier, internal, inter, inst, struct, strategy).
4. To be notified of new submissions: **Forms → Settings & usage → Form notifications →
   Add notification → Email** (or Slack/outgoing webhook). Done.

### If the form doesn't appear
- Make sure you submitted at least once **on the deployed Netlify URL** (not a local file).
  The form list stays empty until the first real submission arrives.
- Confirm the deploy included `index.html` at the site root.
- Netlify form detection reads the hidden `<form name="levels-of-action" netlify>` in the
  HTML at build time; if you ever rename it, update the `form-name` in the submit script too.

## Autosave
Responses are stored in the browser via `localStorage` under the key `loa-denver-2026`.
Per-device and private to each participant. "Clear my responses" wipes it. Autosave needs
no backend and works even before/without any Netlify form setup.

## Assets are self-contained
The marble cover texture and the Caveat handwriting font are embedded in `index.html`
(base64), so the page renders correctly offline and on any host with no external requests.
`marble.webp` / `marble-tile.webp` are included if you ever want to swap textures.

## Citation
4 Levels of Action framework (Seymour, 2024).
