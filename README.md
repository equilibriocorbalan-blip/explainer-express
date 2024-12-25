# explainer-express

**Version 0.1.0** | A working starting point rather than a finished product.

A plain explanation of what a face search can and cannot tell you, with a tool built in.

### In this version

- Express server with the face search widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- EJS templates
- Per-route widget choice
- Docker file

### Run

- [ ] `npm install`
- [ ] `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

### Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

You can try a hosted face search without installing anything in this Hugging Face Space: https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
