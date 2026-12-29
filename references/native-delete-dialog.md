# 用原生对话框制作支持焦点循环的订单删除确认框

在样书订单中触发删除确认，按 Tab 检查焦点是否在弹窗内循环。按 Esc 或取消后，焦点应回到触发按钮。页面底部的订阅提示可单独关闭。

组件实验室整理与展示 · AI战略小咨询（王怡茗，Ross Wang）

本站条目　https://aiross.wang/apps/component-lab/#native-delete-dialog

项目说明　https://aiross.wang/projects/component-lab

类别　交互组件

场景　电商

可运行演示　https://aiross.wang/apps/component-lab/demos/native-delete-dialog.html

图文来源　Purrfect Cat ·《组建名称分享（含AI prompt）》 · 本站独立演示 https://www.xiaohongshu.com/explore/6b1f70cd000000000a03f08c

## 作者原文 · 视频第 4 组 01:23

帮我做网页里的模态弹窗（Modal dialog）：只在要紧、不可撤销的操作时弹出，比如“删除这条订单？”的确认；用户刚进页面时不要弹订阅或广告弹窗，订阅邀请改成页面底部可关闭的小横条；弹窗背后加半透明深色遮罩；右上角放看得见的关闭按钮，按 Esc 也能关闭；打开时焦点移进弹窗、Tab 只在弹窗内循环，关闭后焦点回到触发它的按钮；用原生 <dialog> 元素实现，加 aria-labelledby 指向标题。
