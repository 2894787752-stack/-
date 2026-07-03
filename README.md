# 和罗伯特一起贴便签 - 复刻版

根据录屏《Stick it with Robert》复刻的单个 HTML 文件小游戏，包含交互与动效。

## 文件说明

- `index.html`：游戏本体（单文件，内嵌 CSS + JS）
- `screenshot.js`：Playwright 截图脚本（静态首页）
- `interactions.js`：Playwright 交互截图脚本（10 个状态）
- `screenshots/round-1/`：所有历史截图

## 已实现功能

- 复古 Mac 窗口外壳，红绿灯按钮支持关闭 / 最小化 / 缩放
- 软木板背景与 4 张可拖拽便签，每张便签带标题标签
- 单击便签打开编辑态（弹性缩放动画）
- 任务清单：新增、编辑、删除、勾选完成、删除线、全完成触发「太棒啦！」印章奖励
- 随手记便签：输入文字、在标题下方固定位置添加贴纸
- 灵感收藏 / 照片墙便签：可输入文字
- 点击青蛙 Robert 播放喝咖啡 / 设置心情动画
- 提示气泡淡入淡出
- 桌面装饰：笔记本、书本、笔筒、铅笔摆动动画

## 历史截图

### 第一轮：布局与视觉迭代

| 文件名 | 说明 |
|---|---|
| `shot-01-initial.png` | 第一版初始布局 |
| `shot-02-redesign.png` | 重新设计 Robert 与桌面 |
| `shot-03-proportions.png` | 调整窗口与区域比例 |
| `shot-04-robert.png` | 改进 Robert 造型 |
| `shot-05-robert-v2.png` | 进一步优化头部 |
| `shot-06-robert-v3.png` | 缩小身体、突出头部 |
| `shot-07-desk-taller.png` | 增加桌面高度 |
| `shot-08-bubble-fix.png` | 修复气泡与文字重叠 |
| `shot-09-notes-rotated.png` | 便签加入自然旋转 |
| `final-initial.png` | 最终首页效果 |

### 第二轮：功能与中文优化

| 文件名 | 说明 |
|---|---|
| `state-01-initial.png` | 中文首页初始态 |
| `state-02-task-open.png` | 打开任务便签 |
| `state-03-task-added.png` | 添加新任务 |
| `state-04-task-complete.png` | 完成任务 |
| `state-05-braindump-open.png` | 打开随手记便签 |
| `state-06-sticker-added.png` | 标题旁添加贴纸 |
| `state-07-extra-note.png` | 其他便签可输入 |
| `state-08-robert-drinking.png` | Robert 喝咖啡动画 |
| `state-09-window-zoomed.png` | 窗口缩放 |
| `state-10-note-dragged.png` | 拖拽便签重新摆放 |

## 运行方式

```bash
# 静态首页截图
node screenshot.js

# 交互状态截图
node interactions.js
```

> 注：Playwright 使用系统已安装的 Microsoft Edge 浏览器（`channel: 'msedge'`）。
