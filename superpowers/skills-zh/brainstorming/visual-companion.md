# 可视化伙伴指南

基于浏览器的可视化头脑风暴伙伴，用来展示视觉稿、图示和选项。

## 何时使用

按问题逐个决定，而不是按会话决定。检验标准是：**看比读会让用户理解得更好吗？**

当内容本身是视觉性的时候，**用浏览器**：

- **UI 视觉稿**——线框图、布局、导航结构、组件设计
- **架构图**——系统组件、数据流、关系图
- **并排的视觉比较**——比较两种布局、两种配色、两个设计方向
- **设计打磨**——当问题关乎外观与感觉、间距、视觉层次时
- **空间关系**——渲染成图示的状态机、流程图、实体关系

当内容是文字或表格的时候，**用终端**：

- **需求与范围问题**——“X 是什么意思？”“哪些功能在范围之内？”
- **概念性的 A/B/C 选择**——在用文字描述的几种做法之间挑选
- **取舍清单**——利弊、对比表
- **技术决策**——API 设计、数据建模、架构做法的选择
- **澄清性问题**——任何答案是用文字而非视觉偏好来表达的问题

一个*关于* UI 主题的问题并不自动就是视觉问题。“你想要哪种向导？”是概念性的——用终端。“这几个向导布局里哪个感觉对？”是视觉性的——用浏览器。

## 它是如何工作的

服务器监视一个目录中的 HTML 文件，并把最新的一个提供给浏览器。你把 HTML 内容写入 `screen_dir`，用户在他们的浏览器里看到它，并可以点击来选择选项。选择结果会记录到 `state_dir/events`，你在下一轮读取它。

**内容片段与完整文档：** 如果你的 HTML 文件以 `<!DOCTYPE` 或 `<html` 开头，服务器就原样提供它（只注入辅助脚本）。否则，服务器会自动把你的内容包进框架模板——加上页眉、CSS 主题、连接状态和全部交互基础设施。**默认写内容片段。** 只有当你需要完全控制页面时才写完整文档。

## 启动会话

```bash
# 在用户批准使用可视化伙伴之后再启动。--open 会在第一屏时自动打开
# 他们的浏览器；--project-dir 会持久保存视觉稿，并支持同端口重启。
bash scripts/start-server.sh --project-dir /path/to/project --open

# 返回：{"type":"server-started","port":52341,
#           "url":"http://localhost:52341/?key=ab12…",
#           "screen_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/content",
#           "state_dir":"/path/to/project/.superpowers/brainstorm/12345-1706000000/state"}
```

从响应中保存 `screen_dir` 和 `state_dir`。使用 `--open` 时，你推送第一屏，浏览器就会自己打开——你不需要请用户去打开它，但仍要把 URL 分享出去作为备用（无头/远程环境不会自动打开）。

**URL 里包含一个会话密钥（`?key=…`）。** 服务器会拒绝任何
不带它的请求，所以始终把 `url` 字段里的**完整** URL 给用户——
绝不要去掉查询串，也绝不要给出光秃秃的 `http://host:port`。
密钥把守着 HTTP 和 WebSocket 的访问，这样一个偶然打开的浏览器标签页
或网络上的另一台机器就无法读取屏幕内容或注入事件。
首次加载之后，浏览器会通过 cookie 记住密钥，所以刷新和 `/files/*` 资源
无需重复携带它也能工作。

**查找连接信息：** 服务器会把它的启动 JSON 写到 `$STATE_DIR/server-info`。如果你在后台启动了服务器而没有捕获 stdout，就读那个文件来获取 URL 和端口。使用 `--project-dir` 时，到 `<project>/.superpowers/brainstorm/` 下找会话目录。

**注意：** 把项目根目录作为 `--project-dir` 传入，这样视觉稿会持久保存在 `.superpowers/brainstorm/` 中，并在服务器重启后保留。不传的话，文件会进 `/tmp` 并被清理掉。如果 `.gitignore` 里还没有 `.superpowers/`，提醒用户加上。

**按平台启动服务器：**

