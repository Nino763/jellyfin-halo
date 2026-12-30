<img src="logo.png" width="96" alt="Halo logo">

# Halo for Jellyfin

A cinematic theme for Jellyfin Web 12.x, with large artwork, frosted glass, full-screen detail pages and a floating bar on phones. Pure CSS, with no external fonts or images.

![Theme preview](preview.png)

*Titles and artwork are fictional. The home page is shown with the optional Media Bar plugin.*

## Installation

1. Open **Dashboard > Branding > Custom CSS code**.
2. Paste this line at the very top:

   ```css
   @import url('https://cdn.jsdelivr.net/gh/Nino763/jellyfin-seance@main/halo.css');
   ```

3. Save, then reload the page.

Recommended settings on each device, under **Settings > Display**:

| Setting | Value |
| --- | --- |
| Theme | Dark |
| Backdrops | On |
| Details Banner | On |

## Customization

Variables can be overridden below the `@import` line, without editing the file:

```css
:root {
    --s-accent: #ffb000;
    --s-blur: 0px;
}
```

| Variable | Purpose | Default |
| --- | --- | --- |
| `--s-accent` | Buttons, progress bars, active tab | `#fff` |
| `--s-checkbox` | Checkboxes | accent color |
| `--s-blur` | Frosted glass strength (`0px` for slow devices) | `28px` |
| `--s-hero` | Image height at the top of the home page, without Media Bar | `46vh` |
| `--s-episodes` | Episodes as a scrolling row (`nowrap`) or a grid (`wrap`) | `nowrap` |
| `--s-card-titles` | Titles below posters (`none` to hide them) | `block` |
| `--s-resume-order` | "Continue Watching" first (`-1`) or Jellyfin's own order (`0`) | `-1` |

The full list is at the top of `halo.css`.

## Compatibility

- Tested with the Jellyfin Web 12.4 interface in Chromium and WebKit.
- Supports the Media Bar plugin 3.x.
- Applies to browsers and to apps that use the web interface.
- Has no effect on native apps (Swiftfin, Android TV, Roku) or on the admin dashboard.

## Updates

`seance.css` is the former name of this theme. It still works but no longer receives updates.

New versions are delivered automatically through jsDelivr and can take a few hours to appear.

---

Independent project, not affiliated with Jellyfin or Media Bar.
