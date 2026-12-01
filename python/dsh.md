# deepseek harness

`npm install -g @deepseek-ai/dsh@0.2.2-rc.5`

初始化 profile: `dsh --profile headless --dump-config`

安装 MCP 依赖（**必须先 cd 进 profile 目录**，否则会装到用户主目录）：

```powershell
cd "$env:USERPROFILE\.dsh\profiles\headless"
npm install @deepseek-ai/dsh-mcp-client@0.2.2-rc.5 @deepseek-ai/dsh-scope@0.2.2-rc.5 @deepseek-ai/dsh-tools@0.2.2-rc.5 @deepseek-ai/dsh-attachment@0.2.2-rc.5 @deepseek-ai/dsh-subprocess@0.2.2-rc.5
```

还要装 CIM MCP server 自己的依赖：

```powershell
cd D:\dev\workspace\mcp\cim
npm install
```

以上全部由仓库一键脚本完成（含 cordis.patch.yml 白名单）：

```powershell
powershell -ExecutionPolicy Bypass -File D:\dev\workspace\scripts\setup-dsh.ps1
```

校验：`dsh --profile headless --dump-config` 应能看到 `mcp-cim`，且 `tool-bash` / `tool-web` 等为 `disabled: true`。
