[![组件实验室 · Interactive UI Component Lab](ross-guide/cover.svg)](https://wym671222-cyber.github.io/component-lab/)

# 组件实验室 · Interactive UI Component Lab

**[在线体验 ↗](https://wym671222-cyber.github.io/component-lab/)**　·　[使用示例](#使用示例)　·　[Agent 指南](AGENTS.md)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)

给网页做开场、给汇报找版式，或者想把某个交互讲清楚给 AI 听，都可以先在这里试一个能运行的例子。找到喜欢的效果后，可以对照演示、实现代码和提示词，决定复用哪一部分。

[![组件实验室界面全览](ross-guide/overview.png)](https://wym671222-cyber.github.io/component-lab/)

先选「类别」缩小技术范围，再用「场景」挑用途。第一行的极光、指针旋转、点阵和悬停效果都能直接在卡片里试。

## 适合做什么

| 如果你想 | 可以这样用 |
| --- | --- |
| 做官网首屏 | 按网页动效和官网场景筛选，直接比较粒子、光带和指针响应。 |
| 排一页汇报 | 从演示组件、数据可视化和演示汇报场景中找版式，查看信息层级和布局代码。 |
| 把视觉需求交给 AI | 从带有提示词的条目取出 Markdown，保留交互状态和适配要求，换成自己的主题。 |
| 定位实现文件 | 从具体条目的源码入口查看 HTML，或按目录中的文件路径打开独立演示。 |

## 使用示例

1. 在顶部搜索「极光观测台」，找到带有星空和山脊的卡片。
2. 在预览中切换「碧绿」和「紫罗兰」，观察光带颜色如何变化。
3. 点「提示词」阅读绘制要求，用「查看 Markdown」取原文，或点「复制提示词」交给编程助手。
4. 关闭侧栏，点「源码」，对照 Canvas 绘制逻辑和按钮状态，修改配色后再预览。

![组件实验室操作示例](ross-guide/detail.png)

右侧写明了光带层数、两种配色、键盘操作与减少动效时的表现。可以只改其中一条要求，再与左侧原版比较。

## 使用范围

各条目提供的材料不同。图像提示词条目可能只有创作说明，部分交互由页面动态生成。复制实现前，请核对该条目的原始来源与许可。

## 本地预览

下载本仓库并在仓库根目录执行以下命令，用浏览器打开 [本地预览](http://127.0.0.1:8080/component-lab/)。

```sh
site=$(mktemp -d)
ln -s "$PWD/." "$site/component-lab"
python3 -m http.server 8080 --bind 127.0.0.1 --directory "$site"
```

## 给 AI Agent 的检索入口

先按名称或用途检索 component-data.js，记录命中的 id 与 sourcePath，再读取对应文件。以 aurora-atlas 为例，核对 HTML 和同名 Markdown 都指向「极光观测台」，并验证两种配色能切换。若条目没有独立源码，返回页面入口和可用材料，避免猜测文件名。

- [index.html](./index.html)　交互预览、搜索、筛选与源码侧栏
- [component-data.js](./component-data.js)　组件名称、标识、用途、提示词和演示路径
- [browse-taxonomy.js](./browse-taxonomy.js)　浏览分类和场景规则
- [demos/aurora-atlas.html](./demos/aurora-atlas.html)　可独立打开的极光演示
- [references/aurora-atlas.md](./references/aurora-atlas.md)　极光演示的文字说明和提示词

可检索的任务包括 「查找可复制源码的 Canvas 极光动效」、「给 AI 编程助手找交互组件和演示文稿提示词」。

interactive HTML CSS JavaScript components with live previews · Canvas aurora effect source code and UI design prompts

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

部分版式参考 [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) 与 [frontend-slides](https://github.com/zarazhangrui/frontend-slides)。署名与许可保留在 index.html 和 [oil-ui-LICENSE.txt](oil-ui-LICENSE.txt) 中。
