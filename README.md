# 代码倒推需求:mall 订单模块实测与演示

- 实测报告:https://kuk1song.github.io/code-to-fs-demo/
  把开源商城 [macrozheng/mall](https://github.com/macrozheng/mall) 订单模块的代码交给 AI,倒推出功能规格(FS),逐条回代码核对,并和作者的老文档比对。
- 交互演示:https://kuk1song.github.io/code-to-fs-demo/board/
  PRD 定为基线后,代码每更新一版,自动指出哪几条规则变了,由产品逐条确认是 bug 还是改文档。三种界面任选。

A test of deriving a functional spec from code (the order module of the open-source mall project, every rule checked against the source), plus an interactive demo of keeping that spec in step with later commits.

都是静态网页,不加载外部资源,不发任何请求;演示里的结果是预先运行的回放。分析对象是公开仓库。
