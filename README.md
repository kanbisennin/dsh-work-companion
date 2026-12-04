# 谁陪着你都可以 / Work Companion

A work companion pet that floats beside the conversation composer — whoever you want sits there. 常驻在对话输入框旁的工作陪伴桌宠，想要谁陪着你都可以，跟随智能体的工作状态播放动画，内置三段动画预设（等待/思考/说话）。

## What you see

- The pet sits to the left of the composer card, vertically centered on it. When the window is too narrow for the left gutter, it flips to the card's right side.
- It follows the composer in both layouts: the blank home (before the first message) and the composer docked at the bottom of a running conversation.
- While no task has started the pet plays its **idle** animation. While the agent runs, it plays **thinking**; while answer text streams out, it plays **generating**. When the turn ends it returns to **idle**.

未开始任务时播放**空闲**动画；智能体运行中播放**思考**动画；回答文字流出时播放**生成**动画；本轮结束回到空闲。首页与底部停靠的输入框都会跟随。

## Install / 安装

```bash
dsh plugin --profile web add github:kanbisennin/dsh-work-companion
```

## Settings / 设置

Click the small gear button attached to the pet's top-right corner. 点击宠物右上角的小齿轮按钮：

| Control / 设置 | Effect / 作用 |
|---|---|
| Speed / 速度 | GIF playback speed 0.25×–3×. GIF 播放速度，按每帧延时缩放。 |
| Size / 大小 | Pet edge length 48–160 px. 宠物边长。 |
| Gap / 间距 | Distance to the card 4–32 px. 宠物与卡片的距离。 |
| Idle / Thinking / Generating | Import a GIF (or any image) per state, or reset to the built-in animation. 为每种状态导入 GIF 或恢复内置动画。 |

The panel's state rows show which animation each state currently uses. 面板里的状态行显示每种状态当前使用的动画。

## How playback works / 播放原理

- GIFs are decoded in the page (LZW, transparency, interlacing, disposal methods 0–3) and redrawn on a canvas, so the speed slider genuinely changes the animation rate.
- Non-GIF images (PNG, JPEG, WebP, APNG) display through an `<img>` at their own speed; the speed slider cannot affect them.
- Imported files must be 12 MB or smaller.

## Storage and privacy / 存储与隐私

- Settings live in this browser's `localStorage`; imported GIFs live in IndexedDB. Clearing site data resets the plugin. 设置保存在本浏览器 localStorage，导入的 GIF 保存在 IndexedDB。
- A different browser does not share the imports. 其他浏览器不共享导入。
- The plugin only reads local session running/streaming state. It sends nothing anywhere. 只读取本地会话状态，不向外部发送数据。

## Limits / 限制

- The pet appears once a session is selected (the blank home with a workspace picked counts). 选中会话（含已选工作区的首页）后宠物才出现。
- A conversation opened in the right sidebar has its own composer and therefore its own pet instance. 右侧边栏的子对话有自己的宠物实例。
