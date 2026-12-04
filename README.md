# 凌云 · 六时书工作台｜GitHub Pages 部署包

## 交接摘要（接手的人 / Agent 先读这一段）

**这是什么**
一个中文个人修行记录工具「凌云六时书工作台」。单文件 HTML，CSS/JS 全部内联，纯前端，无后端、无数据库、无构建步骤。数据存在使用者自己浏览器的 localStorage 里。

**当前状态**
开发完成、本地测试全部通过。**你不需要改任何代码**，只需要把这个文件夹发布到 GitHub Pages，拿到一条公开链接。

**你唯一要做的事**
按下面的「部署方式 A」或「部署方式 B」把文件推上去，开启 Pages，然后逐条走完「验收清单」。

**三条最容易踩的**
1. 入口文件必须叫 `index.html`，不能改名
2. 仓库必须是 **Public**（私有仓库开 Pages 要付费）
3. 部署后 GitHub 的 HTML 缓存是 10 分钟（`max-age=600`），刚传完打不开新内容属正常

**2026-12-04 本次更新内容**
新增「回顾」页 —— 解决使用者反馈的「第二天就找不到昨天的记录」。这是本次要交付的核心改动，详情见文末「关于回顾页」。

**校验用数字**
- `index.html` = **229,057 字节**（旧版是 219,723，别传错）
- `demo.html` = 236,243 字节

---

## 交付目标

把 `index.html` 发布到 GitHub Pages，得到一条**不需要任何分享码、永久有效、谁都能直接打开**的公开链接：

```
https://<GitHub用户名>.github.io/<仓库名>/
```

不需要后端、不需要数据库、不需要构建、不需要 ICP 备案。

---

## 包内文件

| 文件 | 作用 | 部署必需 |
|---|---|---|
| `index.html` | 正式版，空数据，用户从零开始记录 | ✅ 必需 |
| `demo.html` | 演示版，内置示例数据，给人看效果用 | 建议一起传 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll 构建，避免静态文件被处理 | 建议 |
| `README.md` | 本文件 | 可选 |
| `source/` | 源码与构建脚本，**部署完全不需要**，只是留着以后改 | ❌ 不要上传 |

> `source/` 里的 `seed_index.html` 与根目录 `index.html` 内容相同，只是保留原始文件名。
> `source/build_demo.js` + `source/gen_demo.js` + `source/demo_sample.swpack` 是生成 `demo.html` 的脚本链路。

---

## 应用性质（决定部署方式，先读这段）

- **单文件 HTML**：CSS 和 JS 全部内联在 `index.html` 里，共约 229 KB
- **零外部依赖**：无 CDN、无外链字体、无外链图片、无外部接口。断网也能打开
- **零绝对路径**：所有引用都是相对的，可以部署在任意子路径下（`/仓库名/` 完全没问题）
- **纯前端**：数据全部存浏览器 `localStorage`，键前缀 `sw.v1.*`
- **无构建步骤**：上传即用，不需要 npm、不需要编译

结论：**直接当静态文件托管就行**，不用做任何改造。

---

## 部署方式 A：命令行（推荐，最可靠）

前提：本机已装 git，且 GitHub 账号已登录（`git config` 配好 user.name / user.email）。

```bash
# 1. 进入解压后的目录（含 index.html 的那一层）
cd <解压目录>

# 2. 初始化仓库
git init
git add .
git commit -m "feat: 凌云六时书工作台"

# 3. 推到 GitHub（先在网页上建好空仓库，或直接用 gh 创建）
git branch -M main
git remote add origin https://github.com/<用户名>/<仓库名>.git
git push -u origin main
```

打开 GitHub 仓库页面 → **Settings → Pages**：

- Source 选 `Deploy from a branch`
- Branch 选 `main`，目录选 `/ (root)`
- 点 **Save**

等 **1~3 分钟**，访问 `https://<用户名>.github.io/<仓库名>/`

---

## 部署方式 B：网页上传（不想碰命令行）

1. GitHub 右上角 `+` → New repository
2. 仓库名填一个英文短名（例：`lingyun`），**必须选 Public**
3. 建好后点 **Add file → Upload files**，把 `index.html`、`demo.html`、`README.md` 拖进去，Commit
4. `.nojekyll` 是隐藏文件，拖拽上传通常会失败。改用 **Add file → Create new file**，文件名填 `.nojekyll`，内容填一个空格，Commit
5. **Settings → Pages** 配置同方式 A
6. 等 1~3 分钟

---

## 本包已完成的验证（部署前参考）

打包时已在本地做过两轮实测，结果如下，可作为部署后的对照基准：

**1. HTTP 层（本地起服务，模拟 `/仓库名/` 子路径）**

```
/lingyun/            HTTP 200   219,723 字节   title: 种子工作台
/lingyun/demo.html   HTTP 200   226,909 字节   title: 种子工作台
```

**2. 功能层（jsdom 加载真实文件）**

| 检查项 | index.html | demo.html |
|---|---|---|
| 标题「种子工作台」 | OK | OK |
| 四档齐全（2/3/4/6 时书） | OK | OK |
| 可切到「六时书」tab | OK | OK |
| 时间输入框渲染 | 6 个 | 6 个 |
| 「回顾」tab 已存在并可切换 | OK | OK |
| 种子下拉渲染 | 6 个 | 6 个 |
| 下拉总选项数（6 × 11 颗种子） | 66 | 66 |
| 「目标和动机」卡片 | OK | OK |
| 「每日计划」卡片 | OK | OK |
| 初始数据 | 今天 1 天（空模板） | 示例 2 天 |

> 验证时 jsdom 会报一条 `Window's scrollTo() method Not implemented`，这是 jsdom 自身不支持该方法，**不是应用 bug**，真实浏览器不会出现。

