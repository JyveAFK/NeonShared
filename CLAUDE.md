# NeonShared: notes for Claude

- Read [CODEMAP.md](CODEMAP.md) first, then the part of [neon_shared/CODEMAP.md](neon_shared/CODEMAP.md) you need. Open only the scripts it points to.
- This repository is public: nothing from the private NeonPizza comes here.
- [BubbleCity](https://github.com/JyveAFK/BubbleCity), [NeonVehicles](https://github.com/JyveAFK/NeonVehicles) and the games hold fixed copies of `neon_shared/` and `addons/model_override/`. So everything of ours stays
  inside `neon_shared/`, which names only itself and the addons: check with `godot --headless --path . -s neon_shared/tools/check_layers.gd`. Only what both the city and the vehicles need belongs here.
- `addons/model_override/` is an untouched copy of [ModelOverride](https://github.com/JyveAFK/ModelOverride), in its own code style. Change it there.
- Code style: datatype prefixes (flt, int, bol, vc3...) plus explicit types, e.g. `var intHealth: int = 100`; never `:=`.
- No shadowed names (Jyve): a parameter or local variable never has the same name as a class member, a function or anything else that sets off Godot's `SHADOWED_*` warnings.
- No GDScript warnings of any kind (Jyve, 2026-12-30). Before opening a PR, run `godot --headless --path . -s neon_shared/tools/check_warnings.gd`: it must end in "ALL GOOD".
  Fix the cause; use `@warning_ignore("...")` only on a single line that means it. Never turn a warning off in the project settings.
- Never build a feature or a change until Jyve says to. Then test it in Godot yourself.
- Changes go in as PRs; Jyve approves before merging. Several PRs in different repositories: say the merge order first.
- A PR that adds, moves, renames or repurposes a script must update neon_shared/CODEMAP.md in the same PR, and CODEMAP.md if it names that script.
