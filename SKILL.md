---
name: vibe-learning
description: 打开 Vibe Learning：一个在本机网页里学东西的小程序，问一句，AI 边讲边画一张图讲给他听。用户说「/vibe-learning」「打开 Vibe Learning」「打开学习页」「我想学 X」「用 Vibe Learning 学 X」「Vibe Learning 怎么用」「更新 Vibe Learning」「让 Vibe Learning 能读我电脑上的文件」「Vibe Learning 打不开 / 报错」「卸载 Vibe Learning」时使用。
---

# Vibe Learning（Windows 适配版）

这个 skill 所在的文件夹就是整个程序。学是在浏览器的网页里学，你只负责打开、更新、修问题。跟用户说话用中文、用大白话，不讲技术细节，除非他问。

原版是给 macOS + Claude Code 写的；这份在 Windows 上适配过：`serve.mjs` 用 `cmd /c start` 开浏览器，并会自己找 `claude.exe` 启动。回答仍然花本机 Claude Code 的额度（模型 Opus）。

下面的命令里，`$VL` 指这个 SKILL.md 所在的文件夹，一般是 `~/.workbuddy/skills/vibe-learning`（Windows 上即 `%USERPROFILE%\.workbuddy\skills\vibe-learning`）（`~/.agents/skills/vibe-learning` 是指向它的目录链接，几边共用同一份，路径怎么写都能找到它）。

## 打开

```
node "$VL/serve.mjs"
```

它会确认服务在跑（没跑就在后台启动，地址 `http://127.0.0.1:4178`），再用默认浏览器打开首页，最后打印 `Vibe Learning：http://127.0.0.1:4178/`。确认就绪可以查一下：

```
curl.exe -s http://127.0.0.1:4178/__vl
```

（PowerShell 里要写 `curl.exe`，别写 `curl`；bash 里 `curl` 也行。返回里有 `"app":"vibe-learning"` 就是就绪了。）

浏览器没弹出来也不要紧：把 `http://127.0.0.1:4178/` 告诉用户，让他自己在浏览器打开。

打开以后，用一两句话告诉他首页在浏览器里开好了。他是第一次用、或者问怎么用，照下面「怎么用」讲给他。

## 我想学 X

先照「打开」把服务开起来，等 `curl.exe -s http://127.0.0.1:4178/__vl` 有回应，再替他开一个项目（`<他的原话>` 照原样放进命令，整句用双引号包住）：

```
node -e "fetch('http://127.0.0.1:4178/api/new',{method:'POST',headers:{'Content-Type':'application/json','Origin':'http://127.0.0.1:4178'},body:JSON.stringify({q:process.argv[1]})}).then(r=>r.text()).then(t=>console.log(t))" "<他的原话>"
```

拿到返回里的 `slug` 后运行（`--ask` 会把原话带上，页面自己开始回答）：

```
node "$VL/serve.mjs" <slug> --ask "<他的原话>"
```

告诉他回答在浏览器里，要等一两分钟。

## 怎么用（讲给他听）

- 在首页写一句想学的东西，按回车。AI 一边讲一边画图；有先后的事，图会分几页，点「下一步」往下翻。
- 哪一段没看懂，用鼠标选中它，点「问 Claude」，问答会挂在旁边；还能在旁边接着追问，或者点开成一整页。
- 想看看自己懂没懂：鼠标移到回答上，点右上角的复述图标，用自己的话讲一遍，AI 会把他讲的画出来、帮他改对。改好的图能收进首页的「思维模型」。
- 用的是他自己 Claude Code 的额度，每个回答用 Opus，比平时聊天花得多。学习记录只存在这台电脑的 `~/.vibe-learning/` 里。

## 更新

```
git -C "$VL" pull --ff-only
node "$VL/serve.mjs" stop
node "$VL/serve.mjs"
```

拉最新版后重启服务，学习记录不动。`git pull` 报本地改过、拉不下来，就告诉他这边有本地改动冲突了，别强行覆盖。

## 让它能读电脑上的文件

页面上的 AI 默认只读得到每个学习项目自己的文件夹。他想让它讲自己电脑上的代码、软件、设置时，先用一句话说清：打开以后它能读这台电脑上的所有文件；它也会上网查资料，网页里万一藏着骗 AI 的话，可能被骗去读私人文件。他同意了，在 `~/.vibe-learning/settings.json`（也就是 `~/.vibe-learning/settings.json`）里写 `{"readAnywhere": true}`（文件已经有别的内容就只加这一项），下一次提问起生效。想关掉，删掉这一项。

## 出问题

- **首页打不开 / 服务起不来**：`node "$VL/serve.mjs" run` 前台跑一下看输出；日志在 `~/.vibe-learning/server.log`。端口被占：`netstat -ano | findstr :4178` 看是谁占的。
- **页面说「找不到 claude 命令」**：要装 Claude Code 并登录，`claude` 要在 PATH 里（本机在 `%USERPROFILE%\.local\bin\claude.exe`）；`claude auth status` 看有没有登录。
- **页面说「没有登录」**：让他在终端运行 `claude`，照提示登录。
- **页面说「连不上 Claude」**：先看终端里的 Claude Code 能不能用。他上网要开代理的话，让他打开代理再试。
- **用量到上限**：等额度恢复再问。

## 卸载

先 `node "$VL/serve.mjs" stop`，再删掉 `~/.workbuddy/skills/vibe-learning` 和 `~/.agents/skills/vibe-learning`（后者只是目录链接）。学习记录在 `~/.vibe-learning/`，要不要删问他。

## 改它

想改页面、回答的样子，或者换成别的 AI，在 `$VL` 里看 `AGENTS.md`。改了 `serve.mjs` 或 `render.mjs` 后要重启服务：`node "$VL/serve.mjs" stop` 再 `node "$VL/serve.mjs"`。