**Claude Code：**
```bash
# 默认模式就行——脚本自己会把服务器放到后台。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

在 Windows 上，脚本会自动检测并切换到前台模式（这会阻塞工具调用）。在 Bash 工具调用上使用 `run_in_background: true`，让服务器跨对话轮次存活，然后在下一轮读 `$STATE_DIR/server-info` 来获取 URL 和端口。

**Codex：**
```bash
# Codex 会回收后台进程。脚本会自动检测 CODEX_CI 并
# 切换到前台模式。照常运行即可——不需要额外的标志。
bash scripts/start-server.sh --project-dir /path/to/project --open
```

**Gemini CLI：**
```bash
# 使用 --foreground，并在你的 shell 工具调用上设置 is_background: true，
# 让进程跨轮次存活
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**Copilot CLI：**
```bash
# 用 Copilot CLI 的非阻塞/后台 shell 机制启动它，让服务器跨轮次
# 存活。保留 --foreground，这样由 harness 而不是脚本负责放后台。
# 启动器是一个 .sh，所以通过 bash 来调用
#（在 Windows 上，从 PowerShell 工具里调用 Git Bash 的 bash.exe）。
bash scripts/start-server.sh --project-dir /path/to/project --open --foreground
```

**其他环境：** 服务器必须跨对话轮次在后台持续运行。如果你的环境会回收脱离的进程，就使用 `--foreground`，并用你平台的后台执行机制来启动这条命令。

如果从你的浏览器访问不到这个 URL（在远程/容器化环境中很常见），就绑定到一个非回环的主机：

```bash
bash scripts/start-server.sh \
  --project-dir /path/to/project \
  --host 0.0.0.0 \
  --url-host localhost
```

用 `--url-host` 来控制在返回的 URL JSON 里打印哪个主机名。

## 循环

1. **确认服务器还活着**，然后**把 HTML 写入** `screen_dir` 中的一个新文件：
   - **必须：在引用 URL 或推送屏幕之前，先确认服务器还活着。** 检查 `$STATE_DIR/server-info` 存在而 `$STATE_DIR/server-stopped` 不存在。如果它已经关闭，用 `start-server.sh` 并以**相同的 `--project-dir`** 重启它——它会复用同一个端口，所以用户打开的标签页会自己重新连接（服务器宕机期间它会显示一个“已暂停”的遮罩层），你不需要发新的 URL。服务器空闲 4 小时后会自动退出（可用 `--idle-timeout-minutes` 配置）。
   - 使用有语义的文件名：`platform.html`、`visual-style.html`、`layout.html`
   - **绝不复用文件名**——每一屏都用一个新文件
   - 使用你的文件创建工具——**绝不要用 cat/heredoc**（会把噪音倒进终端）
   - 服务器自动提供最新的文件

2. **告诉用户会看到什么，然后结束你的回合：**
   - 提醒他们 URL（每一步都提醒，而不只是第一步）
   - 用一小段文字概括屏幕上的内容（例如“正在展示首页的 3 种布局选项”）
   - 请他们在终端里回应：“看一看，告诉我你的想法。愿意的话，可以点击选择一个选项。”

3. **在你的下一轮**——在用户于终端回应之后：
   - 如果 `$STATE_DIR/events` 存在就读它——其中包含用户在浏览器里的交互（点击、选择），每行一个 JSON
   - 把它与用户的终端文字合并，得到完整的情况
   - 终端消息是主要的反馈；`state_dir/events` 提供结构化的交互数据

4. **迭代或前进**——如果反馈改变了当前屏幕，就写一个新文件（例如 `layout-v2.html`）。只有当前这一步得到确认之后，才进入下一个问题。

5. **回到终端时卸载**——当下一步不需要浏览器时（例如一个澄清性问题、一场关于取舍的讨论），推送一个等待屏来清掉过时的内容：

   ```html
   <!-- 文件名：waiting.html（或 waiting-2.html 等） -->
   <div style="display:flex;align-items:center;justify-content:center;min-height:60vh">
     <p class="subtitle">Continuing in terminal...</p>
   </div>
   ```

   这样可以避免对话已经往下走了，用户还盯着一个已经定下来的选择。下一个视觉问题出现时，照常推送一个新的内容文件。

6. 重复，直到完成。

## 编写内容片段

只写放进页面内部的内容。服务器会自动把它包进框架模板（页眉、主题 CSS、连接状态和全部交互基础设施）。

**最小示例：**

```html
<h2>Which layout works better?</h2>
<p class="subtitle">Consider readability and visual hierarchy</p>

<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>Single Column</h3>
      <p>Clean, focused reading experience</p>
    </div>
  </div>
  <div class="option" data-choice="b" onclick="toggleSelect(this)">
    <div class="letter">B</div>
    <div class="content">
      <h3>Two Column</h3>
      <p>Sidebar navigation with main content</p>
    </div>
  </div>
</div>
```

