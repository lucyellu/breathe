# breathe

**[Try it live →](https://breathcount.netlify.app/)**

A quiet practice. Liquid gradient breath training in a single HTML file.

## What it does

Six breathing techniques — box breathing, Wim Hof, CO₂ tolerance tables, O₂ tolerance tables, 4-7-8, and coherent breathing — wrapped in a meditative liquid-gradient interface.

- Live WebGL gradients on every card (one shader, per-palette uniforms)
- Five themes (light, dark, ink, forest, bloom) with a built-in editor for customizing each
- Tap the orb mid-session to pause and choose: continue, save, or discard
- Sessions over 11 seconds are saveable
- Stats with benchmarks (untrained adult → world record 24:37)
- Tutorial on first launch
- Optional Google Calendar sync via the Anthropic API + MCP

## Run it

It's a single static HTML file. Open `index.html` in any modern browser.

```bash
# or serve it
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Stack

- Vanilla HTML/CSS/JS, no build step
- [three.js](https://threejs.org/) (CDN) for the WebGL gradient shader
- Persistent storage via the host environment's `window.storage` API (Claude artifact runtime). Falls back gracefully if unavailable.

## Credits

Liquid gradient shader adapted from Cameron Knight's [Interactive Liquid Gradient](https://codepen.io/cameronknight) on CodePen.

## License

MIT