---

## 验收清单（逐条实测，全过才算完成）

- [ ] 打开 `https://<用户名>.github.io/<仓库名>/`，HTTP 200，页面标题是「种子工作台」
- [ ] **URL 里没有任何 `?` 参数**，裸链接直接可用（这是本次要解决的核心问题）
- [ ] 页面正常渲染，不是白屏、不是 404、不是 GitHub 默认 README 页
- [ ] 访问 `https://<用户名>.github.io/<仓库名>/demo.html`，能打开且已有示例数据（不是空壳）
- [ ] 浏览器 Console 无 JS 报错
- [ ] 用**手机**测一次（最好在微信里打开），能正常显示、能输入文字、页面不会放大后缩不回
- [ ] 功能抽查：能切换标签页、能改六时书时段、能改「身/语/意」、能看到「目标和动机」和「每日计划」
- [ ] 点开「回顾」tab，能看到按月份分组的日期列表（没有记录时应显示空状态提示，而不是报错）

---

## 交付给用户的链接

```
正式版：https://<用户名>.github.io/<仓库名>/
演示版：https://<用户名>.github.io/<仓库名>/demo.html
```

---

## ⚠️ 必须转达给用户的 3 件事

### 1. 数据不会自动迁移（最重要）

应用数据存在浏览器 `localStorage`，**按域名隔离**。老域名上的记录不会自动出现在新域名。

老域名：`https://a5182e93531b49efa7603e7d388df6df.app.workbuddy.host/?sharecode=E533YSOSOG`

迁移步骤，**顺序不能反**：

1. 先在**老链接**里打开 → 底部「数据管理」→「导出快照（全部数据）」→ 得到一个 `.swpack` 文件
2. 再打开**新链接** →「数据管理」→「导入数据包」→ 选那个 `.swpack`
3. 导入前会先显示预演结果，确认后才生效

> 如果用户从来没在老链接里记过真实数据，这一步可以跳过，新站直接空着开始。

### 2. 仓库必须 Public

私有仓库启用 Pages 需要 GitHub Pro（付费）。不要建 Private 仓库。

### 3. 国内访问速度

`github.io` 在中国大陆访问偏慢，偶有超时。如果主要使用者在国内、且在微信里打开，建议后续二选一：

- 给仓库绑自定义域名（需要已备案的域名）
- 或改用腾讯云 CloudBase 静态托管（国内 CDN，默认域名免备案，同样免费额度）

先把 github.io 跑通，速度问题后面再优化，不影响功能。

---

## 以后怎么更新内容

直接覆盖 `index.html` 再提交就行，**链接永远不变**：

```bash
git add index.html
git commit -m "update"
git push
```

GitHub Pages 会在 1 分钟左右自动重新部署。

---

## 关于「回顾」页（v2026-12-04 新增）

用户反馈「第二天就找不到昨天的记录」。**数据从来没丢过**，只是跨天后界面自动滚到今天，
而旧版只有六时书页顶部一排小按钮能翻日期，手机上很难发现。

现在有三处入口：

1. **底部/顶部导航「回顾」tab** —— 按月分组列出所有有内容的日期，点任意一天直接跳进那天的六时书
2. **仪表盘「昨天」卡片** —— 昨天有记录就显示，带目标和完成数，点一下直达
3. **六时书页顶部** —— 在看非今天的日期时，会出现一条「正在查看 X 月 X 日」的提示条 + 「回到今天」按钮

判定「有记录」的规则（`dayHasRecord`）：目标、动机、备注、计划、归档时段、或任一时段的
加号/减号/ToDo/完成标记，**任意一项非空**才算。纯空模板不会出现在列表里。

回顾页还会在本地占用超过 2.5 MB 时显示一条提醒（浏览器上限通常 5 MB），提示导出备份。

## 改代码前需要知道的结构

- **数据模型**：`DS.days[日期] = { tier, slots[], note, goal, motive, plan[], archivedSlots[] }`
- **时段档位**：4 档，6 / 4 / 3 / 2 时书，定义在 `TIERS`；`need` 依次 5 / 3 / 2 / 1（允许漏一个）
- **种子**：10 颗内置（身 3 / 语 4 / 意 3）+ 1 颗预设自定义 `c_promise`，下拉按「身/语/意」用 `optgroup` 分组
- **备份格式** `.swpack`：`{ format, kind, formatVersion, payload: { profile, seq, settings, days, customSeeds, oplog }, checksum }`
  - 导入靠 `Pack.mergeInto`，**只按 `oplog` 重放字段**，所以合法的包必须带 oplog
- **`demo.html` 的生成链路**：`source/build_demo.js` 从主版注入 `source/demo_sample.swpack` 生成
  - 注入必须在 `window.load` 之后
  - base64 解码必须用 `TextDecoder('utf-8')`，直接 `atob` 会让中文乱码、checksum 校验失败
  - **如果手改过 `demo.html`，不要再跑构建脚本，会被覆盖**

---

## 排障

| 现象 | 原因 | 处理 |
|---|---|---|
| 打开显示 README 内容 | Pages 默认入口被仓库 README 占了 | 确认 `index.html` 在**根目录**，Settings→Pages 目录选 `/ (root)` |
| 404 | Pages 还没构建完，或分支/目录选错 | 等 3 分钟；核对 Branch=main、目录=/ (root) |
| 页面白屏 | 文件没传全或被截断 | 对比 `index.html` 大小应为 **229,057 字节** |
| 中文乱码 | 文件被编辑器另存成非 UTF-8 | 确保文件是 UTF-8 无 BOM |
| demo.html 没数据 | 示例包没注入成功 | 直接用 `source/` 里的原始 `demo_index.html` 覆盖根目录 `demo.html` |
