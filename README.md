# HTMLgo
\#\# 关于 HMCLgo

HMCLgo 是一个安卓应用，让你**像做 PPT 一样做网页**，不用写代码。

拖拽元素、改改颜色、加个绑定，就能做出一个网站，导出即得到可以直接打开的 HTML。

当前版本：**Beta1.0**

\#\# 功能

- **拖拽编辑**：添加文字、盒子、图片、按钮、输入框、视频，拖动、缩放、自动吸附
- **长页面**：元素往下排，画布自动拉长，像手机备忘录一样一直往下写
- **两种模式**：可视化拖拽 ⇄ 直接写 HTML，左边预览右边代码，**双向同步**
- **代码检查**：检查标签是否闭合、引号是否配对，点一下跳到出错的那一行
- **绑定系统**：点一个按钮就能让别的东西出现、消失、换图、换字、换色、跳页面
  - 触发：单击、双击、连续点击 N 次、鼠标移上去、页面打开时
  - 一次触发可以带多个动作，一个动作可以同时作用于多个元素
- **实时预览**：在软件里直接点按钮看效果，不用导出
- **导出**：多文件或单文件（图片内嵌，方便发送）；手机屏幕自动适配
- **主题**：深色 / 浅色 / 跟随时间

\#\# 构建

建议使用 Android Studio 或 AIDE 构建此项目。

- minSdkVersion 21 / targetSdkVersion 28
- 纯 Java，无第三方依赖，无需 Gradle 也能用 AIDE 直接编译

\#\# 使用方法

1. 打开软件，点「＋ 新建网页」
2. 选画布尺寸（桌面 / 手机 / 自定义）和起点
3. 在总览页点某一页进入编辑
4. 底部标签切换：**添加**元素、调**样式**、设**绑定**、管理**页面**
5. 顶栏 `</>` 进入代码模式，`预览` 看效果
6. 右上「⋯」里可以导出

项目文件默认保存在手机存储的 `HMCLgo` 文件夹，每个项目一个文件夹，用项目名命名。

\#\# 数据格式

项目保存为 `project.json`，页面里的元素是绝对像素坐标：

```json
{
  "title": "我的网页",
  "width": 1440, "height": 900, "bg": -1,
  "pages": [{
    "name": "首页", "route": "index",
    "elements": [{ "uid": "el...", "type": "text", "x": 100, "y": 80,
                   "w": 400, "h": 60, "text": "你好",
                   "props": { "fontSize": "40px" } }],
    "bindings": [{ "event": "click", "trigger": "el...",
                   "actions": [{ "type": "show", "targets": ["el..."] }] }]
  }]
}
```

\#\# 已知限制

- 单文件导出只包含当前页，跨页跳转会变成提示
- 代码里手写的、不带 `data-uid` 的元素不会同步回可视化编辑
- 软件内预览是静态渲染，CSS 动画要导出后在浏览器里才能看到

\#\# AI 参与说明

本项目在开发过程中大量使用了 AI 辅助编写代码。

\#\# 许可

MIT License

---

\-\-\-

\#\# About HMCLgo

HMCLgo is an Android app that lets you **build web pages like making a PowerPoint slide deck** — without writing code.

Drag elements around, change colors, add a few bindings, and you get a website. Export it and you have plain HTML you can open anywhere.

Current version: **Beta1.0**

\#\# Features

- **Drag & drop editor**: text, boxes, images, buttons, inputs, videos — drag, resize, snap to guides
- **Long pages**: add elements and the canvas grows with you, just like a notes app
- **Two modes**: visual editing ⇄ raw HTML, preview on the left and code on the right, **synced both ways**
- **Code check**: finds unclosed tags and mismatched quotes, jump straight to the line
- **Bindings**: a click on one button can show, hide, swap, retarget, recolor, or navigate
  - Triggers: click, double click, N consecutive clicks, hover, page load
  - One trigger can run many actions; one action can hit many elements
- **Live preview**: click buttons right inside the app
- **Export**: multi-file or single-file (images inlined as base64); auto-fits phone screens
- **Themes**: dark / light / follow time of day

\#\# Build

Android Studio or AIDE is recommended to build this project.

- minSdkVersion 21 / targetSdkVersion 28
- Pure Java, no third-party dependencies — AIDE can build it directly

\#\# Known limitations

- Single-file export contains only the current page; links to other pages show a hint
- Hand-written elements without a `data-uid` are not synced back to the visual editor
- The in-app preview is a static render; CSS animations only work in a real browser

\#\# AI involvement statement

This project was developed with extensive use of AI assistance for coding.

\#\# License

MIT License
