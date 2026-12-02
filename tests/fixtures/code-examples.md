---
title: Code group examples
published: 1970-01-03
description: Browser test fixture for Markdown code groups.
slug: code-examples
---

## Tab 代码块

由 [rehype-code-group](https://github.com/ITZSHOAIB/rehype-code-group) 提供，语法与 [VitePress 代码组](https://vitepress.dev/guide/markdown#code-groups) 一致：用 `::: code-group labels=[...]` 包裹多个代码块，即可合并成一组标签页。

> [!NOTE]
> `labels=[...]` 中的标签按顺序对应组内的代码块，用英文逗号分隔；`:::` 与 `code-group` 之间的空格不能省略。

### 基本用法

````markdown
::: code-group labels=[code.js, code.py, code.html]

```js
export function greet(name) {
  return `Hello, ${name}!`;
}
```

```py
def greet(name):
    return f"Hello, {name}!"
```

```html
<p>Hello, world!</p>
```

:::
````

渲染效果：

::: code-group labels=[code.js, code.py, code.html]

```js
export function greet(name) {
  return `Hello, ${name}!`;
}
```

```py
def greet(name):
    return f"Hello, {name}!"
```

```html
<p>Hello, world!</p>
```

:::

### 标签中使用 Emoji

标签支持 [emoji 短代码](https://github.com/omnidan/node-emoji#readme)，构建时会自动转换成 emoji：

````markdown
::: code-group labels=[:package: npm, :package: pnpm, :yarn: yarn]
````

::: code-group labels=[:package: npm, :package: pnpm, :yarn: yarn]

```bash
npm create astro@latest
```

```bash
pnpm create astro@latest
```

```bash
yarn create astro
```

:::

### 与其他代码块特性组合

组内仍是普通的 Expressive Code 代码块，标题、行号、行标记、折叠、终端框架等特性都可以照常使用。

::: code-group labels=[配置文件, 终端, 折叠]

```js title="astro.config.mjs" showLineNumbers {2} ins={3}
export default {
  theme: "firefly",
  codeGroup: true,
};
```

```bash title="部署"
pnpm build && pnpm preview
```

```js collapse={1-3}
// 这三行默认折叠
import { a } from "a";
import { b } from "b";

console.log(a, b);
```

:::

### 不止是代码块

需要在同一标签页内组合说明文字、代码和列表时，使用富内容语法：外层是 `:::: code-group`，每个标签页用 `::: code-tab label="..."` 包裹。这样代码前后的说明会与代码一起切换。

````markdown
:::: code-group label="Installation choices"

::: code-tab label="npm"

先安装依赖，再启动开发服务器。

```sh
npm install
npm run dev
```

保持终端运行，然后打开本地预览地址。

:::

::: code-tab label="pnpm"

使用 pnpm 安装并启动项目。

```sh
pnpm install
pnpm dev
```

- 需要 Node.js 22.23 或更新版本。
- 使用项目指定的 pnpm 版本。

:::

::::
````

渲染效果：

:::: code-group label="Installation choices"

::: code-tab label="npm"

先安装依赖，再启动开发服务器。

```sh
npm install
npm run dev
```

保持终端运行，然后打开本地预览地址。

:::

::: code-tab label="pnpm"

使用 pnpm 安装并启动项目。

```sh
pnpm install
pnpm dev
```

- 需要 Node.js 22.23 或更新版本。
- 使用项目指定的 pnpm 版本。

:::

::::

### 在代码围栏上填写标签

也可以省略 `labels=[...]`，将标签写在代码围栏的方括号中。Emoji 短代码仍然可用，Expressive Code 的 `title`、行号和高亮配置也可以一起使用。

````markdown
::: code-group

```sh [:package: npm]
npm install rehype-code-group
```

```sh [:package: pnpm]
pnpm add rehype-code-group
```

:::
````

::: code-group

```sh [:package: npm]
npm install rehype-code-group
```

```sh [:package: pnpm]
pnpm add rehype-code-group
```

:::

### 自动生成包管理器标签

给 npm 命令的围栏加上 `npm2yarn` 即可，构建时会自动展开成 npm、pnpm、Yarn 和 Bun 四个标签页，无需再手写 `::: code-group`，也无需维护四份命令。

````markdown
```sh npm2yarn
npm install rehype-code-group
```
````

```sh npm2yarn
npm install rehype-code-group
```

### 同步选择、记忆与纵向布局

下面两组使用相同的 `sync="firefly-package-manager"` 和 `persist="local"`：在一组中选择 pnpm，另一组也会切换，刷新后仍会保留选择。跨组同步依靠相同的 `value`，标签文字可以不同。

给外层添加 `orientation="vertical"` 可在宽屏上将标签放到侧边；窄屏会自动改为顶部标签。纵向标签使用 <kbd>↑</kbd> / <kbd>↓</kbd>，横向标签使用 <kbd>←</kbd> / <kbd>→</kbd>。

````markdown
:::: code-group label="Install dependencies" sync="firefly-package-manager" persist="local"

::: code-tab label="npm" value="npm"

```sh
npm install
```

:::

::: code-tab label="pnpm" value="pnpm"

```sh
pnpm install
```

:::

::::
````

:::: code-group label="Install dependencies" sync="firefly-package-manager" persist="local"

::: code-tab label="npm" value="npm"

```sh
npm install
```

:::

::: code-tab label="pnpm" value="pnpm"

```sh
pnpm install
```

:::

::::

:::: code-group label="Start development server" sync="firefly-package-manager" persist="local" orientation="vertical"

::: code-tab label="npm" value="npm"

```sh
npm run dev
```

:::

::: code-tab label="pnpm" value="pnpm"

```sh
pnpm dev
```

:::

::::

> [!TIP]
> 标签栏在构建期生成，默认展开第一项；支持鼠标点击与键盘 <kbd>←</kbd> / <kbd>→</kbd> / <kbd>Home</kbd> / <kbd>End</kbd> 切换。禁用 JavaScript 或打印文章时，所有标签页的内容都会显示。
