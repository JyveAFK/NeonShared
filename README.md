# NeonShared

What [BubbleCity](https://github.com/JyveAFK/BubbleCity) (a city) and [NeonVehicles](https://github.com/JyveAFK/NeonVehicles) (vehicles) both use, for Godot 4.8: paint and stripe shaders, the input
actions, the lighter picture for web and phones, small mesh helpers, and the checks every project runs. There is nothing to play here.

- `neon_shared/`: all of it. What each file does: [neon_shared/CODEMAP.md](neon_shared/CODEMAP.md).
- `addons/model_override/`: [ModelOverride](https://github.com/JyveAFK/ModelOverride), for using models of your own.

## Using it in a project

Projects hold a fixed copy of both folders, at the same paths, and take a newer one when they choose to. `parts.cfg` at the top of the project lists the copies:

```
[neon_shared]

repo="https://github.com/JyveAFK/NeonShared"
commit=""
checksum=""
folders=["neon_shared", "addons/model_override"]
```

Copy the two folders in by hand the first time, then let the tool fill in the rest and bring in new versions (it needs git):

```
godot --headless --path . -s neon_shared/tools/parts.gd -- --update=neon_shared
```

Without `-- --update=...` it only checks that nobody changed a copy.
