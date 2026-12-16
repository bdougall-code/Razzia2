# Custom Branding

Optional, lives in `config/branding/`, see [Configuration](configuration.md).

You can fully rebrand the app **without touching the code** by dropping files into a `config/branding/` folder. If it is absent, the default look is used.

Create `config/branding/theme.json`:

```json
{
  "appName": "My Quiz",
  "colors": {
    "primary": "#ff9900",
    "secondary": "#1a140b",
    "correct": "#22c55e"
  },
  "answerColors": ["#e69f00", "#56b4e9", "#3dbfa0", "#cc79a7"],
  "font": {
    "family": "Rubik",
    "url": "https://fonts.googleapis.com/css2?family=Rubik:wght@300..900&display=swap"
  },
  "logo": "/branding/logo.svg",
  "favicon": "/branding/favicon.svg",
  "background": "/branding/background.png"
}
```

All fields are optional: anything you omit keeps its default value.

- `appName`: app name + browser tab title
- `colors`: CSS color tokens (at least `primary` and `secondary`). `correct` sets the color used for correct answers (checkmarks, estimation range and answer)
- `answerColors`: up to 4 answer-button colors
- `font`: a font family + an optional stylesheet URL (e.g. Google Fonts)
- `logo` / `favicon` / `background`: drop the files in `config/branding/` and reference them here
## Railway Deploys (persistent config volume)

Railway keeps `/app/config` between deploys. That means existing files in the volume can override newer defaults shipped in the image.

- Default behavior (`SYNC_MODE=merge`): only missing files are copied from `/app/default-config` to `/app/config`
- One-time reset behavior (`SYNC_MODE=overwrite`): matching files in `/app/config/branding` and `/app/config/quizz` are replaced from `/app/default-config`

If live branding or quiz files are stale:

1. In Railway service variables, set `SYNC_MODE=overwrite`
2. Deploy once
3. Remove `SYNC_MODE` (or set back to `merge`) for normal runtime behavior



You can verify mode in Railway logs: the socket service prints lines such as `[config-sync] mode=overwrite` and `[config-sync] upserted /app/config/branding/theme.json` during startup.
