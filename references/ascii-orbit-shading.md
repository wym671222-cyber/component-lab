# 用 ASCII 字符逐帧重画旋转圆环

圆环转动时，每个字符随表面的明暗变化。暂停后逐帧查看，可以看清轮廓、遮挡和高光的变化。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#ascii-orbit-shading

项目说明　https://aiross.wang/projects/component-lab

类别　网页动效

场景　官网

可运行演示　https://aiross.wang/apps/component-lab/demos/ascii-orbit-shading.html

图文来源　Leo边减边设计 ·《网站设计师必懂的10种特效👌第1期》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b2a869c000000001203cf81

## 本站整理版 · 用 ASCII 字符逐帧重画旋转圆环

把【旋转圆环】画成等宽 ASCII 字符动画。每帧计算曲面的朝向、投影和遮挡，为网格中可见的点选择疏密不同的字符，用色阶加强明暗。每次清空画布，再按新位置和亮度重画字符。

保持圆环居中，按可用空间调整网格密度。显示当前帧号，提供暂停、播放、下一帧和复位按钮。复位停在第零帧，开启减少动态效果时静止起步。

## 作者原文 · 视频第 8 项字幕

每一帧都用字符重画
