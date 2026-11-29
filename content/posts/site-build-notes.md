---
title: "从零搭一个能上线的博客：Hugo + PaperMod + GitHub Pages 全流程"
date: 2026-11-29T20:05:00+08:00
draft: false
tags: ["建站", "Hugo", "GitHub Pages", "工具配置"]
categories: ["学习笔记"]
summary: "把「自己电脑当服务器」到「博客正式上线」的完整链路记成一篇可复现的手册：环境清单、配置、发布流水线、六个真实踩过的坑，以及换电脑后的重建清单。"
ShowToc: true
---

最开始只是想「用自己电脑搭个服务器」，结果一路走到把博客挂上了公网。中间踩的坑基本都不是难点，而是「文档没写、报错看不懂」的那类问题，所以把整条链路记下来：以后换电脑，照着这篇能一次配好。

## 一、为什么最后选了静态站

「自己电脑搭服务器」有两条完全不同的路线，一开始要先分清：

| 路线 | 做法 | 代价 | 适合谁 |
|---|---|---|---|
| 真的跑一个服务端 | 本机跑 Node/Django/Python，浏览器访问 `192.168.8.100:端口` | 电脑得一直开着；关机、断网、换 WiFi 就没了；外网要端口映射或内网穿透 | 要练后端、要 API、要数据库 |
| 静态站 + 云端托管 | 本地把 Markdown 编译成 HTML，推到 GitHub，由 Pages 托管 | 零运行时、零服务器成本；写完 push 就上线 | 写笔记、作品集、技术博客 |

我要的是第二种。判断标准很简单：**内容只需要「发布」，不需要「运行」**。静态站还有一个隐性好处——文章是纯文本 Markdown，存在 Git 里，十年后换任何工具都还能打开。

## 二、环境清单

这是我机器上最终的状态，逐项确认过：

| 组件 | 值 | 说明 |
|---|---|---|
| 系统 | Windows 11 | 全程用 PowerShell 7 |
| Hugo | `D:\hugo\hugo.exe`，v0.170.1 **标准版** | 单个 exe，无需安装，`D:\hugo` 已进用户级 PATH |
| Git | `D:\Git\cmd\git.exe`，2.56.1 | 机器级 PATH 已含 |
| 认证方式 | SSH 密钥 `~/.ssh/id_ed25519` | 比 HTTPS 稳定，见第五节 |
| 仓库 | `github.com/FelixSyre/FelixSyre.github.io` | public，用户名下的 Pages 专用仓库名 |
| Pages 源 | **GitHub Actions** | 不是「Deploy from a branch」，这点极关键 |
| 站点源码 | `E:\blog` | 源码、主题、图片都在这里 |

两个容易忽略的点：Hugo 分**标准版**和 **extended 版**，标准版不支持 SCSS 编译，用 PaperMod 没问题，但换成 `hugo-theme-stack` 这类主题会直接报错；另一个是 PATH——已经写进系统变量了，但**当前已经打开的终端不会自动刷新**，每个新进程都要先执行一次：

```powershell
$env:PATH = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' +
            [Environment]::GetEnvironmentVariable('Path','User')
```

这条不写，就会出现「明明装了 hugo，却说找不到命令」的假象。

## 三、从 Markdown 到网页的完整链路

<figure>
  <img src="/images/deploy-flow.png" alt="发布流程：Markdown → hugo 构建 → git push → GitHub Actions → GitHub Pages；下方虚线为本地预览分支">
  <figcaption>实线是发布链路，虚线是本地预览——两条路互不干扰</figcaption>
</figure>

关键认知：**本地 `public/` 目录永远不进 Git**。它是构建产物，由 GitHub Actions 在云端重新生成。把产物提交上去，等于让两份 HTML 互相覆盖，迟早出乱子。

## 四、核心配置

站点配置全在 `hugo.toml`，下面是我实际在用的关键段：

```toml
baseURL = "https://felixsyre.github.io/"
languageCode = "zh-cn"
defaultContentLanguage = "zh"
title = "孙禹的笔记"
theme = "PaperMod"
hasCJKLanguage = true

[pagination]
  pagerSize = 8

# 首页额外产出 JSON（站内搜索的数据源）和 RSS
[outputs]
  home = ["HTML", "RSS", "JSON"]

[params]
  ShowToc = true
  ShowCodeCopyButtons = true
  ShowRSSButtonInSectionTermList = true
  ShowFullTextinRSS = true      # RSS 推全文；想引流到站内就改 false

[[menu.main]]
  identifier = "posts"
  name = "文章"
  url = "/posts/"
  weight = 10
# 标签 / 搜索 / 归档 同理，weight 依次 20 / 25 / 30

# 允许正文里写原生 HTML（<figure> 等），否则会被转义成纯文本
[markup.goldmark.renderer]
  unsafe = true
```

`.gitignore` 里必须有这几条：

```
public/
resources/
.hugo_build.lock
.vscode/
```

`resources/` 存的是 Hugo 的资源缓存（图片处理、SCSS 中间产物），同样是产物，提交上去只会让仓库变脏。