就这样。不需要 `<html>`，不需要 CSS，不需要 `<script>` 标签。这些都由服务器提供。

## 可用的 CSS 类

框架模板为你的内容提供了这些 CSS 类：

### 选项（A/B/C 选择）

```html
<div class="options">
  <div class="option" data-choice="a" onclick="toggleSelect(this)">
    <div class="letter">A</div>
    <div class="content">
      <h3>Title</h3>
      <p>Description</p>
    </div>
  </div>
</div>
```

**多选：** 在容器上添加 `data-multiselect`，让用户可以选择多个选项。每次点击会切换该项的选中样式。

```html
<div class="options" data-multiselect>
  <!-- 选项标记相同——用户可以选中/取消选中多个 -->
</div>
```

### 卡片（视觉设计）

```html
<div class="cards">
  <div class="card" data-choice="design1" onclick="toggleSelect(this)">
    <div class="card-image"><!-- 视觉稿内容 --></div>
    <div class="card-body">
      <h3>Name</h3>
      <p>Description</p>
    </div>
  </div>
</div>
```

### 视觉稿容器

```html
<div class="mockup">
  <div class="mockup-header">Preview: Dashboard Layout</div>
  <div class="mockup-body"><!-- 你的视觉稿 HTML --></div>
</div>
```

### 分栏视图（并排）

```html
<div class="split">
  <div class="mockup"><!-- 左 --></div>
  <div class="mockup"><!-- 右 --></div>
</div>
```

### 优缺点

```html
<div class="pros-cons">
  <div class="pros"><h4>Pros</h4><ul><li>Benefit</li></ul></div>
  <div class="cons"><h4>Cons</h4><ul><li>Drawback</li></ul></div>
</div>
```

### 模拟元素（线框图的构建块）

```html
<div class="mock-nav">Logo | Home | About | Contact</div>
<div style="display: flex;">
  <div class="mock-sidebar">Navigation</div>
  <div class="mock-content">Main content area</div>
</div>
<button class="mock-button">Action Button</button>
<input class="mock-input" placeholder="Input field">
<div class="placeholder">Placeholder area</div>
```

### 排版与分区

- `h2`——页面标题
- `h3`——小节标题
- `.subtitle`——标题下方的次要文字
- `.section`——带下边距的内容块
- `.label`——小号大写的标签文字

## 浏览器事件格式

当用户在浏览器里点击选项时，他们的交互会被记录到 `$STATE_DIR/events`（每行一个 JSON 对象）。你推送新屏幕时，这个文件会被自动清空。

```jsonl
{"type":"click","choice":"a","text":"Option A - Simple Layout","timestamp":1706000101}
{"type":"click","choice":"c","text":"Option C - Complex Grid","timestamp":1706000108}
{"type":"click","choice":"b","text":"Option B - Hybrid","timestamp":1706000115}
```

完整的事件流展示了用户的探索路径——他们可能在定下来之前点击多个选项。最后一个 `choice` 事件通常就是最终选择，但点击的模式可以暴露出犹豫，或值得问一问的偏好。

如果 `$STATE_DIR/events` 不存在，说明用户没有与浏览器交互——只使用他们的终端文字。

## 设计提示

- **保真度与问题相称**——布局问题用线框图，打磨问题用精修稿
- **在每一页上说明问题**——要写“哪个布局看起来更专业？”，而不只是“选一个”
- **先迭代再前进**——如果反馈改变了当前屏幕，就写一个新版本
- 每一屏**最多 2-4 个选项**
- **在要紧的地方使用真实内容**——对摄影作品集来说，就用真实的图片（Unsplash）。占位内容会掩盖设计问题。
- **让视觉稿保持简单**——关注布局和结构，而不是像素级完美

## 文件命名

- 使用有语义的名字：`platform.html`、`visual-style.html`、`layout.html`
- 绝不复用文件名——每一屏都必须是一个新文件
- 迭代时：加上版本后缀，例如 `layout-v2.html`、`layout-v3.html`
- 服务器按修改时间提供最新的文件

## 清理

```bash
bash scripts/stop-server.sh $SESSION_DIR
```

如果会话使用了 `--project-dir`，视觉稿文件会保留在 `.superpowers/brainstorm/` 中以供日后参考。只有 `/tmp` 会话会在停止时被删除。

## 参考

- 框架模板（CSS 参考）：`scripts/frame-template.html`
- 辅助脚本（客户端）：`scripts/helper.js`
