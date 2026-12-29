# blenmobo
I making a app call BLENMOBO it is inspire by blender and mobile friendly you can built anything.

BlenMobo v10.5

HOW TO RUN
Unzip, then open index.html in Chrome (or your local server) with internet on.

WATER
1. Select an object and tap Make Water (in the Gravity bar).
2. Tap Make Water again on the water item to get the object back.
3. Water color recolours the selected water, or all water.
4. Fatness slider makes all water thinner or fatter.
5. Export Water saves the current water shape as BlenMobo_Water.glb.

GORE CUTTING
1. Add a UV Sphere, tap Gore Tools > Lumpy.
2. Overlap it with a model, keep it selected, tap Gore Tools > Cut Hole.
3. Drag the sphere away. Smooth edges with Sculpt Mode > Smooth.

LIMITS
Water and cuts are simplified. Exported water is a still shape, not an animation. Projects do not save water.
Cut Hole does not work on bound or ready rigs.
Not tested on a device.

CHANGES
v10.5 Link Ticked makes your own objects a hanging chain. Cloth outline fixed. New icon.
v10.4 Double tap an object: weight, Make Cloth, cloth sizes. Softer fabric; chain falls harder.
v10.3 Cloth that drapes over objects and a swinging chain (Shape & Physics).
v10.2 Shape & Physics: bend, round edges, 3D text, and Wood/Metal/Rubber/Stone/Balloon physics.
v10.1 Tick boxes in Scene Collection choose which objects Join combines.
v10.0 Join button: many parts become one model that keeps each colour, with one texture.
v9.9 Texture PNG blends colours smoothly; GLB uses finer colour steps.
v9.8 Texture PNG is a six-side UV layout with no white gaps; hidden faces are covered.
v9.7 Export adds a UV map and saves a texture PNG for each painted object.
v9.6 Painted colours export as separate materials (no texture). Painting stays on the selected object.
     Export asks whether to match Prisma3D colours.
v9.5 An object painted one solid colour exports that colour on the material.
v9.4 Export turns vertex paint into a texture inside the GLB. Paint and imported models are kept by Save and Undo.
v9.3 Brush circle disappears when you lift your finger.
v9.2 Shapes are built like 3D Shape Sculptor. Less paint lag. Sculpt bar no longer overlaps.
v9.1 Sculpting uses the 3D Shape Sculptor method. Less screen lag.
v9.0 Fixed the startup crash that stopped Sculpt and all Paint modes.
     Simple shapes get more points; paint shows true colours.
v8.9 Dragging the start of a bone no longer breaks off the bone at its end.
v8.8 Pose mode: move and rotate buttons both work.
     Pose/Weights bind automatically. Delete All Bones button.
v8.7 Connected bones stay joined (replaces the v8.6 joint change).
     Smoother outline and sharper screen.
v8.6 Moving a joint no longer changes the bone above it.
     Extrude from a bone head makes a side branch, not a backwards child.
v8.5 Screen resolution restored, sharper water surface.
v8.5 Water Fatness slider and Export Water.
     Water sleeps when still, lighter physics and surface.
     Cutting library preloads, shows "Cutting...", frees old meshes.
Version rule: keep v prefix permanently.
