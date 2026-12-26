# 让主标题逐字升起并恢复原色

页面打开时，主标题各字从下方半个字高的位置依次淡入升起，落定后恢复原色。检查换行位置是否保持不变，英文单词是否完整。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#headline-letter-rise

项目说明　https://aiross.wang/projects/component-lab

类别　网页动效

场景　官网

可运行演示　https://aiross.wang/apps/component-lab/demos/headline-letter-rise.html

图文来源　具象小岛 ·《0代码去AI味！5个高级文字动效提示词》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b2b9dd8000000002a00ecc6

## 作者原文 · 正文第 1 条 · 逐字入场

给我页面的主标题加 Stagger 逐字入场动画：页面打开时，每个字从下方 0.5em 处淡入升起，单字 750ms，cubic-bezier(.25,1,.5,1)，每个字比前一个晚 60ms。刚出现时是页面主色，落定后变回原来的颜色。拆字后换行位置和原来一样，英文单词不能断开。只播一次。
