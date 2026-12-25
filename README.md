# VoxelMo · From a photo to a 3D model

**English** · [简体中文](README.zh-CN.md)

[VoxelMo](https://voxelmo.com/?utm_source=github.com&utm_medium=referral&utm_campaign=voxelmo_guide) is a browser-based 3D studio. Describe an object, upload photos, or bring an STL from Claude 3D Builds. You can rotate the model, check its dimensions, repair gaps and export a file for a slicer or a 3D viewer.

| Front view | New colors from a photo | Original shape resized |
|:---:|:---:|:---:|
| ![Orbit with orange fins](https://voxelmo.com/examples/orbit-front.png) | ![Pink body and green fins](https://voxelmo.com/examples/orbit-color.png) | ![Gray four-inch Orbit](https://voxelmo.com/examples/orbit-4in.png) |
| [Source STL](https://voxelmo.com/examples/orbit.stl) | [Color GLB](examples/orbit-color.glb) | [4-inch GLB](https://voxelmo.com/examples/orbit-4in.glb) |

## Which rocket would you make?

**I like the shape. I just need it to fit.** Open the source STL in **Import & Edit STL**, type `4 inches tall` and choose **Apply**. The original is 100 mm tall. At 101.6 mm, the new rocket looks almost identical. Check the height in your slicer to see the difference.

**I want to try another design.** Save the [front view](https://voxelmo.com/examples/orbit-front.png) and choose **Image to 3D → Single**. Try this prompt.

> Give the rocket a pink body, green fins and a round blue window.

Look at the nose and the band above the fins. Both changed along with the colors. If a part has to fit an existing base, keep the original mesh for that job.

**I only have photos.** How much can a second view tell you? [Compare the two reconstructions](examples/README.md) and see where the extra angle helps.

## Start with words

> A low wooden bookcase with two shelves, 48 inches wide and 28 inches tall, to fit under a window.

[Open the bookcase example](examples/bookcase.glb). The brief leaves out depth. This model is 12 inches deep. Measure the space under your window and add that third dimension before you try your own version.

## Before you export

- **Printing** — Orbit has 13 closed shells. In the layer preview, look at where the fins meet the body. Merging everything can fill openings you meant to keep. [Print preparation](https://voxelmo.com/claude-3d-builds-3d-printing/)
- **Sharing a color preview** — Choose GLB to keep colors and textures. An STL carries the shape. Converting it to GLB alone cannot restore missing colors. [File format guide](https://voxelmo.com/claude-3d-builds-file-formats/)

[Open VoxelMo](https://voxelmo.com/?utm_source=github.com&utm_medium=referral&utm_campaign=voxelmo_guide) · [Model benchmarks](https://voxelmo.com/3d-model-benchmarks/) · [Example credits](examples/README.md#credits)
