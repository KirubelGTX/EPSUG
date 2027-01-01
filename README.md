# EPSU Gang 🎮🏠 (notes for the next AI)

My dorm as a game level: modeled in **Blender 5.3.1**, walked in **Godot 4.8** (Windows). Project root: `D:\Projects\EPSUG`.

## How to help me 🤝
- Funny, simple English with emojis. **One step at a time**
- Give full paste-and-run Python scripts. I don't edit code by hand
- To get info, the script copies it to the clipboard, so I only press `Ctrl + V`
- Long jobs need a visible progress bar or status, or I close Blender 😁

## Folders 📁
- `.uv/` unknown, not checked yet
- `Godot/` Godot exe files and `_sc_` (self-contained mode)
- `Models/` `test.blend` (**original, edit this one**), `test_bake.blend` and `test_fix_room.blend` (script copies), `baked/`
- `Game/` Godot project, **Compatibility** renderer, scene `dorm.tscn` (if saved)
- `textures/` plain PNGs

`Models/baked/` on 1 Jan 2027: beds.png, details.png, furniture.png, room.png, room.glb.

⚠️ **This `room.glb` (2:25 PM, 10.8 MB) is the OLD one with the room bugs.** The fixed room is `room_v2.glb`, which is not in `baked/` now. A copy should be in `Game/`. Keep it!

## Problems and fixes 🐛
1. **Pink textures** (files moved): File → External Data → Find Missing Files. Renamed `wall.jpg` to PNG by "Save as" in Paint.
2. **Godot light bake was ugly:** bake in Blender (Cycles, Combined, 128 samples), export unlit `.glb`.
3. **Progress bar fills once per object** (130 objects). CPU bake took about 1.5 to 2 hours.
4. **White block above the bunk, floor tiles on the window wall:** Smart UV Project made room pieces overlap in `room.png`. Fix: own UV packing, one piece per face.
5. **Room re-bake was fully black:** at 4096 px Cycles failed to open its temp tile file. Fix: `scene.cycles.use_auto_tile = False`. Errors show in Window → Toggle System Console.

## Scripts 🤖
- `bake_room.py`: bakes all 4 groups (room, furniture, details, beds) at 2048. It still has the overlap bug for the room.
- `fix_room.py` (final version): run from `test.blend`, re-bakes only the room (7 objects) at 4096, reuses the other groups from `baked/room.glb`, writes `room_hd.png` and `room_v2.glb`. No progress bar, only status text.
- Keep `baked/room.glb`: `fix_room.py` needs it.

## Result ✅
The fixed room looks great in Godot.

## Later ideas 🗺️
- More lighting versions (morning, noon, evening, cloudy, night on/off) after the room details are finished
- Faster bake script
- Campus: bake indoors, use Godot sun and sky outdoors; start with one famous landmark
- `Models/` subfolders: dorm, buildings, trees, roads
