# 文章流水线手册

给接手「橘理人 / wangyuancun.com」文章的 Agent 用。读完这份，你应该能独立完成：写稿 → 配图 → 公众号排版 → 投草稿 → 主站发布 → 核验。

---

## 一、五条硬规则

违反任何一条，返工成本都远高于省下的时间。

1. **先对齐大纲，再写正文。** 不要拿到一句话选题就直接出全文。
2. **实事求是，宁缺不编。** 数字、版本号、行号、类名必须可查。核不到就写"未核实"，不要补一个看起来合理的。
3. **普世性优先。** 目标是让非本领域的人也能读懂主线。术语第一次出现必须解释。
4. **公众号只投草稿，绝不发布。** 发布动作是人做的，Agent 不碰 `freepublish/*`。
5. **不动无关文件。** 提交只包含本次任务涉及的文件；站点里常驻未完成改动，不要顺手带上。

---

## 二、站点结构

仓库：`/Users/wangyuancun/Documents/Trae-CN/temp_20261105_01/wangyuancun-site`

| 路径 | 用途 |
|---|---|
| `src/content/blog/<slug>.md` | 文章正文，一个 slug 一个文件 |
| `public/images/blog/<slug>/` | 该文章的封面与配图 |
| `src/content.config.ts` | frontmatter schema，字段校验唯一来源 |
| `src/lib/blog.ts` | 发布时间过滤逻辑 |
| `src/lib/series.ts` | 系列名称与排序规则 |
| `src/consts.ts` | 站点常量（标题、邮箱、公众号名） |
| `src/pages/blog/[...slug].astro` | 文章详情页模板 |
| `.github/workflows/deploy.yml` | GitHub Pages 部署 |

站点技术栈：Astro + GitHub Pages。**本机 `npm run build` 会卡死（Node 24 + Astro 5），不要试图本地构建验证**，一律以 CI 结果为准。

---

## 三、frontmatter 规范

```yaml
---
title: "中文标题"
date: 2026-12-07T08:35:00+08:00
summary: "一段中文摘要，说明这篇解决什么问题"
tags: ["Agent", "AgentScope", "源码"]
wechatUrl: "https://mp.weixin.qq.com/s/xxxx"   # 没有就写空字符串 ""
cover: /images/blog/<slug>/cover.png
titleEn: "English title"        # 可留空，回落 title
summaryEn: "English summary"    # 可留空，回落 summary
featured: false                 # 是否进首页精选
series: agentscope              # 可选，系列标识
seriesOrder: 5                  # 可选，系列内序号，小的在前
---
```

要点：

- `cover` 建议 **1200×630**，放在 `public/images/blog/<slug>/cover.png`。
- `wechatUrl` 必须是合法 URL 或空字符串，写错会导致 schema 校验失败、整站构建失败。
- `series` 标识要先在 `src/lib/series.ts` 的 `SERIES` 表里登记中文名和一句话介绍，否则系列页标题会退化成原始标识。

### 发布时间机制（最容易踩的坑）

`src/lib/blog.ts` 在**构建时**判断 `date <= 构建时刻`。未来日期的文章：

- 不出现在列表、RSS、首页精选
- **详情页直接 404**

这是设计行为，不是 bug。到点后需要一次构建才会出现。部署 workflow 已配置每小时的 `7` 分和 `37` 分自动重建（`cron: '7,37 * * * *'`），所以预约文章最迟半小时内会上线。

要立即上线，就推一次 main 触发部署。

---

## 四、写作规范

### 结构

- **结论先行。** 第一段就告诉读者这篇讲清了什么。
- **每一节回答一个问题。** 小标题写成问句或判断句，不写"背景介绍""相关概念"。
- **能给出代码、行号、复现步骤的，一定给。** 这是可信度的来源。
- **文末附「可核对信息」**：commit hash、仓库地址、涉及的类与模块。

### 语言

- 短句。一句话一个意思。
- 不用"赋能""抓手""闭环"这类词。
- 比喻只用来解释抽象，不用来替代事实。
- 不写"众所周知""显而易见"。

### 长度

技术长文 4000–8000 字。宁可一篇讲透一件事，不要一篇塞三个主题。

---

## 五、配图规范

### 尺寸与命名

| 用途 | 尺寸 | 命名 |
|---|---|---|
| 主站封面 | 1200×630 | `cover.png` |
| 公众号封面 | 900×383 | `封面_900x383.png` |
| 正文图 | 宽度 ≥1200 | `fig1-<英文短名>.png`、`fig2-…` |

正文图放在 `public/images/blog/<slug>/`，文章里用绝对路径引用：

```markdown
![图 1：一句话说明这张图在讲什么](/images/blog/<slug>/fig1-xxx.png)
```

alt 文本必须写清楚这张图的信息，不要写"图1"。

### 代码块转图片（公众号专用）

微信公众号编辑器会把代码块压成一段纯文本，**公众号正文里的代码必须全部转成 PNG**。

渲染规则（脚本曾放 `/tmp/render_code.py`，`/tmp` 已清理，需要时按此重建）：

- 字体 Menlo，24px，2 倍缩放导出
- 深色底、浅色字，与公众号正文的白底形成区分
- 折行优先在空格、`，`、`；`、`、` 处断开，**不要从单词/文件名中间切断**
- 长路径单独做成卡片：名称一行，路径在目录边界换行

主站文章里的代码块保持正常 Markdown 代码块，读者可以直接复制。

### archify 试用结论（2026-12 已验证，不要重复试）

