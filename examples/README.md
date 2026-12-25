# How deep is a rocket seen from the front?

[Back to VoxelMo](../README.md) · [简体中文](README.zh-CN.md)

A circular base and a shallow oval can look identical from the front. A side view gives the model another outline to work with.

| [Front](https://voxelmo.com/examples/orbit-front.png) | [Right](https://voxelmo.com/examples/side.png) |
|:---:|:---:|
| ![Front input](https://voxelmo.com/examples/orbit-front.png) | ![Right input](https://voxelmo.com/examples/side.png) |

Open the two GLBs below in a viewer and turn each rocket a quarter turn. Look at the base first, then the curve of the body.

| Input | Depth at 100 mm tall | Difference from original |
|---|---:|---:|
| [Original STL](https://voxelmo.com/examples/orbit.stl) | 63.946 mm | — |
| [Front only](single.glb) | 54.538 mm | 9.408 mm |
| [Front and right](multi.glb) | 61.369 mm | 2.577 mm |

The second photo brought the depth closer, but the body looks boxier. A close measurement can still hide a different silhouette.

To repeat the comparison in [VoxelMo](https://voxelmo.com/?utm_source=github.com&utm_medium=referral&utm_campaign=voxelmo_guide), choose **Image to 3D → Hull**. Use **Single** with the front, then **Multi** with both images. Leave the instructions blank. Compare at the same height. Generating new models uses credits. You can inspect the included files without running a generation.

[Full comparison](https://voxelmo.com/3d-model-benchmarks/) · [How the models were measured](https://voxelmo.com/methodology/)

## Credits

[Bookcase and colored Orbit](https://voxelmo.com/) and [single-view and two-view results](https://voxelmo.com/3d-model-benchmarks/) by VoxelMo. Included files are unchanged. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Library credits](https://voxelmo.com/model-licenses/LICENSE.txt)
