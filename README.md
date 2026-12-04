# ASCII Portrait — a photo, living as ASCII art

One page. One portrait. Admin uploads the picture, the website shows it. The page shows nothing but the portrait — no header text, no title, no box — with the Admin button at the top-right corner.

## Files
- `index.html` — the whole site
- `gallery.json` — the current portrait data (default: "Golden Hour")
- `assets/` — the demo portrait photo

## Live (already deployed)
- Site: https://ascii-portrait-vlpr.onrender.com
- GitHub: https://github.com/hasibboss00/ascii-portrait
- Render: Static Site, Publish Directory ".", no build command.

## How to change the picture
1. Open the site → ⚙ Admin → PIN **258070**.
2. Upload a photo → tap twice on the preview to mark the two eyes (so it blinks) → title → **Save to website**.
3. It shows on your device right away. To show it to everyone: Admin → **Export gallery.json** → replace `gallery.json` in the GitHub repo → Render redeploys by itself.

## Notes
- Photos are converted in the browser — nothing is uploaded to a server.
- The portrait is rendered in the photo's original colours (like the reel) at 120 columns for finer detail, with a gentle shimmer, blinking eyes and cursor glow. On every load the picture opens with a 5-second decode animation — random characters settle into the portrait from all four sides, converging to the centre.
- Background removal: Admin has a "Remove background" checkbox (on by default). When you upload a photo, an in-browser AI (MediaPipe selfie segmentation, loaded from CDN on first use) finds the person and cuts the background, so only the person shows. If it fails (offline, no clear person), the full photo is used instead.
