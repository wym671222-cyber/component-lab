# 固定主标题前半句，循环打字显示末词

保留主标题前半句，为原末词补充两个同类词，循环打出、停留和删除。按最长词预留宽度，检查换词时版面是否稳定、光标是否仅在停顿时闪烁。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#headline-last-word-typewriter

项目说明　https://aiross.wang/projects/component-lab

类别　网页动效

场景　官网

可运行演示　https://aiross.wang/apps/component-lab/demos/headline-last-word-typewriter.html

图文来源　具象小岛 ·《0代码去AI味！5个高级文字动效提示词》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b2b9dd8000000002a00ecc6

## 作者原文 · 正文第 3 条 · 打字机

给我页面的主标题加Typewriter打字机效果：前面的字不动，只有最后一个词轮换，你再想2个同类的词。逐字打出（每字95ms，快慢随机差15ms）→停1.3秒 → 逐字删除（每字45ms）→停0.26秒→打下一个词，一直循环。末尾加一条主色竖线光标，打字和删除时常亮，停顿时每秒闪一次。按最长的词预留位置，换词时版面不跳动。
