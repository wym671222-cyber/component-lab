# 让随机字符从左到右逐个还原标题

按原字宽度固定每个位置，用相近宽度的随机字符填充，再逐字恢复原文和颜色。检查标点、空格和换行是否保持不变，鼠标移入标题可重播。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#headline-glyph-decode

项目说明　https://aiross.wang/projects/component-lab

类别　网页动效

场景　官网

可运行演示　https://aiross.wang/apps/component-lab/demos/headline-glyph-decode.html

图文来源　具象小岛 ·《0代码去AI味！5个高级文字动效提示词》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b2b9dd8000000002a00ecc6

## 作者原文 · 正文第 4 条 · 乱码解码

给我页面的主标题加 Scramble 乱码解码效果：页面打开时，所有字先变成主色的随机字符，每 60ms 换一次；0.4 秒后从左到右逐个变回原来的字和颜色，每个间隔 80ms。随机字符选和原字差不多宽的，中文用随机汉字，标点和空格不变。每个字的宽度固定，过程中不抖动、不换行。鼠标移上去重播。
