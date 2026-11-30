# TUI 引擎

> 源码锚点：已对齐 [`8d91521bf`](https://github.com/earendil-works/pi/commit/8d91521bf51a18cb362bfc651ea483bcc92a6914)（2026-12-01）。

`pi-tui` 是从零写的终端 UI 库，与 agent 完全解耦。零内部包依赖，直接外部依赖只有 3 个（`get-east-asian-width`、`marked`、`marked-cjk-friendly`）。

![Pi TUI Engine](assets/tui-engine-map.png)

上图先把 `pi-tui` 理解成独立终端 UI 引擎：组件负责把状态渲染成文本行，差分渲染器只更新变化部分，输入/布局/overlay 管交互，`pi-coding-agent` 只是它的一个消费者。

## 核心职责

两件事：

1. 把组件树高效画到终端上（差分渲染 + 同步输出 + 内联图片）；
2. 处理键盘、鼠标、滚轮、Bracketed Paste（>10 行粘贴标记）与中文 IME 输入。

## 双渲染器与差分渲染（源码事实）

`packages/tui` 通过统一的 `TUI` 接口提供**两种可互换渲染器**：

| 渲染器 | 源码入口 | 适用场景 |
| --- | --- | --- |
| `TuiMainScreen` | `src/tui-main-screen.ts` | 默认主屏模式：保留终端原生 scrollback，三策略差分更新（首帧全输出、宽度/视口上方变更全量重绘、常规仅从首个变化行起局部重绘） |
| `TuiAltScreen` | `src/tui-alt-screen.ts` | 备用屏模式：应用接管视口滚动（`wheel-scroll.ts` 支持鼠标、触控板与键盘导航）与屏内搜索（`alt-screen-search.ts`） |

所有写入都包在 CSI 2026 synchronized output（`\x1b[?2026h` ... `\x1b[?2026l`）内实现原子刷屏，避免流式输出时闪烁。

## 组件、布局与终端能力（源码事实）

```typescript
interface Component {
  render(width: number): string[];     // 返回每行字符串，不能超宽
  handleInput?(data: string): void;    // 有焦点时收到键盘输入
  invalidate?(): void;                 // 清除缓存，下次 render 重新生成
}
```

- **内置组件**：`Text`、`TruncatedText`、`Input`、`Editor`、`Markdown`、`Loader`、`SelectList`、`SettingsList`、`MouseRegion`、`Spacer`、`Image`、`Box`、`Container`、`VStack`、`HStack`、`ScrollView`。
- **布局与渲染配套**：`layout.ts` / `layout-node.ts`、`terminal-image.ts`（支持 Kitty 与 iTerm2 内联图像协议）、`oklab.ts`（色彩空间处理）、`latex.ts`（LaTeX 片段渲染）、`native-platform.ts`（跨平台原生剪贴板与修饰键）。
- **缓存原则**：组件应缓存 `render()` 输出，仅在 `invalidate()` 后重算，这是高频 streaming 场景下性能的关键。
- **Overlay 系统**：不替换底层内容的模态层，支持 anchor 定位、百分比定位、margin 与 focus 管理。

## 跟 agent 的关系

没有关系。`pi-tui` 不知道 LLM 或 agent 是什么，`pi-coding-agent` 与 `chord/tui` 只是把它当成显示和输入设备来用。

## 为什么自研而非套用现成框架（当前理解）

- 相比 Elm 风格全量 view 重算框架（如 Bubble Tea），`pi-tui` 的行级差分渲染 + 组件缓存 + CSI 2026 同步输出在 LLM 高频 token streaming 场景下发往终端的字节数更少、闪烁更低，同时可以在同一套组件树上无缝切换主屏 scrollback 与备用屏全屏交互。
