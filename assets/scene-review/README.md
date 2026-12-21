# Teratai · Handheld lotus

![Three.js preview](preview.jpg)

Original Blender source and a self-contained glTF 2.0 binary for review. The app is unchanged.

- [Teratai.blend](Teratai.blend) — editable in Blender 5.3.1. Z up.
- [Teratai.glb](Teratai.glb) — Three.js, Y up, 1,124 triangles. No sidecar textures.
- Host reference: `js/world/avatar.js` on f8baf842.

Local chest anchor. Leave the action timing and release animation on the parent.

Verified by reopening the source and loading the export with Three.js GLTFLoader r160 offline.
The image is from that loader, not an app screenshot. No deployment or in-app performance claim.
