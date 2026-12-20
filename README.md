# 浮屿 FUYU · 个人博客与作品集

一个可以直接托管在 **GitHub Pages** 上的纯静态个人博客，没有后端、没有数据库、不需要构建命令。

包含：个人介绍、作品集、文章列表与 Markdown 详情页、带留言区的文章、留言板，以及一个藏在站点里的「写作台」——写完文章或改完资料后，通过 GitHub API 直接提交回仓库，Pages 自动更新。

> 站点目前是设计完整的示例内容（品牌「浮屿 FUYU」、作者「你的名字」、4 件示例作品、3 篇示例文章 + 1 篇草稿）。所有文字、作品、链接都可以在「写作台 → 个人资料 / 作品管理」里替换成你自己的。

---

## 文件结构

```
.
├── index.html        # 整个站点：页面、样式、脚本、默认数据都内联在这一个文件里
├── data/
│   ├── site.json     # 站点品牌、个人资料、作品、留言配置
│   └── posts.json    # 文章与草稿
├── .nojekyll         # 告诉 GitHub Pages 不要用 Jekyll 处理
├── .gitignore
└── README.md
```

- 页面加载时优先读取 `data/site.json` 和 `data/posts.json`；读取失败时自动回退到 `index.html` 里的内联默认数据。
- 路由使用 hash（`#/`、`#works`、`#articles`、`#about`、`#guestbook`、`#/post/<slug>`、`#/studio`），所以部署在 `https://<用户名>.github.io/<仓库名>/` 这样的子路径下也能直接工作。
- 所有作品封面和文章封面由内置 SVG 动态生成，不依赖外部图片，不会出现封面裂图。

---

## 先在本机看一眼

直接双击 `index.html` 用浏览器打开就能使用全部功能（此时处于「本地演示模式」，文章、资料、作品、留言都只保存在当前浏览器的 localStorage 里）。

也可以起一个本地静态服务器：

```powershell
python -m http.server 8080
# 打开 http://localhost:8080/
```

---

## 部署到 GitHub Pages

本地仓库已经初始化好（分支 `main`，包含一次初始提交）。你只需要一个 GitHub 账号，然后：

### 1. 新建仓库

在 GitHub 新建一个 **Public（公开）** 仓库，例如 `my-blog`；也可以把仓库命名为 `<你的用户名>.github.io`（这样网址会更短）。**不要**勾选 “Add a README file / .gitignore / license”，避免和本地文件冲突。

### 2. 推送到 GitHub

在项目目录里执行（把 `<用户名>` 和 `<仓库名>` 换成你的）：

```powershell
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

> 初始提交使用的是占位作者 `FUYU`。想让它算在你名下，先执行：
>
> ```powershell
> git config user.name "你的名字"
> git config user.email "你的 GitHub 邮箱"
> git commit --amend --reset-author --no-edit
> git push -u origin main
> ```

### 3. 开启 Pages

打开仓库页面：**Settings → Pages → Build and deployment**

- **Source**：`Deploy from a branch`
- **Branch**：`main`，目录选 `/ (root)`
- 点击 **Save**

等 1–2 分钟，访问：

- 仓库名是 `<用户名>.github.io`：`https://<用户名>.github.io/`
- 其他仓库名：`https://<用户名>.github.io/<仓库名>/`

### 4. 以后更新

写作台里的内容会直接写入仓库的 `data/` 目录，提交后 Pages 通常 30–90 秒自动更新。也可以手动改 `data/*.json` 后 `git push`。

---

## 写作台怎么用

入口：页面右上角「写文章」，或直接访问 `#/studio`。

写作台有 5 个标签页：

1. **写文章**：标题、链接标识 slug、分类、摘要、标签、发布/草稿、封面色调与构图、日期、Markdown 工具栏、实时预览，支持 `Ctrl / ⌘ + S` 保存。
2. **文章管理**：查看、编辑、删除文章；草稿不会出现在公开页面。
3. **个人资料**：修改站点品牌（名称 / 英文标识 / Logo 字 / 标语）和个人信息、首屏文案、个人介绍、数字卡片、近况、社交链接、留言板引导语。
4. **作品管理**：新增、编辑、删除作品，用 ↑ ↓ 调整展示顺序。
5. **GitHub 与留言**：连接 GitHub 仓库、保存 Giscus 留言配置、查看部署状态。

### 本地演示模式 vs 正式发布

- **刚打开时是本地演示模式**：所有修改只存在当前浏览器里，不会上线，适合先试用和排版。
- **要真正发布上线**：在已部署的 GitHub Pages 站点里进入「写作台 → GitHub 与留言」，连接你的仓库。连接后，发布文章 / 保存资料 / 修改作品会通过 GitHub Contents API 提交到仓库的 `data/posts.json` 和 `data/site.json`，Pages 随之自动更新。

### 连接 GitHub 的步骤

