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

unicodego.netlify.app


