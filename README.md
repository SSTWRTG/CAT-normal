# Wisp · 普通版
**CAT-normal** · 可编辑的像素动画源项目

Wisp 是 **SST_WRTG** 创作的一只安静坐着的小黑猫。它的名字来自 WRTG 的一句暗号：When Roads Turn Grey。它会呼吸、眨眼，尾尖偶尔摆一下；黑色余烬从身体边缘脱离，再逐格消失。适合导出成表情、贴图或游戏素材。

<p><img src="assets/Wisp_Base_Front_Pose.png" width="220" alt="Wisp 正面透明底稿"></p>

**9.6 秒循环 · 25 帧/秒 · 376 × 424 · 透明 PNG 序列**

## S1 底稿更新

S1 只校正母稿边缘的异常青绿色，保留紫灰光影、猫的轮廓和透明度。呼吸、眨眼、尾巴、粒子轨迹与 9.6 秒时序沿用原版。默认构建直接使用新的 S1 底稿，旧底稿仅保留在 Git 历史中，不是新版生成输入。

**与综合版同步**：这份 S1 透明母稿和待机渲染脚本与 [当前综合版源码](https://github.com/SSTWRTG/Wisp-Combined/tree/8bc14473a1ad88b4e942c918eca3d864ea024cb5) 中的对应文件逐字节一致。重建的 240 张透明帧也逐帧匹配综合版的待机基准。普通版保留原尺寸、呼吸、眨眼、尾尖和粒子，不包含网页房间或其他动作。

[原尺寸无损待机预览](assets/Wisp_S1_Preview.png) · [文件校验值](SHA256SUMS.txt)

## 快速开始

在 Python 3 环境里，下载仓库后进入项目根目录：

```bash
python -m pip install -r requirements.txt
python render_wisp.py --output new_frames
```

`new_frames/` 会生成 240 张透明帧。剪辑软件中按 25 帧/秒导入即可循环。想要蓝灰底，导出时加 `--background slate`。输出目录已被 Git 忽略，不会混进源码。

## 从哪里改

| 想改什么 | 从这里开始 |
| --- | --- |
| 外形和配色 | [透明底稿](assets/Wisp_Base_Front_Pose.png)，保持尺寸和画布位置 |
| 呼吸和身体节奏 | [动画脚本](render_wisp.py) 里的 `deform()`，调整分段姿势和停留点 |
| 眨眼、尾尖和余烬 | 同一脚本的 `blinker()`、`tail()`、`frame()` |
| 安装依赖 | [requirements.txt](requirements.txt)，包含 Pillow、NumPy 和 SciPy |

放大时用最近邻缩放。先把修改版导出到新目录，再对比透明边缘、着地位置和循环接缝。S1 已重新导出核对：透明底与蓝灰底各 240 帧，只有批准的边缘色修正和对应的粒子取色发生变化。

要找轻呼吸的工作宠物动作表？去 [CAT-work-pet](https://github.com/SSTWRTG/CAT-work-pet)。

## 许可

- 本仓库的自有代码、配置与说明采用 [MIT](LICENSE)。第三方软件与依赖仍适用各自的许可证。
- Wisp 原创普通版动画底稿和衍生的原创 Wisp 动画采用 [CC BY 4.0](LICENSE-ASSETS.md)。使用或再发布时，请保留署名和来源，并注明你的改动。