1. 打开 <https://github.com/settings/personal-access-tokens/new> 创建一个 **Fine-grained personal access token**。
2. **Repository access** 选 `Only select repositories`，只勾选这个博客仓库。
3. **Repository permissions** 里只把 **Contents** 设为 **Read and write**（Metadata 会自动是 Read-only）。
4. 回到写作台「GitHub 与留言」，填 `owner/repo`、分支 `main` 和 Token，点击「测试并保存连接」。

Token 只保存在你当前浏览器的 localStorage / sessionStorage，不会写进仓库，也不会发送到 GitHub 以外的任何地址。公共电脑上不要勾选「记住 Token」。

> 注意：写作台没有独立的账号系统，任何打开你线上写作台的人都能看到编辑界面；但没有你的 Token 就无法写入仓库。不要把 Token 告诉别人。

---

## 留言区（Giscus）

GitHub Pages 没有后端，所以留言分两种模式：

- **本地演示留言（默认）**：留言只保存在当前浏览器，只有你自己能看到，页面里会明确提示。适合先看效果。
- **Giscus（所有访客可见）**：留言以 GitHub Discussions 的形式存储，访客用 GitHub 账号登录后评论。

### 开启 Giscus

1. 仓库必须是 **Public**；在仓库 **Settings → Features** 勾选开启 **Discussions**。
2. 安装 Giscus App：<https://github.com/apps/giscus>，授权给这个仓库。
3. 打开 <https://giscus.app/zh-CN>，填入仓库名，选择 Discussion 分类（推荐 `Announcements` 或新建 `General`），复制给出的 `repoId` 和 `categoryId`。
4. 在「写作台 → GitHub 与留言」的「留言区（Giscus）」里：模式选 Giscus，填仓库、分类名、Repo ID、Category ID，保存。

本站已固定使用 `data-mapping="specific"`：每篇文章的 term 是 `post:<slug>`，首页留言板的 term 是 `guestbook`。保存后，配置会写入 `data/site.json`，所有访客看到同一套留言区。

---

## 绑定自己的域名（等域名准备好之后）

域名还没定之前**不要**创建 `CNAME` 文件。买好域名后任选一种方式：

### 方式 A：在 GitHub Pages 设置里绑定

1. 仓库 **Settings → Pages → Custom domain** 填入域名并 Save。
2. 配置 DNS（在域名服务商处）：
   - 根域名（如 `example.com`）：添加 4 条 `A` 记录，分别指向 `185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`；如需 `www`，再加一条 `CNAME` 指向 `<用户名>.github.io`。
   - 子域名（如 `blog.example.com`）：添加一条 `CNAME` 记录指向 `<用户名>.github.io`。
3. 等 DNS 生效后，在 Pages 页面勾选 **Enforce HTTPS**。

### 方式 B：CNAME 文件

在仓库根目录新建 `CNAME` 文件，内容只有一行（不要带 `https://`）：

```
blog.example.com
```

然后同样配置 DNS 并开启 Enforce HTTPS。两种方式选一种即可。

---

## 数据文件说明（想手动改内容时看）

`data/site.json` 主要字段：

- `brand`：`name`、`en`、`mark`、`tagline`
- `profile`：姓名、身份、头像字、邮箱、首屏标题 `heroLines`、介绍 `bio`、数字卡片 `stats`、近况 `now`、社交链接 `socials` 等
- `works`：作品数组（`title`、`category`、`year`、`palette`、`art`、`summary`、`description`、`tags`、`link`、`linkLabel`）
- `comments`：留言配置（`provider` 为 `local` 或 `giscus`，以及 `repo`、`repoId`、`category`、`categoryId`）

`data/posts.json` 是文章数组，每篇包含 `id`、`slug`、`title`、`category`、`date`、`excerpt`、`tags`、`cover`、`art`、`status`（`published` / `draft`）、`content`（Markdown）。

可用的封面色调：`cobalt`、`coral`、`lime`、`ink`、`violet`、`sky`；封面构图：`orb`、`paper`、`route`、`type`、`grid`。

> 手动改 `data/*.json` 时请保持 JSON 格式合法。`index.html` 里的内联数据只是读取失败时的兜底，改内容请以 `data/` 下的文件为准。

---

## 常见问题

- **Pages 打开 404**：确认仓库是 Public、Pages 的 Branch 选了 `main` + `/ (root)`，刚开启时等 1–2 分钟刷新。
- **写作台提示找不到仓库 / 分支**：确认仓库名是 `owner/repo`、分支 `main` 已推送、Token 勾选了该仓库且有 Contents 读写权限。
- **保存后线上没变化**：Pages 需要 30–90 秒重新构建，稍等再刷新；确认写入的分支和 Pages 使用的分支一致。
- **Giscus 没出现**：确认仓库公开、Discussions 已开启、Giscus App 已授权、Repo ID / Category ID 正确。
- **留言别人看不到**：还在本地演示模式。按上面的步骤配置 Giscus。
- **草稿安全吗**：草稿不会渲染在公开页面，但它仍存放在公开仓库的 `data/posts.json` 里，能访问仓库的人可以看到源文件。不要往草稿里放密码、密钥或其他敏感内容。