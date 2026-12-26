# 拖动右侧面板调宽、过半收起与回拉展开

拖动分隔条实时调整右侧面板宽度。示例中面板缩至最小宽度 320px 后先锁定，再向右拖超过 160px 才收起。松手前向左回拉至最小宽度即可展开并继续调宽，松手保留当前状态。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#drag-collapse-panel

项目说明　https://aiross.wang/projects/component-lab

类别　交互组件

场景　工作台

可运行演示　https://aiross.wang/apps/component-lab/demos/drag-collapse-panel.html

图文来源　小魏爱学习 ·《拖拽体验，这样优化》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b16bff4000000001203e86c

## 作者原文 · 视频末页 01:20–01:22 四条指令

01 跟手调宽
正常区间内面板实时跟着鼠标走，不做额外延迟。

02 过半阈值收起
拖到最小宽度先锁住防误触，继续往里拖过最小宽度的 1/2 再收起。

03 未松手回拉展开
鼠标保持按下往回拉，回到最小宽度再触发展开并无缝跟手；松手即保留当前状态。

04 双速动画参数
点按钮 260ms、拖拽触发 220ms，配合 cubic-bezier(0.32, 0.72, 0, 1) 与内容提前淡出。
