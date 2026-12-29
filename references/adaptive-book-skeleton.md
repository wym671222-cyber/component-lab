# 按加载时长切换书卡骨架屏和进度条

模拟三档加载时长，少于 1 秒直接显示结果，中等时长按书卡布局显示灰色占位块，预计超过 10 秒时显示进度条和预计剩余时间。检查减少动态模式下是否关闭微光动画。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#adaptive-book-skeleton

项目说明　https://aiross.wang/projects/component-lab

类别　交互组件

场景　官网

可运行演示　https://aiross.wang/apps/component-lab/demos/adaptive-book-skeleton.html

图文来源　Purrfect Cat ·《组建名称分享（含AI prompt）》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b1f70cd000000000a03f08c

## 作者原文 · 视频第 6 组 02:00–02:01

帮我给网页做骨架屏（Skeleton screen）：整页加载时先显示灰色占位块，形状和位置照最终页面排——标题一条宽灰条、图片一个同尺寸灰块、正文三到四条长短不一的细灰条；不要只显示页头页脚加一片闪动背景；可以加从左到右的轻微微光动画，减少动态模式下关闭；加载少于 1 秒时不显示骨架屏；预计超过 10 秒时改用带预计时间的进度条。
