# deno

> 一个安全的 JavaScript 和 TypeScript 运行时。
> 更多信息：<https://docs.deno.com/runtime/reference/cli/>。

- 运行 JavaScript 或 TypeScript 文件：

`deno run {{路径/到/文件.ts}}`

- 启动 REPL（交互式 shell）：

`deno`

- 运行文件并启用网络访问：

`deno run --allow-net {{路径/到/文件.ts}}`

- 将脚本及其依赖项编译为独立的可执行文件：

`deno compile {{路径/到/文件.ts}}`

- 安装项目在 `deno.json` 或 `package.json` 中声明的依赖项：

`deno install`