站内搜索、RSS、标签页这三项，除了 `outputs` 还要各自的配套文件：

| 功能 | 必需配置 | 缺了会怎样 |
|---|---|---|
| 站内搜索 | `outputs` 含 JSON + `content/search.md`（`layout: "search"`） | 输入框在，但永远 0 结果 |
| 标签/分类页中文标题 | `content/tags/_index.md`、`content/categories/_index.md` 写 `title` | 标题显示英文 `Tags` / `Categories` |
| RSS 图标 | `ShowRSSButtonInSectionTermList = true` | 列表页看不到订阅入口 |

注意「标签页标题」这一项：它不是 i18n 控制的。主题的 `zh.yaml` 里根本没有 `tags` 这个键，复制语言包没用，只能用 `_index.md` 的 `title` 覆盖。

## 五、发布流水线

仓库里 `.github/workflows/hugo.yml` 负责「push 即上线」，四个要点：

1. 指定 Hugo 版本（我写 `0.170.1`，与本地一致，避免云端与本地渲染结果不同）；
2. `actions/configure-pages@v5` 读取 Pages 配置；
3. `actions/upload-pages-artifact@v3` 把 `public/` 打包；
4. `actions/deploy-pages@v4` 真正发布。

而 **Settings → Pages → Source 必须选 GitHub Actions**。只写工作流、源还留在「Deploy from a branch」，结果是：Actions 显示绿色的 success，网站却 404——我第一次上线就卡在这里，排查了很久才想到去看这个下拉框。

认证方式上，我最终用 SSH 而不是 HTTPS：

```powershell
ssh -T git@github.com        # 返回 Hi FelixSyre! 即通
```

这台机器上 HTTPS 443 到 GitHub 会 `Connection was reset`，而 SSH 22 稳定可用。如果哪天主题要下载、`git clone` 又走不通，用镜像中转即可（我当时用的 `gh-proxy.com` 拼在原始地址前面）。

## 六、六个真实踩到的坑

| # | 现象 | 真正原因 | 解法 |
|---|---|---|---|
| 1 | 文章写好了，访问是 404 | front matter 的 `date` 是未来时间，Hugo 默认不渲染未来文章 | 改成过去时间，或检查 `draft: true` |
| 2 | 构建直接失败 | TOML 里同一个表重复定义同名键（我重复写了 `ShowCodeCopyButtons`） | 全表搜一遍，只留一份 |
| 3 | 正文里的 `<figure>` 显示成源码 | Goldmark 默认转义原生 HTML | `[markup.goldmark.renderer] unsafe = true` |
| 4 | 自己写的 partial 完全没生效，也不报错 | 新版 PaperMod 用 Hugo 新目录约定，partial 在 `layouts/_partials/`（不是老的 `layouts/partials/`） | 覆盖文件放对路径；放错是静默失效 |
| 5 | 改了配置、浏览器还是旧版 | 浏览器缓存 | 测试时加 `?v=2` 之类参数绕过 |
| 6 | 按 Esc 想失焦搜索框，没反应 | 主题 `fastsearch.js` 的 Escape 会 `reset()` 并重新 `focus()`，把我的 `blur()` 顶回去 | 别抢 Esc，交还主题（清空结果） |

第 1 条值得单说：**「写了看不到」九成是日期或草稿标记**，而不是路径问题。Hugo 对未来的文章是静默跳过的，不报任何错。

## 七、换电脑后的重建清单

按顺序执行，基本不会漏：

```powershell
# 1. 拉代码（源码含主题配置，不含产物）
git clone git@github.com:FelixSyre/FelixSyre.github.io.git E:\blog
cd E:\blog

# 2. 主题是 clone 来的子目录还是 zip 放进去的，确认目录在
ls themes\PaperMod

# 3. 本地预览
hugo server -D --bind 0.0.0.0 --port 1313 --baseURL http://192.168.8.100:1313/

# 4. 只做静态构建
hugo --quiet

# 5. 发布
git add -A; git commit -m "feat: 新文章"; git push
```

`--bind 0.0.0.0` 是为了让手机、开发板也能访问预览站；默认只绑 `localhost`，局域网其他设备打不开。若局域网仍打不开，是 Windows 防火墙没放行 1313（放行需要管理员权限的 PowerShell）。

## 八、日常写作只有三步

1. 新建 `content/posts/文件名.md`，front matter 最少写 `title / date / draft: false`；
2. `hugo server -D` 本地看效果，浏览器打开 `http://localhost:1313/posts/文件名/`；
3. `git add -A && git commit -m "..." && git push`，约 1 分钟自动上线。

文件名会直接变成 URL（`/posts/文件名/`），所以用英文短横线命名，标题写在 `title` 里，中文标题完全不影响 URL。

---

这套东西的价值不在于「搭了个博客」，而在于链路里每一环我都知道它在干什么：谁生成 HTML、谁搬运、谁托管、出错先看哪。指针系列的内容也是在这条链路上写出来的，见 [C 语言指针笔记](/posts/c-pointer-notes/)。
