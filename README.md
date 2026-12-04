# ASCII Portrait — Photo to Living ASCII Art

Single-file website. Upload a photo → it becomes animated ASCII art (shimmer, wave, blinking eyes, cursor glow). Admin panel lets you save portraits to the gallery.

## Files
- `index.html` — the whole site (open it in any browser, it works)
- `gallery.json` — the gallery data (default portrait: "Golden Hour")
- `assets/` — the demo portrait photo used to make the default ASCII art

## Live korar steps (GitHub + Render, free)

### 1. GitHub repo
1. github.com → New repository → name: `ascii-portrait` → Public → Create.
2. Upload files: `index.html` and `gallery.json` (repo root-এ, folder-এর ভিতরে না)।
3. Commit.

### 2. Render (Static Site — free)
1. dashboard.render.com → New → Static Site → GitHub repo `ascii-portrait` connect করো।
2. Publish Directory: `.` (dot) — Build Command খালি রাখো।
3. Deploy → live link পাবে, যেমন `https://ascii-portrait.onrender.com`।

## Admin panel
- Site-এর উপরে ⚙ Admin button → PIN দাও। Default PIN: **1234**।
- Photo upload করো → preview-এ **দুই চোখে দুইবার tap** করো (চোখ blink করবে) → title লেখো → **Add to gallery**।
- PIN বদলাতে চাইলে Admin panel-এর নিচে Change PIN।

## Notun portrait sobar jonno live korbo kivabe?
Admin-এ add করা portrait প্রথমে শুধু তোমার device-এ save থাকে (static site-এর নিজের server storage নেই)।
1. Admin → **Export gallery.json** → file download হবে।
2. GitHub repo-তে পুরনো `gallery.json` replace করে commit করো।
3. Render নিজে redeploy করবে — নতুন portrait সবার site-এ চলে আসবে।

## Features
- Live converter: detail / contrast / colour (green, amber, white, original) / animation control
- Blink: চোখ mark করলে ৩–৫ সেকেন্ড পর পর blink করে (reel-এর মতো)
- Cursor glow: mouse নিলে কাছের character গুলো জ্বলে ওঠে
- Download PNG + Copy ASCII text
- Gallery: click করলেই বড় করে দেখা যায়
- Privacy: photo browser-এই convert হয়, কোথাও upload হয় না
