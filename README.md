# EPSU Gang 🎮🏠 (notes for the next AI)

My dorm and campus as a game level: modeled in **Blender 5.3.1**, walked in **Godot 4.8** (Windows). Project root: `D:\Projects\EPSUG`.

## How to help me 🤝
- Funny, simple English with emojis. **One step at a time**
- Follow my `rules.txt` (full files, full paths, max 20 lines per reply, you only give choices)
- Give full paste-and-run Python scripts. I don't edit code by hand
- Scripts copy needed info to the clipboard; long jobs show progress

## Files 📁
- `Models/test.blend`: original dorm room, edit this one
- `Models/baked/`: baked textures and the OLD `room.glb` (has room bugs)
- `Models/Compounds/Dormitory.blend`: compound 1 block model
- `Models/Compounds/BuildCompound1.py`: builds compound 1 from my screenshots and measurements
- `game/`: Godot project (Compatibility renderer); `node_3d.tscn` is a scene, `room.glb` the room model
- `textures/`: plain PNGs
- `Godot/`: Godot program files
- `README.md`: this handover

## Built ✅
- Dorm room with baked light, looks very good in Godot
- Compound 1 blocks: MyDorm, NextDorm, FrontBuilding, RingBuilding (courtyard), BlueBuilding, RedHouse
- Rough shapes: BigHall, HallAnnex, RedHouseSouth, GreyHouse, sheds, roads, court
- Ground has holes for roads and court, so no zebra stripes 🦓
- Trees removed

## Heights 📏
- Dorms, FrontBuilding, BlueBuilding, RedHouse: 26.5 m (ground + 4, 5.3 m each)
- RingBuilding: 13.25 m; the others are guesses

## Working paths 🛠️
- Blender Text Editor → paste `BuildCompound1.py` → Run; it replaces only the `Compound1` collection
- Google Maps "measure distance" screenshots give much better shapes than the tilted satellite photo

## Observed problems 🐛
- Tilted satellite photo shifts tall roofs, so eyeballed positions are a few meters off
- NextDorm to BlueBuilding is 24.4 m in the model, measured 39.16 m
- Some corners of BigHall, HallAnnex and RedHouse hang past the ground edge
- 26.5 m may be too tall: the room model has 3 m walls (3.3 m floors would give 16.5 m)
- Old fixes: pink textures → File → External Data → Find Missing Files
- Old fixes: black 4096 bake → `scene.cycles.use_auto_tile = False`
- Old fixes: overlapping room UVs → own UV packing, one piece per face

## Left to do 🗺️
- Check the newest compound script result in Blender and save
- Fix the 15 m gap and the ground edge
- Add compound 2
- Detail the buildings from my photos of different angles
- Bring the compound into Godot (indoors baked, outdoors sun and sky)
- Later: more lighting versions (morning, noon, evening, night)