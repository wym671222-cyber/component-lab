# 用细线和逐词遮罩揭示标题

标题进入视口后先画出主色细线，画到一半时各词从底边依次升起。中英文都按词分组，检查遮罩是否裁掉字母下伸部分。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#headline-word-mask

项目说明　https://aiross.wang/projects/component-lab

类别　网页动效

场景　官网

可运行演示　https://aiross.wang/apps/component-lab/demos/headline-word-mask.html

图文来源　具象小岛 ·《0代码去AI味！5个高级文字动效提示词》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b2b9dd8000000002a00ecc6

## 作者原文 · 正文第 2 条 · 遮罩揭示

给我页面的标题加 Mask Reveal 遮罩揭示动画：标题滚进屏幕时，先在下方从左到右画出一条 2px 主色细线（500ms），画到一半时，文字按词从各自的底边后面升起来，没升上来的部分看不见。单词 900ms，cubic-bezier(.25,1,.5,1)，依次晚 90ms，中文也按词拆，不要淡入。遮罩上下多留 0.2em，别切掉 g、y 的尾巴。只播一次。
