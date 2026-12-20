# LuckyPotion 的小站 · 极简粉色个人博客

一个可以直接部署到 **GitHub Pages** 的个人小站，只有三个界面：

- **介绍**：头像不需要，名字、身份、几段简介和联系方式
- **作品**：干净的双列作品卡片（手机单列），标题、年份/类型、简介、可选链接
- **发帖**：写标题和正文即可发布；下方按时间倒序展示全部文章，每篇文章带留言区

没有跑马灯、贴纸、渐变、阴影、动效或多余的弹窗。整站只有一个 `index.html`，零依赖、零构建。

## 文件结构

```
new-chat/
├── index.html        # 整站（HTML + 内联 CSS + 原生 JS + 默认数据）
├── data/
│   ├── site.json     # 站点名、个人介绍、作品列表、留言区配置
│   └── posts.json    # 文章数据（发帖页会读写这个文件）
├── .nojekyll         # 让 GitHub Pages 跳过 Jekyll（空文件）
├── .gitignore
└── README.md
```

页面打开时会优先读取 `data/site.json` 和 `data/posts.json`；如果读不到（比如直接双击打开本地 `index.html`），就用内联在 `index.html` 里的默认数据。所以你只需要改 `data/` 里的 JSON，不用重新构建。

---

## 一、GitHub Pages 部署

博客已经上线：

- 仓库：<https://github.com/LuckyPotion/lucky-space>（公开）
- 线上地址：<https://luckypotion.github.io/lucky-space/>
- Pages 设置：`main` 分支 / `/(root)`，由 GitHub Pages 自动构建

以后更新只需要在项目目录提交并推送：

```powershell
cd "C:\Users\Administrator\DoubaoWork\chats\2026-12-20\new-chat"
git add -A
git commit -m "update"
git push
```

推送后等 1 分钟左右自动生效。如果之后改了仓库名或换了仓库，到新仓库 **Settings → Pages** 确认 Source 为 `Deploy from a branch` → `main` / `/(root)`。

### 以后找到域名了

1. 先在域名服务商处添加 DNS 解析：
   - 子域名（如 `blog.example.com`）：添加 `CNAME` 记录，指向 `luckypotion.github.io`
   - 根域名（如 `example.com`）：添加 4 条 `A` 记录，指向 GitHub Pages 当前文档列出的地址（`185.199.108.153`、`185.199.109.153`、`185.199.110.153`、`185.199.111.153`，以 GitHub 官方文档为准）
2. 回到仓库 **Settings → Pages → Custom domain**，填入域名并保存（GitHub 会在仓库根目录自动生成 `CNAME` 文件）
3. 等 DNS 生效（可能几十分钟），勾选 **Enforce HTTPS**

---

## 二、修改介绍和作品

直接编辑 `data/site.json`（在 GitHub 仓库里点开文件 → 右上角铅笔图标编辑 → Commit changes；改完等 Pages 重新发布）。也可以改完本地文件再提交推送。

```json
{
  "brand": { "name": "LuckyPotion" },
  "profile": {
    "name": "LuckyPotion",
    "role": "一个喜欢记录和折腾的女生",
    "bio": [
      "第一段介绍。",
      "第二段介绍。"
    ],
    "email": "",
    "socials": [
      { "label": "GitHub", "url": "https://github.com/LuckyPotion" }
    ]
  },
  "works": [
    {
      "title": "作品名",
      "meta": "产品设计 · 2026",
      "summary": "一句话介绍这个作品。",
      "link": "https://example.com"
    }
  ],
  "comments": {
    "provider": "local",
    "repo": "",
    "repoId": "",
    "category": "General",
    "categoryId": ""
  }
}
```

说明：

- `brand.name` 是左上角站点名，也会同步到浏览器标签页和页脚。
- `bio` 每个数组元素是一段；`socials[].url` 只接受 `http://`、`https://` 或 `mailto:` 开头的链接，其他会被忽略。
- `works[].link` 留空就不显示「查看项目」；`meta` 留空则不显示年份/类型行。
- 改完 `data/site.json` 后刷新线上页面查看；如果你在发帖页连接了 GitHub，页面会直接从仓库读取最新内容。

---

## 三、发帖与删除

### 本地模式（默认，不需要配置）

在「发帖」页填写标题和正文，点「发布」：

- 文章立刻出现在下方，并保存在当前浏览器的 `localStorage` 中
- 标题、正文必填；正文只是纯文本，换行和空行会原样保留（不支持 Markdown/HTML）
- 本机发布的文章右上角会出现「删除」，可删除后重发
- 限制：只保存在当前浏览器里，换设备/换浏览器/清站点数据后看不到；别人访问网站也看不到。适合先试玩。

### 连接 GitHub 后发布（让所有人看到）

1. 生成 Token：GitHub 右上角头像 → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**
   - **Repository access**：选 `Only select repositories`，只勾选博客仓库
   - **Permissions** → **Repository permissions** → **Contents** 选 `Read and write`
   - 生成后复制 `github_pat_...`（只显示一次）
