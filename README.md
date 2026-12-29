![LordLoneWolf — Character FX / Blender Tools](banner.png)

I'm a character FX artist building Blender tools for two parts of my workflow — arranging 3D assets and directing character motion.

## Blender projects

### [AI Asset Studio](https://github.com/LordLoneWolf/ai-asset-studio)

Queue reference images, run TRELLIS.2 locally, and compare the resulting meshes in one Blender scene. The layout uses each object's footprint to space assets of different sizes.

![Six miniature houses arranged in two grids and a single row](https://raw.githubusercontent.com/LordLoneWolf/ai-asset-studio/main/layout-demo.gif)

*Layout demonstration with six original Blender models. The buildings were modeled for this example.*

[Get the Windows alpha](https://github.com/LordLoneWolf/ai-asset-studio/releases/tag/v0.4.0-alpha.1) · [Browse starter issues](https://github.com/LordLoneWolf/ai-asset-studio/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22good%20first%20issue%22)

### [Kimodo Blender Bridge](https://github.com/LordLoneWolf/kimodo-blender-bridge)

Sketch a route, set timing and pose targets, then bring motion from a local NVIDIA Kimodo installation into Blender as BVH. I'm particularly interested in feedback on foot contact during turns and how motion transfers between rigs.

[Get Bridge and Path Director](https://github.com/LordLoneWolf/kimodo-blender-bridge/releases/tag/v0.5.0-alpha.1) · [Report a motion issue](https://github.com/LordLoneWolf/kimodo-blender-bridge/issues)

## Contribute without a GPU

The [AI Asset Studio queue and layout tests](https://github.com/LordLoneWolf/ai-asset-studio/blob/main/test_studio.py) run with standard Python. Try them from the repository root with `python -m unittest -v test_studio`. The [contributor guide](https://github.com/LordLoneWolf/ai-asset-studio/blob/main/CONTRIBUTING.md) explains how to reproduce bugs and test a change.

Both projects are independent public alphas. Models and their runtimes are installed separately.
