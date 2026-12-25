# Windows 适配说明

本仓库是 [Tasihi89/vibe-learning](https://github.com/Tasihi89/vibe-learning) 的 Windows 适配版。上游原版只支持 macOS，这里在 Windows 11 + Node 22 上改通并验证过。回答仍走本机 Claude Code（`claude -p`），花的是它的额度。

## 改了什么

### `serve.mjs`

1. **打开浏览器**：原来只用 `open`（macOS）/ `xdg-open`（Linux）。Windows 上改为 `cmd.exe /d /c start "" <url>`，用默认浏览器打开首页。
2. **找 Claude CLI**：原来直接 `spawn('claude', ...)`。Windows 上 PATH 里常常先碰到 `claude.cmd`（还有无扩展名的 sh 脚本），无 shell 直接起会失败。现在 `claudeBin()` 会先按 PATH 顺序找 `claude.exe`，找不到再退回 `claude.cmd` / `claude.bat`（经 `cmd.exe` 启动，参数自行加引号）。
3. **新命令**：`node serve.mjs <项目> --ask "<原话>"` 打开项目页并带上 `?ask=`，页面会自动开始回答这句话，省得手动 URL 编码。原版 macOS 流程不变。

### `SKILL.md`

- 命令全部改成 Windows 可用的写法：`curl.exe -s` 查就绪、`node -e "fetch(...)"` 调 `/api/new` 建项目、`node "$VL/serve.mjs" <slug> --ask "<原话>"` 打开并提问。
- 更新改为 `git -C "$VL" pull --ff-only` 后重启服务；不再使用只能在 macOS 跑的 `install.sh` / `setup.mjs`。
- 排错、卸载、`readAnywhere` 的路径都换成 Windows 写法（`%USERPROFILE%`、`netstat -ano | findstr :4178` 等）。

### 没动的部分

`render.mjs`、`template.html`、`home.html`、`answer-spec.md`、`topic-spec.md`、`schema.md`、`check.mjs`、`vendor/` 均未改动。`install.sh`、`setup.mjs`、`mac/` 是 macOS 专用的，保留但 Windows 不用。

## 安装（Windows）

1. 需要 Node 18+（建议 22），并且装好、登录了 Claude Code，`claude` 在 PATH 里（一般 `%USERPROFILE%\.local\bin\claude.exe`）。
2. 把本仓库文件夹放到 skill 目录（任选，可用目录链接共用同一份）：
   - `~/.agents/skills/vibe-learning/`：Codex（ChatGPT 账号登录）和 DeepSeek Harness 都会扫这里
   - `~/.workbuddy/skills/vibe-learning/`：WorkBuddy
   - `~/.claude/skills/vibe-learning/`：Claude Code
3. 启动：

```bat
node %USERPROFILE%\.workbuddy\skills\vibe-learning\serve.mjs
```

浏览器会打开 `http://127.0.0.1:4178/`；`node serve.mjs stop` 关掉服务。学习记录在 `~/.vibe-learning/`。

## 已验证

- `serve.mjs` 在 Windows 11 + Node v22 上能后台启动、`http://127.0.0.1:4178/__vl` 返回正常、首页 200、`stop` 能关。
- `claude.exe -p ... --output-format stream-json` 的参数（`--safe-mode`、`--tools`、`--allowedTools`、`--permission-mode`、`--effort`、`--system-prompt`、`--include-partial-messages` 等）在本机 Claude Code 2.1.x 上可被接受，流式输出正常。
- 实际提问能否成功取决于本机 Claude Code 本身的登录/额度是否可用。

## 已知限制

- 没有 macOS 版的应用程序图标和桌面快捷方式，用 skill 或命令行打开。
- Windows 只做了冒烟验证，`check.mjs` / `e2e.mjs` 里的无头 Chrome 检查是上游为 macOS 写的流程，未在 Windows 上跑全量。
- 上游 `install.sh` 仍会检测 Darwin 并退出；Windows 上请按上面步骤手动放文件夹。
