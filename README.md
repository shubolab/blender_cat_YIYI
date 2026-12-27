# 一一 · Blender 猫模型

![一一转头、抬起左前爪、摆尾，再回到站姿的循环动画](docs/yiyi-v02e.gif)

一一是只白猫，额头有一小撮橘毛，尾巴带橘色环纹。上面的动图由 Blender 直接渲染，展示了 v02e 自带的转头、抬爪和摆尾动作。

v02e 调整了额头到鼻梁的弧度、眼睑和瞳孔，收顺了脸颊、下颌与颈侧的轮廓。鼻下短线与上唇重新贴合，保留了 [v02d](https://github.com/shubolab/blender_cat_YIYI/tree/8265dfe726fedc1360fe4c8e7c3e8da2eaa06979) 的骨架和动作。

## 选择文件

- [Yiyi_01A_v02e.blend](Yiyi_01A_v02e.blend) 是可编辑的 Blender 源文件，包含短毛、材质、骨架、动作、相机和灯光。使用 Blender 5.3.1 制作并验证。
- [Yiyi_01A_v02e.glb](Yiyi_01A_v02e.glb) 适合在其他软件里预览骨架和动作。保留了顶点色、胡须和耳尖毛，省去了全身短毛和摄影棚。查看器需要支持顶点色 `COLOR_0`。

## 下载与打开

两个模型文件均通过 Git LFS 存储。安装 Git LFS 后运行以下命令。

```sh
git clone https://github.com/shubolab/blender_cat_YIYI.git
cd blender_cat_YIYI
git lfs pull
```

如果模型文件只有一百多字节，请在仓库目录中重新运行 `git lfs pull`。

## 在 Blender 中查看

用 Blender 打开 `Yiyi_01A_v02e.blend`，按 F12 渲染带短毛的斜侧近景。可在场景属性中切换相机。

| 想看的角度 | 相机 |
| --- | --- |
| 平视正脸 | `XIX • Level portrait` |
| 两侧斜脸 | `XX • Right portrait`、`XXI • Left portrait` |
| 正侧面 | `XXII • True profile` |
| 眼鼻与唇线 | `XXIV • Lip and chin` |
| 全身站姿 | `VIII • Standing` |

- **播放动作**　将鼠标移到时间轴上，按空格播放。动画为 24 fps，共 49 帧。第 24 帧可看到一一转头、抬起左前爪，第 49 帧回到起始姿势。
- **微调脸型**　在大纲视图的 04 集合里显示并选中 `YIYI • 01A` 骨架，切换到姿态模式。骨骼集合 `Face • 面部微调` 中有 7 根骨骼，可分别调整左右眉弓、颧颊、胡须垫和下颌。建议从 0.5 毫米的位移开始，按 Alt+G 重置所选骨骼的位置。

模型共 39 根骨骼。现有动作没有给 7 根面部骨骼设置关键帧。下颌用于调整闭嘴时的轮廓，当前版本未制作完整口腔、眨眼或实时表情驱动。
