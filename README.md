# consulting-website-1

A one-page static website for an independent consulting business. Plain HTML and CSS, with no dependencies or build step.

## Deploy on Vercel

1. In Vercel, choose **Add New > Project** and import this repository.
2. Set **Framework Preset** to **Other**. Leave the build command and output directory empty.
3. Click **Deploy**.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Before going live

Replace the text in square brackets in `index.html` (name, testimonial and contact details).
To change the accent colour, edit `--accent` in `styles.css`.
