# Nyx Solid — T3 Code theme

A variant of the [Nyx](https://www.t3skins.dev/skins/nyx/skin.json) skin for T3 Code:

- Solid black app sidebar and settings sidebar (no glass/transparency).
- Aurora Sky's starry "nightly" banner at the top of the sidebar ([Aurora Sky](https://www.t3skins.dev/skins/aurora-sky/skin.json)).
- The environment version pill is hidden.
- The banner shows only when Settings → Appearance → Environment identification is not **None**.
  (Custom themes can't tell "Nightly artwork", "Dev artwork" and "Version pill" apart, since T3 Code shows the pill for all three.)

## Install

Copy `nyx-solid.json` into your T3 Code themes folder, then pick **Nyx Solid** in Settings → Appearance.

- Windows: `%USERPROFILE%\.t3\userdata\themes\`
- macOS / Linux: `~/.t3/userdata/themes/`

```sh
curl -fsSL https://raw.githubusercontent.com/chef0111/t3code-nyx-solid/main/nyx-solid.json -o ~/.t3/userdata/themes/nyx-solid.json
```
(The raw URL only works without auth if the repo is public.)
