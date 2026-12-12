# CAT (normal) · 普通版灵魂小猫

这就是带像素余烬的普通版。小猫会呼吸、眨眼，黑色粒子从身上脱离后逐格消失。它是独立动画，不是轻呼吸的工作宠物版。

| 想做什么 | 找哪份文件 |
| --- | --- |
| 改颜色、外形或眼睛 | `Base_Front_Pose.png`：可编辑的透明底稿 |
| 改呼吸、眨眼、尾巴或余烬 | `render_spirit_cat.py`：动画脚本 |
| 把动画重新导出 | `requirements.txt`：脚本用到的三个 Python 软件包 |

## 想导出时

克隆仓库或下载整个仓库后，文件已经按下面放好；如果你单独下载，请保持这个结构：

```text
CAT-normal/
├── render_spirit_cat.py
├── requirements.txt
└── assets/
    └── Base_Front_Pose.png
```

装好 Python 3 后，在这个目录运行：

```bash
python -m pip install -r requirements.txt
python render_spirit_cat.py --output new_frames
```

会得到 240 张 376 × 424 的透明 PNG。导入剪辑软件时选 25 帧/秒，整段正好 9.6 秒，可循环播放。需要蓝灰背景就在第二条命令后加 `--background slate`。修改前请先复制一份底稿；放大像素图时用最近邻缩放，别用平滑。项目中不放导出的帧和历史版本。
