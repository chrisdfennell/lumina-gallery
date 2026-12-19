## Preset or scene submission

**Name:**
**What it looks like:** <!-- one sentence -->
**Category / season:** <!-- e.g. cozy / fall, or nature / none -->

## Checklist

- [ ] Added my entries to `index.json` (valid JSON — check with a linter)
- [ ] `item` (and `look` / `widgets` for a scene) came from a real `.lumina` export (or matches the format exactly)
- [ ] `category` is one of `cozy`, `tech`, `nature`, `space`, `holiday`; `season` (if any) is one of `newyear`, `valentines`, `halloween`, `holiday`, `winter`, `spring`, `summer`, `fall`
- [ ] Portable content only — no local file paths
- [ ] SFW, and any `shaderCode` is readable (no obfuscation)
- [ ] Preview rendered by Lumina (`node scripts/render-previews.js --gallery <this repo>`), and the new file in `previews/` is committed (not needed for visualizer or online-source entries)
- [ ] `node scripts/check-gallery.js <this repo>/index.json` (from a Lumina checkout) prints no problems

### Video loops only

- [ ] The YouTube page shows "Creative Commons Attribution license (reuse allowed)" and embedding is allowed
- [ ] `credit` names the uploader, links the video and says `"license": "CC BY"`
- [ ] Scenery only (no music, text overlays or ads), and no video file is added to this repo
- [ ] I understand: Previews of video loops are frames of the credited video and stay under that video's CC BY license (see the entry's `credit`); CC0 covers everything else here.