2. 在博客「发帖」页点右下角的「发布到 GitHub」，填入：
   - 仓库：`你的用户名/仓库名`（也可以直接粘贴仓库地址）
   - 分支：通常是 `main`
   - Token：刚生成的 Fine-grained Token
3. 点「连接」，通过检查后会显示「已连接 用户名/仓库名」
4. 之后点「发布」会：
   - 读取仓库当前的 `data/posts.json`
   - 在最前面插入新文章并提交一次 commit（`post: 文章标题`）
   - 同时页面立即显示新文章；GitHub Pages 通常 1 分钟内更新给所有访客
5. 连接状态下每篇文章都有「删除」，删除会同步提交到 `data/posts.json`

注意：

- **Token 只保存在当前浏览器的 `localStorage` 里，不会写进仓库或 `data/*.json`**。请只在自己的设备上连接；公用电脑用完点「发布到 GitHub」→「断开连接」清除。如果怀疑泄露，去 GitHub 撤销该 Token。
- 不连接 GitHub 时发布的本地文章，会在你**第一次连接 GitHub 时自动合并并上传**（按 `id` 去重），不会丢。
- 常见报错：`Token 无效或已过期`（重新生成）、`没有权限`（检查 Contents 是否为 Read and write）、`找不到仓库`（检查 `owner/repo` 拼写和 Token 的仓库范围）、`找不到分支`（检查分支名）。
- 文章 `id` 用于留言定位，已发布后不要随意改。新文章会自动生成 `p-...` 形式的 `id`。

---

## 四、留言区

### 默认：本地留言

没有配置 Giscus 时，每篇文章下面是一个简单留言框（昵称可选 + 留言内容）：

- 留言保存在当前浏览器的 `localStorage`，刷新后仍在，但**只在本机可见**
- 这是为了方便预览界面；想让所有访客互相看到留言，请配下面的 Giscus（免费，基于 GitHub Discussions，访客需要登录 GitHub 才能留言）

### 开启公开留言：Giscus

1. 仓库已经开启 Discussions（如果换了新仓库，在 **Settings → Features** 勾选 **Discussions**）
2. 打开 <https://github.com/apps/giscus>，点 **Install**，授权给博客仓库
3. 打开 <https://giscus.app/zh-CN>：
   - 仓库填入 `你的用户名/仓库名`
   - 页面会检查仓库并让你选择 Discussion 分类（没有就先去仓库 Discussions 新建一个分类，例如 `General`）
   - 复制页面生成的 `repo`、`repoId`、`category`、`categoryId`
4. 编辑 `data/site.json` 的 `comments` 部分：

```json
"comments": {
  "provider": "giscus",
  "repo": "你的用户名/仓库名",
  "repoId": "R_kgDO...",
  "category": "General",
  "categoryId": "DIC_kwDO..."
}
```

5. 保存并等待 Pages 重新发布；刷新「发帖」页后，每篇文章的留言区会变成 Giscus 评论区（文章按 `post:<文章id>` 定位讨论串）。

说明：Giscus 的评论存在仓库的 Discussions 里；之前本地模式留下的浏览器留言不会迁移过去。只要 `provider` 是 `giscus` 且 `repo`、`repoId`、`categoryId` 都填了，就会启用 Giscus；缺任何一项会自动退回本地留言。

---

## 五、`data/posts.json` 格式

一般不用手改（发帖页会自动维护），了解格式方便排查：

```json
[
  {
    "id": "p1",
    "title": "你好呀，这里是 LuckyPotion 的小站",
    "date": "2026-12-18",
    "content": "第一段。\n\n第二段。"
  }
]
```

- 数组顺序就是页面显示顺序（建议最新的放最前面）
- `id` 必须唯一且保持稳定（Giscus 用它定位评论）；手动新增时自己起一个唯一值，例如 `p-my-first-post`
- `date` 用 `YYYY-MM-DD`，页面会显示成「2026 年 12 月 18 日」
- `content` 是纯文本，`\n\n` 表示空行分段

---

## 六、常见问题

- **Pages 打开是 404**：确认仓库根目录有 `index.html`，Pages 的 Branch 选了 `main` + `/(root)`，并且刚保存后等 1–3 分钟。
- **线上改了 `data/site.json` 没变化**：等 Pages 发布完成（仓库 Actions 里能看到 `pages build and deployment`），再强制刷新；发帖时连接过 GitHub 的浏览器也可以试着断开重连。
- **本地发过帖后，看不到 `data/posts.json` 的更新**：本地模式下一旦在本机发过帖，浏览器会优先显示本机保存的整份列表。在浏览器开发者工具 → Application → Local Storage 里删除本站数据即可回到读取 `data/posts.json` 的状态；连接 GitHub 后则以仓库数据为准。
- **想重置换回示例内容**：清空当前站点的浏览器本地存储即可（键名：`pinkblog_gh_v1`、`pinkblog_posts_v1`、`pinkblog_comments_v1`）。
- **安全提醒**：`data/*.json`、`README.md` 里都不要写 Token 或密码；Token 只放在「发布到 GitHub」表单里，由浏览器本地保存。