# 🌌 Lumina Community Gallery

[![The project in numbers](https://chrisdfennell.github.io/img/badges/repo/lumina-gallery.svg)](https://github.com/chrisdfennell/lumina-gallery)

Shared wallpaper presets and scenes for [Lumina Live Wallpaper](https://github.com/chrisdfennell/lumina).
The app's **Gallery** button reads `index.json` from this repo and installs entries in one click.

An entry is either a **preset** (one wallpaper) or a **scene** (a wallpaper plus a look and,
optionally, widgets). Entries are grouped by vibe, and seasonal ones also show up in the app's
"In season" row at the right time of year.

## Share your preset or scene

1. In Lumina, export what you want to share:
   - a preset: click **↗** on a shader/animation/online-source card to export a `.lumina` file;
   - a scene: set up a monitor the way you like it, use **Save this monitor's look…** in the
     Scenes panel, then **Export…** from that scene's menu. The `.lumina` file has the wallpaper
     (`item`), the look (`look`) and the widgets that are on (`widgets`).
2. Fork this repo and add an entry to `index.json`:

```json
{
  "name": "My Scene",
  "author": "your-github-name",
  "description": "One line about it.",
  "category": "cozy",
  "season": "fall",
  "item": { …the "item" object from your .lumina file… },
  "look": { …the "look" object, for a scene… },
  "widgets": { "clock": true }
}
```

3. Render its preview with Lumina and check the index (see below).
4. Open a pull request.

## Fields

| Field | Required | What it is |
|---|---|---|
| `name` | yes | Up to 60 characters. |
| `author` | yes | Your GitHub name. |
| `description` | yes | One plain line about what it looks like (up to 200 characters). |
| `category` | yes | The vibe it's listed under: `cozy`, `tech` (Gaming & tech), `nature`, `space` or `holiday` (Holiday & winter). |
| `item` | yes | The wallpaper, exactly as in your `.lumina` file. |
| `preview` | yes, except visualizer and online-source entries | Added for you when you render previews (see below). |
| `season` | no | Puts it in "In season" for part of the year: `newyear`, `valentines`, `halloween`, `holiday`, `winter`, `spring`, `summer` or `fall`. |
| `look` | no | The look settings from a scene export (brightness, saturation, blur, speed, overlay, grade, vignette, grain and so on). Makes the entry a scene. |
| `widgets` | no | Which widgets to turn on, as `true` flags only: `clock`, `seconds`, `date`, `weather`, `stats`, `graphs`, `nowplaying`, `battery`, `net`, `countdown`. Positions, colors and locations stay the user's own. |
| `credit` | for videos | `{ "name": "<uploader>", "url": "https://www.youtube.com/watch?v=…", "license": "CC BY" }` |

## Previews

Previews are rendered by Lumina, not screenshots or thumbnails, so every card in the gallery looks
like what you'll get. From a Lumina checkout:

```
node scripts/render-previews.js --gallery <path-to-your-clone-of-this-repo>
node scripts/check-gallery.js <path-to-your-clone-of-this-repo>/index.json
```

The first command renders a small WebP into `previews/` for every entry that has no `preview` yet
and fills in its URL. The second checks every entry and prints anything that needs fixing. Commit
both `index.json` and the new file in `previews/`. If your entry renders blank, change its look
(brightness usually helps) rather than adding a picture by hand.

The audio visualizer and online sources get no preview: a still of the visualizer is blank without
music, and one of an online source would re-host someone else's photo. YouTube previews are rendered
from a few seconds of the video, fetched for the render and deleted right after.

## Video loops

YouTube entries are welcome for calm, looping scenery (rain, fire, waves, snow, space), with these
rules:

- **Creative Commons Attribution (CC BY) only.** On the video's page, the description must say
  "Creative Commons Attribution license (reuse allowed)", and embedding must be allowed.
- **Credit the uploader** with a `credit` field: their channel name, the video URL and `"license": "CC BY"`.
- **Never upload video files** to this repo. The entry only links to the video on YouTube.
- Previews of video loops are frames of the credited video and stay under that video's CC BY license (see the entry's `credit`); CC0 covers everything else here.
- No music videos, text overlays, ads or vlogs: scenery only.

## Rules

- **Portable presets only** — built-in shaders/animations (with options), custom GLSL,
  the audio visualizer, online sources, YouTube links, and remote images. Local files won't work.
- Presets containing custom GLSL show users a confirmation prompt before installing — keep your
  shader code readable so reviewers (and users) can see what it does.
- SFW only. PRs with obfuscated code or inappropriate content will be declined.
- `preview` images live in this repo's `previews/` folder and are made by Lumina (see Previews above).

## License

This repo is shared under CC0 (see `LICENSE`). Previews of video loops are frames of the credited video and stay under that video's CC BY license (see the entry's `credit`); CC0 covers everything else here.
