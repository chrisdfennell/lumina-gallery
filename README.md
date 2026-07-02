# 🌌 Lumina Community Gallery

Shared wallpaper presets for [Lumina Live Wallpaper](https://github.com/chrisdfennell/lumina).
The app's **Gallery** button reads `index.json` from this repo and installs entries in one click.

## Share your preset

1. In Lumina, click **↗** on a shader/animation/online-source card to export a `.lumina` file.
2. Fork this repo and add an entry to `index.json`:

```json
{
  "name": "My Preset",
  "author": "your-github-name",
  "description": "One line about it.",
  "preview": "https://…/screenshot.jpg  (optional)",
  "item": { …the \"item\" object from your .lumina file… }
}
```

3. Open a pull request.

## Rules

- **Portable presets only** — built-in shaders/animations (with options), custom GLSL,
  the audio visualizer, online sources, YouTube links, and remote images. Local files won't work.
- Presets containing custom GLSL show users a confirmation prompt before installing — keep your
  shader code readable so reviewers (and users) can see what it does.
- SFW only. PRs with obfuscated code or inappropriate content will be declined.
- `preview` images must be `https://` URLs (GitHub raw links to images in your fork's `previews/` folder work well).
