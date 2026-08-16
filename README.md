# Watermark Cleaner

Watermark Cleaner is a single-file static website that strips hidden, machine-readable
Unicode watermark characters (zero-width spaces, bidirectional controls, variation
selectors, tag characters, private-use code points, and look-alike "invisible" spaces)
out of pasted **text**, and can also scan text to report how many such marks it contains.
Everything runs locally in your browser with plain HTML/CSS/JavaScript — there is no
backend, no upload, and no network request of any kind, so your text never leaves your
device. **Limitation:** it only cleans *text*. It cannot remove watermarks from images,
PDFs, audio, or video, and the scan score reflects only hidden Unicode marks — it does
**not** predict whether a statistical AI-writing detector (GPTZero, Turnitin,
Originality.ai, etc.) will flag the text, because no tool can reliably do that.

## Use it locally

Just double-click `index.html` — it opens in any modern browser and works fully offline.

## Deploy to Netlify

This is a static site with **no build step**. Two ways to publish:

- **Drag-and-drop (fastest):** open <https://app.netlify.com/drop> and drag the project
  folder (the one containing `index.html`) onto the page. Netlify hosts it instantly.
- **Connect a Git repo:** push this folder to GitHub/GitLab/Bitbucket and "Import" it in
  Netlify. Leave the **build command empty** and set the **publish directory** to the
  repository root (`.`).

No environment variables, functions, or configuration are required.
