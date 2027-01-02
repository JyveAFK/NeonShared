# NeonShared code map

A one-page guide to where things are. What each script does is in [neon_shared/CODEMAP.md](neon_shared/CODEMAP.md), which goes along with the folder into the projects that use it.
The rules are in [CLAUDE.md](CLAUDE.md).
**Keep both current:** a PR that adds, moves, renames or repurposes a script updates them.

## How it fits together

- There is nothing to play here: this is what the city ([BubbleCity](https://github.com/JyveAFK/BubbleCity)) and the vehicles ([NeonVehicles](https://github.com/JyveAFK/NeonVehicles)) both need, so that neither has to name the other.
- `neon_shared/` names only itself and the addons. What it needs from a project it asks for: `StartUp` runs the script set as `game/start_up` in the project settings, `Rider` and `ViewOptions` are extended.
- `addons/model_override/`: an untouched copy of [ModelOverride](https://github.com/JyveAFK/ModelOverride), which has a code map of its own.
- Projects hold fixed copies of both folders. How to add them and take a newer version: [README.md](README.md). A change here reaches a project only when that project updates its copy.

## Where to start for common jobs

- How a car is painted and lit: `neon_shared/car_look.gd`, `traffic.gdshader`. A faction's stripes: `car_stripes.gd` with `car_stripes.gdshaderinc` (change both together).
- How hard crashes are, or another Crashes choice: `neon_shared/hits/`.
- The lighter picture on the web and phones: `neon_shared/light_quality.tres`. Too many shaders there, or a new effect: `web_looks.gd`, `effects_web.gdshader`.
- Colours too dark or harsh on the web: `neon_shared/colour.gdshaderinc`.
- A key or pad button: `neon_shared/city_controls.gd`. Its name on a touch screen: `view_options.gd`. The look of the menus: `ui.gd`.
- What a kind of flying craft is for, or a new kind: `neon_shared/flyer_roles.gd`.
- Models of your own: [neon_shared/docs/OWN_MODELS.md](neon_shared/docs/OWN_MODELS.md).
- The checks to run before a PR, and updating fixed copies: `neon_shared/tools/`. Another part with a folder of its own: `DIC_FOLDERS` in `check_layers.gd`.