用 [tt-a1i/archify](https://github.com/tt-a1i/archify) 生成交互图，跑了 lifecycle 和 workflow 两种图各一次，结论：

| 项 | 结果 |
|---|---|
| 桌面阅读 | 可读，布局比手绘规整 |
| 手机阅读 | **不可读**，整图被缩到约 1/25，字约 3–5px |
| 交互 HTML 体积 | 918–931KB（内嵌 viewer 运行时） |
| 静态 SVG 体积 | 162–174KB，但**丢失卡片内容**（卡片是 viewer 专属） |
| 布局约束 | 验证器会强制删节点控宽度，信息量反而变少 |

**决定：不嵌入文章正文。** 唯一有价值的是它的布局验证器（拦 `label-unplaced`、`node-overlap`、`too-wide`、`mainPath-gap`），可以单独拿来给手绘流程做预检。

试点产物留在 `/Users/wangyuancun/Documents/Trae-CN/temp_20261120_01/archify-pilot/`。

---

## 六、公众号排版规范

固定模板，顺序不可变：

```
引导图 → 期号块 → 正文 → 收尾图
```

### 正文样式

| 项 | 值 |
|---|---|
| 字号 | 15px |
| 行高 | 2.0 |
| 正文色 | `#3f3f3f` |
| 段落 | 每段独立内联样式，不依赖全局 CSS |

所有样式必须**逐段内联**写进标签的 `style` 属性。公众号会剥离 `<style>` 块和 class。

工作目录按篇建：`<工作区>/<主题>-wechat/`，内含：

- `body.html`（逐段内联样式的正文）
- `cover.html`（900×383 封面源）
- `assets/`（guide.png、end.png、fig*.png、code-*.png、封面图）

### 标题

- 公众号标题 ≤32 字，超出会直接报错，不会静默截断。
- 主站标题可以和公众号不同，但要表达同一件事。

### 原文链接

草稿的 `content_source_url` 指向主站文章地址，文末加一句引导：

> 文中的代码片段在主站可以直接复制，配图也是完整尺寸。点文末「阅读原文」即可查看。

---

## 七、投草稿流程

用 `wechat-draft-porter` skill：

```bash
python3 /Users/wangyuancun/.trae-cn/skills/wechat-draft-porter/scripts/wechat_draft_api.py \
  --html body.html --title "标题" --cover assets/封面_900x383.png
```

- **只建草稿，绝不发布。**
- 正文图片必须是本地文件，脚本会自动上传并替换为 `mmbiz.qpic.cn` 链接。
- 改已有草稿用 `--update`（按标题原地更新），**必须先征得用户同意**。
- 凭证在 `~/.config/wechat-mp-draft/config.json`，不要读取、打印或写进任何产物。

常见报错见该 skill 的 `SKILL.md`，主要是出口 IP 白名单（`40164`/`61004`）和 token 过期（`40001`/`42001`）。

---

## 八、发布与核验清单

主站发布后逐条核验，不要只看构建成功就报告完成：

- [ ] `https://wangyuancun.com/blog/<slug>/` 返回 200
- [ ] 文章出现在 `/blog/` 列表
- [ ] 进入系列页（若配了 `series`），序号正确
- [ ] 首页精选是否更新（若 `featured: true`）
- [ ] 封面与正文配图全部加载正常
- [ ] 文末「在公众号阅读」入口指向正确的 `wechatUrl`
- [ ] 移动端宽度下无横向溢出

---

## 九、已知坑与解法

| 问题 | 解法 |
|---|---|
| `git push` 超时 | DNS 解析到不可用 IP。用 `git -c http.version=HTTP/1.1 -c http.curloptResolve=github.com:443:140.82.112.4 push origin main`。可用 IP：`140.82.112.4`、`140.82.113.4`、`140.82.114.4` |
| `git clone` 报 HTTP2 framing layer | 同上，加 `http.version=HTTP/1.1`，并对 promisor fetch 也生效 |
| 沙箱拒绝 `cp`/`rm` 到站点目录 | 改用 Python `shutil.copy2`，或删除文件用专用删除工具 |
| 本机 `npm run build` 卡死 | Node 24 + Astro 5 已知问题，不要本地构建，交给 CI |
| 预约文章不显示 | 属预期。等定时构建，或推一次 main |
| 公告永远显示第一篇 | 公告取系列最新一篇，需正确设置 `series` 与 `seriesOrder` |
| 代码块在公众号被压成一段 | 全部转 PNG，见第五节 |
| 长路径断在文件名中间 | 改成独立卡片，路径在目录边界换行 |
| 草稿投递后图片丢失 | 用了外链图片。必须用本地文件 |

---

## 十、工具清单

| 工具 | 位置 | 用途 |
|---|---|---|
| 公众号草稿投递 | `~/.trae-cn/skills/wechat-draft-porter/scripts/wechat_draft_api.py` | 建草稿、传图 |
| 公众号排版规范 | `~/.trae-cn/skills/wechat-mp-article/` | 排版方法论与模板 |
| 公众号配图 | `~/.trae-cn/skills/wechat-illustrator/` | 封面与插图生成 |
| 去 AI 味 | `~/.trae-cn/skills/humanizer-zh/` | 润色已有文本 |
| archify | `/tmp/archify-src/archify/`（临时） | 布局验证器可单独取用 |

---

## 十一、交付时的报告方式

- 先说结论，再说做了什么。
- 每条核验结果给具体状态（HTTP 码、页面路径），不要写"应该没问题"。
- 失败或未验证的部分，明确标注"未核实"，不要含糊。
- 涉及用户决策的（标题、语言、是否发布），停下来问，不要替用户决定。
