# Skin Lab

Skin Lab paints Pistol Duels' skins on your gun model before it goes into the game. You see every procedural finish (Case Hardened, Fade, Doppler and the rest) at any pattern seed and wear, a report on your UVs, and your gun in first-person hands playing the deagle's animations.

## Starting it

1. Download Skin Lab.exe from the release page and open it.
2. Windows warns the first time, because the exe isn't signed. If it says "The publisher could not be verified", press Run. If it says "Windows protected your PC", press More info, then Run anyway.
3. The first start downloads about 75 MB. Skin Lab installs itself into your user folder and adds Skin Lab to the Start menu: open it from there after this. Every start checks for an update, so you always paint with the finishes the game has.
4. Roblox Studio must be installed: the window draws its text with Studio's fonts.

A small Skin Lab card shows what it's doing while it starts, then the window opens.

## Your models

- Press UPLOAD MODEL and pick your OBJ, or drag the OBJ onto the window. Skin Lab reads it from where it is, so export it from Blender to the same file again and the window updates by itself a second later.
- Your own texture maps go beside the OBJ, named by material: Slide_color.png, Slide_normal.png, Slide_metalness.png, Slide_roughness.png for a material called Slide (PNG, JPG, TGA or BMP). Maps the OBJ's MTL file names (map_Kd, map_Bump or norm, map_Pm, map_Pr) work too. Give a material all four: skins take your normal, metalness and roughness maps, so with one missing they can't paint it.
- Your models are listed on the left with what the report found. The X removes one from the list (it doesn't delete the file). A model whose file was moved or deleted shows FILE MISSING and the last version Skin Lab read.

## The window

- FINISH, at the bottom, opens every skin by gun: pick one.
- PAINT, on the right: SEED is the pattern seed (1 to 1000; the dice picks one), WEAR how worn it is (0 is factory new), PHASE a Doppler's phase. TAKES SKIN has a switch for each of your materials: switch on the ones a skin paints. It starts with the finish's own (Case Hardened paints the slide alone) when your materials share their names, otherwise with all of them on. In the game the rest stay as your own maps. SCALE resizes your gun, for a model exported in other units.
- REPORT lists what Skin Lab found in your model and its UVs. Red and orange lines are things to fix; grey ones are only worth a look.
- MODEL shows your gun: drag to turn it, right-drag to move it, scroll to zoom. TEXTURE shows the painted texture squares. RIG shows the gun in first-person hands; CLIP plays the next animation.

## Modelling for it

1. Model on top of the reference deagle (Documents\Skin Lab\reference\deagle.obj; the REFERENCE button opens its folder, and GUIDE opens this guide). Use its axes and its size, one unit per stud: the barrel points along +X, the side seen in first person faces -Z, the top is +Y. Skin patterns are laid along these axes, so a gun turned a few degrees smears them.
2. Put your grip where the deagle's is: the hands hold every pistol the way they hold the deagle.
3. A material is a part of the gun a skin paints or leaves bare. Give each object one material (in Roblox a part takes one), and keep the parts a skin paints (slide, frame) in other materials than the parts that stay bare (rubber grip, sights, magazine). Several objects can share a material, and several materials can share one texture set: give them the same colour map. Either way, their UVs mustn't overlap each other.
4. Name the moving parts. An object whose name starts with Bolt rides the slide, Mag the magazine and Hammer the hammer when the gun fires, reloads and is inspected; every other object stays with the frame. The reference deagle's objects are named this way (BoltMain_low, MagazineBase_low).
5. No more than 20,000 triangles per object (Roblox's limit for one mesh).

## The UV spec

Our skins are laid by your gun's 3D shape, not its UV layout, so you don't need a special layout: a clean game UV where every pixel belongs to one spot on the gun. Baked and hand-painted finishes paint straight through the UVs and need the same thing.

1. One UV set only (Roblox has one). Every bake and every paint goes on it.
2. Keep everything inside the 0 to 1 square: no UDIMs, and no face crossing the square's edge (such a face is skipped and stays bare).
3. No overlapping or mirrored islands on parts that take skins. Where two spots share pixels, the side facing first person keeps them, so the back would copy the front and a sticker would show twice. Overlaps are fine on bare parts that look the same on both sides.
4. The same texel density (pixels per stud) on every island of a material. Wear scratches tile over the UV square, so a shrunk island gets bigger scratches. The report warns about islands over twice or under half the usual density.
5. Pack tight and fill as much of the square as you can. A skin is made at a fixed size however much of the square you use, so empty space only costs sharpness.
6. At 1024 x 1024, leave at least 8 px between islands and 4 px to the square's edge. Our skins paint 4 px past every island, which is what keeps bare pixels from blending in on a gun seen from far away. More space than that only costs sharpness.
7. Straighten flat and long islands (slide sides, barrel) and keep them upright and unflipped, with the gun's up as up in UV, so a straight painted line runs along the pixels instead of stepping across them. Each flat side is one island up to its hard edges, so a painter can run a design across it.
8. Cut along hard edges (where the shading breaks), every one you can, so normal bakes come out clean there. Where smooth surface needs a cut, put it inside a hole, underneath, at the back or under the hand. Never cut across smooth surface a player sees, not even to make a side one island: raised detail painted over that cut shows a step. A part that is smooth all the way round, like a grip, is one island with its cut out of sight.
9. Faces nobody sees (inside the grip, under the slide) can get small islands.

## Bakes

1. For each material, at 1024 x 1024: colour (the plain look), normal (OpenGL, +Y up, tangent space; the only kind Roblox reads), and roughness and metalness as separate greyscale images.
2. Bake ambient occlusion too, as its own image in the same UVs, not into the colour map: a skin replaces the colour map, so occlusion baked into it is lost wherever a skin goes. The game darkens dents and grooves under a skin with your AO image (Skin Lab doesn't show that yet). No curvature bake is needed.

## Sending a gun

- Send the source files (the OBJ or FBX and the texture maps), not a Roblox upload: our skin tools only read meshes our group owns, so we upload them ourselves.
- Get the UVs signed off before anyone paints a skin for the gun. Once a skin exists, the UVs can't change.
