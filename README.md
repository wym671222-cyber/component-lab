# [![组件实验室 · Interactive UI Component Lab · 动手试一组网页动效](ross-guide/cover.svg)](https://aiross.wang/apps/component-lab/)

**[动手试一组网页动效 ↗](https://aiross.wang/apps/component-lab/)** · [个人主页](https://aiross.wang/projects/component-lab) · [GitHub 版](https://wym671222-cyber.github.io/component-lab/)

同一把键盘，鼠标从左上角划过，有的会朝你转过来，有的会从指针下方露出底色。你更想把哪一种放在产品页上？在组件实验室，先把鼠标移进卡片试一试，再打开它的源码，看看这点手感是怎么做出来的。

[![组件实验室界面全览](ross-guide/overview.png)](https://aiross.wang/apps/component-lab/)

试试在第一排最后三张卡片上画同一个圈。键盘的朝向、点阵的位移和底色铺开的方向，分别跟着指针发生了什么变化？

## 给极光换个颜色，山脊还要动吗？

1. 在[组件实验室](https://aiross.wang/apps/component-lab/#aurora-atlas)搜「极光观测台」，点击「碧绿」和「紫罗兰」来回切换。留意光带变色时，山脊和星点的位置。
2. 打开「提示词」，找出控制颜色的要求，再找出控制山脊、星点和光带层次的要求。
3. 把提示词复制给编程助手，把配色要求改成「把紫罗兰换成日落橙，保留碧绿、两层山脊和原来的按钮位置。」
4. 打开「源码」对照原版。缩小窗口，再用键盘切换颜色，看看按钮上的选中状态有没有跟着变。

[![组件实验室 · 给极光换个颜色，山脊还要动吗？](ross-guide/detail.png)](https://aiross.wang/apps/component-lab/#aurora-atlas)

左边是切到紫罗兰的预览，右边列出了颜色之外的要求。比如读者开启「减少动态效果」后，极光应当静止，配色按钮仍然能用。

> 把喜欢的效果拆成两列。**想改的**是光带配色，**要保留的**是夜空层次、按钮位置和键盘操作。这样拿到第一版就知道该检查哪里。

## 还能怎样用

| 想解决的问题 | 可以从这里开始 |
| --- | --- |
| 给产品页选交互 | 在「官网」场景里比较跟随、悬停和点击。选中一个，再用自己的产品图试试。 |
| 让汇报里的数字更好读 | 切到「数据可视化」或「演示组件」，看哪种版式能让观众先看到关键数字，再读到解释。 |
| 让 AI 复现一种手感 | 点「提示词」看交互细节，点「源码」找实现。两份材料可以分别交给设计和开发同事。 |

### 只想把极光单独打开，需要下载整个组件库吗？

可以直接打开[独立演示](https://aiross.wang/apps/component-lab/demos/aurora-atlas.html)。这个例子的样式和绘制逻辑都在[一个 HTML 文件](./demos/aurora-atlas.html)里。

## 使用范围

各条目提供的材料不同。图像提示词条目可能只有创作说明，部分交互由页面动态生成。复制实现前，请核对该条目的原始来源与许可。

## 本地预览

在 macOS 或 Linux 上准备 Git 和 Python 3，复制下面整段命令，即可预览仓库里的静态页面。启动后打开 [本地预览](http://127.0.0.1:8080/component-lab/)，按 `Ctrl+C` 停止。

```sh
git clone --depth 1 https://github.com/wym671222-cyber/component-lab.git
cd component-lab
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

可检索的任务包括「查找可复制源码的 Canvas 极光动效」、「给 AI 编程助手找交互组件和演示文稿提示词」。

interactive HTML CSS JavaScript components with live previews · Canvas aurora effect source code and UI design prompts

[结构化项目说明](project.json)　·　[Agent 操作与验收](AGENTS.md)

## 来源与许可

部分版式参考 [html-ppt-skill](https://github.com/lewislulu/html-ppt-skill) 与 [frontend-slides](https://github.com/zarazhangrui/frontend-slides)。署名与许可保留在 index.html 和 [oil-ui-LICENSE.txt](oil-ui-LICENSE.txt) 中。

**[打开「组件实验室」↗](https://aiross.wang/apps/component-lab/)**　·　[个人主页](https://aiross.wang/projects/component-lab)　·　[全部探索](https://wym671222-cyber.github.io/ross-explorations/)
