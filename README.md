<div align="center">

# CHRONO / 03 BIO

![CHRONO / 03 BIO — Antarikfox Design Lab promotional banner](docs/design-lab-banner.svg)

### A little mecha. A little nature. Always on time.

**Home Assistant dashboard clock · by Antarikfox**

[![HACS Default](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/hacs/default/blob/master/plugin)
[![Latest release](https://img.shields.io/github/v/release/Antarikfox/antarikfox-chrono-bio-clock?label=release&color=ef9c46)](https://github.com/Antarikfox/antarikfox-chrono-bio-clock/releases/latest)
[![GitHub stars](https://img.shields.io/github/stars/Antarikfox/antarikfox-chrono-bio-clock?style=flat&color=efb34d)](https://github.com/Antarikfox/antarikfox-chrono-bio-clock/stargazers)
[![Release asset downloads](https://img.shields.io/github/downloads/Antarikfox/antarikfox-chrono-bio-clock/total?label=release%20downloads&color=29a8ac)](https://github.com/Antarikfox/antarikfox-chrono-bio-clock/releases)

[![Open in HACS via My Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Antarikfox&repository=antarikfox-chrono-bio-clock&category=plugin)

<sub>Download counts refer to GitHub release assets, not unique HACS installs.</sub>
![Home Assistant](https://img.shields.io/badge/Home_Assistant-custom_card-41bdf5?style=flat-square)
![Languages](https://img.shields.io/badge/languages-EN%20%2F%20RU-dae2e7?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-73a75b?style=flat-square)

[English](README.md) · [Русский](README.ru.md) · [Live preview](docs/preview.html)

![CHRONO BIO clock with white armor, frosted electronics, speakers, optical lenses and moss](docs/preview.png)

</div>

A custom clock card with white mecha armor, warm amber digits and pockets of preserved moss. Frosted panels reveal circuit boards; speakers, lenses and a guarded toggle complete the instrument.

The time and date are live. The case illustration is static. The digits use a purpose-built SVG segment grid with consistent thickness, clean gaps and a shared rightward slant, so they stay crisp at different dashboard sizes.

## CHRONO / 03 BIO in motion

![CHRONO / 03 BIO animated design tour](docs/design-lab-tour.svg)

*12-second animated design tour, using a stylized illustration, not the actual interface. Not a recording of live card behavior.* [Open the animation](docs/design-lab-tour.svg) if the embedded preview is static.

## Features

- Hours, minutes and optional seconds; configurable IANA time zone.
- English and Russian interface, including the visual card editor.
- Automatic language selection from your Home Assistant profile.
- Date locale can be set separately from the interface language.
- Brightness controls and manual or scheduled night dimming.
- Entity dropdown for the red toggle; optional dashboard navigation.
- Transparent outside silhouette; artwork embedded in a single JavaScript file.
- No external fonts, CDNs, runtime dependencies or network requests by the card.

## Install through HACS

1. Open **HACS** in Home Assistant and **search for CHRONO / 03 BIO in HACS**.
2. Open **CHRONO / 03 BIO Clock — by Antarikfox** from the default catalog and select **Download**.
3. Refresh your Home Assistant dashboard. If HACS has not registered the resource automatically, add it as a **JavaScript module**:

   ```text
   /hacsfiles/antarikfox-chrono-bio-clock/antarikfox-chrono-bio-clock.js
   ```

4. Add a **Manual** card using the configuration below. Do not register both the HACS resource and the manually installed `/local` resource.

### Fallback: add as a custom repository

If the clock does not appear in HACS search, you can still install it as a custom repository:

1. In HACS, open **⋮ → Custom repositories**.
2. Paste `https://github.com/Antarikfox/antarikfox-chrono-bio-clock` and select **Dashboard** (called **Lovelace** in some versions).
3. Find **CHRONO / 03 BIO Clock — by Antarikfox**, download it, and refresh your browser.

The custom-repository method is a fallback; use normal HACS search whenever possible.

## Manual installation

Download `antarikfox-chrono-bio-clock.js` from the release or `dist/` directory. Copy it to `/config/www/`, then add this **JavaScript module** resource:

```text
/local/antarikfox-chrono-bio-clock.js?v=1.2.0
```

If you have just created the `www` directory, restart Home Assistant. Refresh the dashboard after adding the resource. If your downloaded file ends in `.js.txt`, remove only `.txt`.

## Add the card

```yaml
type: custom:antarikfox-chrono-bio-clock
timezone: Europe/Moscow
language: auto
show_seconds: true
auto_night: true
night_start: 23
night_end: 7
```

Open the visual editor to change these settings and select the entity for the red toggle.

| Option | Default | Description |
|---|---|---|
| `timezone` | `Europe/Moscow` | IANA time zone, for example `Europe/London` or `America/New_York`. |
| `language` | `auto` | `auto`, `en` or `ru`. Automatic mode follows HA's interface language; other languages fall back to English. |
| `locale` | Based on language | Optional date locale, for example `en-GB` or `ru-RU`. |
| `show_seconds` | `true` | Show the smaller seconds display. |
| `auto_night` | `false` | Dim live displays during the configured interval. |
| `night_start` | `23` | Start hour, integer from 0 to 23, inclusive. |
| `night_end` | `7` | End hour, integer from 0 to 23, exclusive. Equal start/end disables the scheduled interval. |
| `alarm_entity` | Unset | Open this entity's native HA more-info dialog using the red toggle. No service is called. |
| `navigation_path` | Unset | Same-site path opened by the lower-right red LED, for example `/lovelace/0`. |

## Physical-style controls

| Control | Action |
|---|---|
| Left rotary knob | Decrease live-display brightness. |
| Right rotary knob | Increase live-display brightness. |
| Red guarded toggle | Toggle manual night mode, or open `alarm_entity` if configured. |
| Red LED immediately left of the time screen | Open brightness and night-mode settings. |
| Lower-right red LED near the signature plaque | Navigate to `navigation_path`, if configured. |

Manual brightness and manual night mode reset when the page reloads. The automatic schedule remains in the card configuration. Manual night mode and scheduled night mode are combined: either can keep the displays dimmed. Dimming affects the live displays; the illustration's decorative LEDs remain part of the artwork.

The clock uses the viewing device's system time, converted to the configured time zone. Keep that device's clock synchronized. The card does not create an alarm or play audio. The illustrated speakers and optics do not access a camera or microphone.

## Preview and development

Download `docs/preview.html` and open it in a browser. It is self-contained and includes an English/Russian switch. GitHub displays HTML source rather than running this preview inline.

No dependencies need to be installed for the build or unit checks. With Node.js 22 or newer:

```bash
npm run check
npm run build
```

The source template and original artwork live in `src/`. The build embeds the artwork in `dist/antarikfox-chrono-bio-clock.js` and regenerates the standalone preview. Commit the built files together with source changes.

Validation covers local-time/date rollover, overnight dimming, language selection, brightness bounds, seconds visibility, configuration validation, SVG geometry and timer cleanup. The digit geometry was also inspected with an SVG render. Live Home Assistant installation testing is still pending.

## Troubleshooting

| Symptom | Check |
|---|---|
| Custom element does not exist | Check the resource path, module type and browser cache; register only one copy. |
| Old appearance after update | Refresh the page and change the manual resource version query. |
| Wrong time | Check the viewing device's clock and `timezone`. |
| Text or controls too small | Give the card more columns or a full-width section. |
| Date language differs from UI | Check `locale`; it deliberately overrides the date language. |

## License and credits

MIT. Code and artwork package by **Antarikfox**. Artwork created with AI assistance; live digit geometry and card behavior are implemented in code. This is an independent community project, not an official Home Assistant product.

## Antarikfox Design Lab 🦊

Independent Home Assistant community projects by Antarikfox. All four repositories are listed in the default HACS catalog.

| Project | What it does |
| --- | --- |
| [Antarikfox Studio](https://github.com/Antarikfox/Antarikfox-HA-card-Studio) | Visual dashboard and glass card designer |
| [OBSIDIAN-6](https://github.com/Antarikfox/obsidian-6-card) | Six-tube biomechanical Nixie clock |
| **CHRONO / 03 BIO (this project)** | Mecha clock with amber digits and moss |
| [TITAN HATCH](https://github.com/Antarikfox/titan-climate-card) | Climate telemetry and 24-hour graphs |

[Explore Antarikfox on GitHub](https://github.com/Antarikfox) · [HACS default catalog](https://github.com/hacs/default/blob/master/plugin)
