# 从正面看，能猜出火箭的深度吗？

[返回 VoxelMo](../README.zh-CN.md) · [English](README.md)

正面看过去，圆形底座和扁椭圆底座可能一样宽。转到侧面，两者的差别就很明显了。

| [正视图](https://voxelmo.com/examples/orbit-front.png) | [右视图](https://voxelmo.com/examples/side.png) |
|:---:|:---:|
| ![正面输入](https://voxelmo.com/examples/orbit-front.png) | ![侧面输入](https://voxelmo.com/examples/side.png) |

打开下面两份 GLB，把火箭转过 90 度。先看底座，再看箭身的弧线。

| 输入 | 高度统一为 100 毫米时的深度 | 与原件相差 |
|---|---:|---:|
| [原始 STL](https://voxelmo.com/examples/orbit.stl) | 63.946 毫米 | — |
| [只有正面](single.glb) | 54.538 毫米 | 9.408 毫米 |
| [正面和右侧](multi.glb) | 61.369 毫米 | 2.577 毫米 |

多一张侧面照，深度更接近原件，箭身却显得更方了。除了量尺寸，也要转动模型看看轮廓。

想在 [VoxelMo](https://voxelmo.com/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=voxelmo_guide) 里重做这组对比，可以选择图片生成的 Hull 模式。先只上传正面照，再用多图模式上传正面和右侧两张照片。两次都留空文字说明，最后统一高度再比较。重新生成会消耗积分，直接查看这里的文件无需生成。

[完整对比](https://voxelmo.com/zh/3d-model-benchmarks/) · [测量方法](https://voxelmo.com/zh/methodology/)

## 示例署名

[书架和彩色火箭](https://voxelmo.com/zh/)以及[单图和双图生成结果](https://voxelmo.com/zh/3d-model-benchmarks/)由 VoxelMo 提供。仓库内的示例文件未经修改，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。[模型库署名](https://voxelmo.com/model-licenses/LICENSE.txt)
