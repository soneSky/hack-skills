# HACK.SKILLS — Code Wiki

> 本文档是对 `yaklang/hack-skills` 仓库的结构化代码 Wiki，覆盖项目整体架构、主要模块职责、关键类与函数说明、依赖关系以及项目运行方式。
>
> 仓库定位：面向 AI Agent 的安全攻防技能知识库（Agent Skills Knowledge Base），横跨 14 个安全领域、101 个深度技能，服务于漏洞赏金、渗透测试、CTF 竞赛与授权安全研究。

---

## 目录

1. [项目概述](#1-项目概述)
2. [整体架构](#2-整体架构)
3. [目录结构总览](#3-目录结构总览)
4. [主要模块职责](#4-主要模块职责)
5. [技能内容模型（三层路由）](#5-技能内容模型三层路由)
6. [关键类与函数说明](#6-关键类与函数说明)
7. [数据流与构建管线](#7-数据流与构建管线)
8. [依赖关系](#8-依赖关系)
9. [项目运行方式](#9-项目运行方式)
10. [部署与分发](#10-部署与分发)
11. [设计原则与约束](#11-设计原则与约束)

---

## 1. 项目概述

**HACK.SKILLS** 是 Yaklang 生态下面向 AI Agent 的渗透/安全攻防技能库。它不是外部资料的镜像仓库，而是一个**面向 Agent 的蒸馏层（Distillation Layer）**，将公开安全知识（PayloadsAllTheThings、hacktricks、ctf-wiki 等）提炼为可路由、可组合、可审查的技能文档。

### 核心特征

| 维度 | 说明 |
|---|---|
| **内容形态** | 每个技能为一个目录，统一为 `skills/{semantic-identifier}/SKILL.md`，可附带补充文档（`SCENARIOS.md`、`*_MATRIX.md` 等） |
| **路由模型** | 三层：Master Entry（总路由）→ Category Entry（分类路由）→ Deep Topic（深度专题），按需下钻 |
| **分发渠道** | 三种视图同步：静态 Web UI（GitHub Pages）、GitHub 源码、AES-256 加密 ZIP（CDN） |
| **技术栈** | 前端纯静态（原生 HTML/CSS/JS，零依赖）；构建脚本用 Yak 语言；CI/CD 基于 GitHub Actions |
| **许可证** | MIT |

### 在线站点

- **Web UI**: <https://skills.hackbenchmark.com>
- **GitHub**: <https://github.com/yaklang/hack-skills>
- **加密 ZIP（主 CDN）**: <https://oss-qn.yaklang.com/hack-skills/latest/hack-skills.zip>

---

## 2. 整体架构

项目采用「**内容（Markdown）+ 构建（Yak 脚本）+ 呈现（静态前端）+ 分发（CI/CD）**」四层分离架构。

```
┌─────────────────────────────────────────────────────────────────┐
│                        内容层 (skills/)                          │
│   101 个 skill 目录  ·  SKILL.md (frontmatter + 攻击手册)        │
│   补充文档: SCENARIOS.md / *_MATRIX.md / *_COOKBOOK.md ...       │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 读取 / 校验
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      构建层 (scripts/)                           │
│   build-skills-index.yak  → site/data/skills.json  (前端索引)    │
│   build-hack-skills-zip.yak → hack-skills.zip (AES-256 加密包)   │
└───────────────────────────┬─────────────────────────────────────┘
                            │ 产物
              ┌─────────────┴──────────────┐
              ▼                            ▼
┌──────────────────────────┐  ┌──────────────────────────────────┐
│   呈现层 (site/)         │  │         分发层 (CDN/OSS)          │
│  纯静态前端              │  │  hack-skills.zip + version.txt    │
│  index.html + 4 个 JS    │  │  + .sha256 (主/备 CDN 镜像)       │
│  + skills.json 数据      │  │                                   │
└────────────┬─────────────┘  └───────────────────────────────────┘
             │
             ▼
   GitHub Pages → skills.hackbenchmark.com
```

### 数据契约

- **`site/data/categories.yaml`**：分类映射的**单一真相源（Single Source of Truth）**。任何新增 skill 目录必须在此登记，否则构建脚本报错。
- **`site/data/skills.json`**：由构建脚本生成的索引，schema 为 `hack-skills-index/v1`，是前端唯一的运行时数据源。

---

## 3. 目录结构总览

```
hack-skills/
├── skills/                          # 内容层：101 个技能目录
│   ├── hack/                        #   P0 总路由入口
│   │   └── SKILL.md
│   ├── recon-for-sec/               #   P1 分类路由（侦察）
│   ├── api-sec/                     #   P1 分类路由（API）
│   ├── auth-sec/                    #   P1 分类路由（认证）
│   ├── injection-checking/          #   P1 分类路由（注入）
│   ├── file-access-vuln/            #   P1 分类路由（文件）
│   ├── business-logic-vuln/         #   P1 分类路由（业务逻辑）
│   ├── xss-cross-site-scripting/    #   P2 深度专题
│   │   ├── SKILL.md
│   │   ├── SCENARIOS.md
│   │   └── ADVANCED_XSS_TRICKS.md
│   ├── sqli-sql-injection/
│   │   ├── SKILL.md
│   │   ├── SCENARIOS.md
│   │   └── SQLMAP_ADVANCED.md
│   └── ... (共 101 个 skill 目录)
│
├── site/                            # 呈现层：静态站点
│   ├── index.html                   #   单页入口（hero + install + browse）
│   ├── CNAME                        #   GitHub Pages 自定义域名
│   ├── assets/
│   │   ├── css/style.css            #   全部样式（含主题变量）
│   │   ├── js/
│   │   │   ├── app.js               #   主逻辑（渲染/路由/安装命令）
│   │   │   ├── search.js            #   加权模糊搜索引擎
│   │   │   ├── effects.js           #   主题切换/复制/Toast
│   │   │   └── matrix.js            #   环境背景 dot grid
│   │   └── img/                     #   favicon / hero banner / icons
│   └── data/
│       ├── categories.yaml          #   ★ 分类真相源（人工维护）
│       └── skills.json              #   ★ 构建产物（前端消费）
│
├── scripts/                         # 构建层：Yak 语言脚本
│   ├── build-skills-index.yak       #   生成 skills.json
│   └── build-hack-skills-zip.yak    #   生成加密 ZIP
│
├── .github/workflows/               # CI/CD
│   ├── deploy-pages.yml             #   Pages 构建部署
│   └── upload-hack-skills.yml       #   加密 ZIP 上传 OSS
│
├── assets/
│   └── readme-hero-banner.jpg       # README 头图
│
├── README.md                        # 英文说明
├── README_CN.md                     # 中文说明
├── LICENSE                          # MIT
└── .gitignore
```

---

## 4. 主要模块职责

### 4.1 内容模块（`skills/`）

仓库的核心资产。每个 skill 是一个独立目录，遵循统一约定：

| 文件 | 职责 |
|---|---|
| `SKILL.md` | **必选**。技能主文档，含 YAML frontmatter（`name` / `description`）+ 攻击手册正文 |
| `SCENARIOS.md` | 可选。场景化索引，提供真实 CVE/边界条件案例 |
| `*_MATRIX.md` / `*_COOKBOOK.md` / `*_CHEATSHEET.md` | 可选。方法矩阵、payload 速查、技术清单等补充资料 |

**SKILL.md frontmatter 示例**：

```yaml
---
name: hack
description: >-
  Entry P0 primary router for HackSkills. Use when the task involves web
  application testing, API security assessment, recon, vulnerability triage...
---
```

frontmatter 中的 `name` 与 `description` 是构建脚本提取元数据的来源，也是前端搜索/展示的字段。

### 4.2 构建模块（`scripts/`）

两个 Yak 脚本负责把 `skills/` 转换为可消费的产物。

| 脚本 | 输入 | 输出 | 用途 |
|---|---|---|---|
| [build-skills-index.yak](file:///workspace/scripts/build-skills-index.yak) | `skills/*/SKILL.md` + `categories.yaml` | `site/data/skills.json` | 前端索引 |
| [build-hack-skills-zip.yak](file:///workspace/scripts/build-hack-skills-zip.yak) | `skills/**/*.md` + `--version` | `hack-skills.zip`（AES-256） | 离线加密分发 |

### 4.3 呈现模块（`site/`）

纯客户端静态站点，**零后端、零追踪、零外部 JS 依赖**。

| 文件 | 职责 |
|---|---|
| [index.html](file:///workspace/site/index.html) | 页面骨架：provenance bar / hero / install tabs / browse toolbar / sidebar / cards / footer / ZIP modal |
| [assets/js/app.js](file:///workspace/site/assets/js/app.js) | 主控逻辑：加载 skills.json、渲染卡片、分类侧栏、双搜索框同步、URL hash 路由、安装命令生成 |
| [assets/js/search.js](file:///workspace/site/assets/js/search.js) | 加权模糊搜索引擎：字段限定语法、子串/子序列评分、高亮 |
| [assets/js/effects.js](file:///workspace/site/assets/js/effects.js) | 主题切换（light/dark/system）、全局复制、Toast 反馈 |
| [assets/js/matrix.js](file:///workspace/site/assets/js/matrix.js) | 环境背景 dot grid 画布（主题感知、零持续 CPU） |
| [assets/css/style.css](file:///workspace/site/assets/css/style.css) | 全部样式，含 CSS 变量主题系统 |

### 4.4 分发模块（`.github/workflows/`）

| Workflow | 触发 | 产物 | 目标 |
|---|---|---|---|
| [deploy-pages.yml](file:///workspace/.github/workflows/deploy-pages.yml) | push `main`（skills/site/scripts 变更）或手动 | Pages artifact（含 skills.json） | GitHub Pages |
| [upload-hack-skills.yml](file:///workspace/.github/workflows/upload-hack-skills.yml) | push `main`（skills/scripts 变更）或手动 | AES-256 加密 ZIP + version.txt + sha256 | 阿里云 OSS（双 CDN 镜像） |

---

## 5. 技能内容模型（三层路由）

仓库设计目标不是把所有零碎技巧暴露成入口，而是把 loader 真正需要看到的入口压缩为三层。

| 层级 | Tier | 角色 | 推荐暴露 | 数量 | 代表 |
|---|---|---|---|---|---|
| Master Entry | `master` (P0) | 全局路由、阶段判断、跨类别切换 | 优先暴露 | 1 | [hack](file:///workspace/skills/hack/SKILL.md) |
| Category Entry | `category` (P1) | 按攻击面分流到稳定专题族 | 优先暴露 | 6 | [recon-for-sec](file:///workspace/skills/recon-for-sec/SKILL.md)、[api-sec](file:///workspace/skills/api-sec/SKILL.md) 等 |
| Deep Topic | `deep` (P2) | 完整攻击手册与执行细节 | 按需加载 | 94 | [xss-cross-site-scripting](file:///workspace/skills/xss-cross-site-scripting/SKILL.md) 等 |

### Tier 推断规则

在 [build-skills-index.yak](file:///workspace/scripts/build-skills-index.yak#L205-L216) 的 `inferTier()` 中实现：

1. 优先查 `categories.yaml` 的 `tier_overrides` 显式声明
2. `hack` → `master`
3. 名字以 `-sec` 结尾 → `category`
4. 其他 → `deep`

`tier_overrides` 在 [categories.yaml](file:///workspace/site/data/categories.yaml#L230-L237) 中显式列出了全部 7 个路由型 skill（1 master + 6 category）。

### 18 个安全分类

由 `categories.yaml` 定义，`order` 字段决定主页展示顺序：

| order | id | 名称 | skill 数 |
|---|---|---|---|
| 1 | recon | Reconnaissance & Methodology | 3 |
| 2 | api | API Security | 5 |
| 3 | auth | Authentication & Authorization | 6 |
| 4 | injection | Injection Attacks | 19 |
| 5 | file | File & Path Attacks | 3 |
| 6 | logic | Business Logic & Session | 8 |
| 7 | advweb | Advanced Web Security | 10 |
| 8 | infra | Infrastructure & Network | 7 |
| 9 | linux | Linux & Container Security | 5 |
| 10 | windows | Windows & Active Directory | 7 |
| 11 | macos | macOS Security | 2 |
| 12 | mobile | Mobile Security | 3 |
| 13 | pwn | Binary Exploitation (Pwn) | 8 |
| 14 | re | Reverse Engineering | 4 |
| 15 | crypto | Cryptography Attacks | 5 |
| 16 | blockchain | Blockchain & Smart Contract | 2 |
| 17 | ai | AI/ML & LLM Security | 2 |
| 18 | forensics | Forensics & Steganography | 3 |

---

## 6. 关键类与函数说明

### 6.1 构建脚本（Yak）— [build-skills-index.yak](file:///workspace/scripts/build-skills-index.yak)

#### `inferTier(skill_id)` → `string`

推断 skill 的 tier 等级。逻辑顺序：`tier_overrides` 显式声明 → `hack` 为 master → `-sec` 后缀为 category → 其余为 deep。

#### `parseFrontmatter(content)` → `(name, description, ok)`

解析 `SKILL.md` 顶部的 YAML frontmatter。实现上按字节级行扫描重组，规避 Yak 字符串切片在 UTF-8 多字节字符（如箭头、em dash）上的偏移量与 rune count 不一致问题。返回 frontmatter 中的 `name` 与 `description`。

#### `countLines(text)` → `int`

计算文本行数（按 `\n` 分割）。

#### `collectExtraDocs(skill_dir, project_root_p)` → `[]map`

收集 skill 目录下除 `SKILL.md` 外的所有 `.md` 补充文档，返回每个文档的 `name` / `lines` / `size` / `path` 元数据。

#### 主流程

1. 读取 `categories.yaml`，构建 `skill → category` 反向映射，校验分类内 skill 唯一性
2. 枚举 `skills/` 真实子目录
3. **双向一致性校验**：磁盘目录 ⇔ `categories.yaml` 声明，`--strict` 模式下不一致则失败
4. 逐个解析 `SKILL.md` frontmatter + 统计行数 + 收集补充文档
5. 按分类顺序组装最终 JSON（`schema: hack-skills-index/v1`）
6. 写出 `skills.json`，并回环验证（reload + 校验 `totalSkills`）

### 6.2 构建脚本（Yak）— [build-hack-skills-zip.yak](file:///workspace/scripts/build-hack-skills-zip.yak)

#### 关键常量

```yak
DEFAULT_PASSWORD = "hack-skills"   // 公开常量，仅用于反 AV 误报，非访问控制
```

#### 主流程

1. 递归扫描 `skills/`，仅收集 `.md` 文件（排除 `.DS_Store` / `Thumbs.db` / `.gitkeep`）
2. 注入根级 `version.txt` manifest（作为 yaklang `thirdparty_bin` 的 `IsInstalled` 锚点）
3. 调用 `zip.CompressRawWithPassword(files, password, zip.AES256)` 进行 AES-256 加密压缩
4. **三重回环验证**：
   - 用正确密码解压样本文件，校验内容一致
   - 用正确密码解压 `version.txt`，校验内容等于 `--version` 入参
   - 用错误密码尝试解压，必须失败

### 6.3 前端搜索引擎 — [search.js](file:///workspace/site/assets/js/search.js)

暴露为全局 `window.HackSkillsSearch`，提供 4 个方法。

#### `parseQuery(raw)` → `object`

将原始查询字符串解析为结构化查询对象：

```js
{
  raw,           // 原始字符串
  free: [],      // 自由 token（用于 fuzzy 评分）
  category,      // category:xxx 限定
  tier,          // tier:xxx 限定（支持 P0/P1/P2 别名）
  idFilter,      // id:xxx 限定
  nameFilter,    // name:xxx 限定
  lines          // { op, value } 行数过滤（支持 >,<,>=,<=,=）
}
```

支持的字段限定语法：`category:auth` / `cat:auth` / `tier:deep` / `tier:p2` / `lines:>200` / `id:xss-cross` / `name:xss`。

#### `tokenScore(needle, haystack, allowSubseq)` → `number`

子串/子序列模糊评分：
- 完全匹配 → 1.0
- 前缀匹配 → 0.92
- 子串匹配（越靠前越高） → 0.7 - idx/200
- 子序列匹配（仅短字段 + needle 长度 ≥ 3 时启用） → 0.30 + 0.40 × (needle/haystack)

#### `search(skills, queryStr)` → `{ query, results }`

主搜索函数。流程：
1. 硬过滤（tier/category/id/name/lines qualifier）
2. 加权 fuzzy 评分（name×5, id×4, category×3, description×2, extraDocs×1）
3. tier 偏好加权（master +0.5, category +0.2，让路由型靠前）
4. 有自由 token 时按分数降序，无自由 token 时保留分类默认顺序

#### `highlight(text, tokens)` → `string`

将匹配 token 用 `<mark>` 包裹（先 HTML 转义，再按长度倒序正则替换，避免短 token 抢先匹配）。

### 6.4 前端主控 — [app.js](file:///workspace/site/assets/js/app.js)

#### `state`（应用状态）

```js
{
  raw,              // skills.json 原始对象
  skills: [],       // 扁平化的所有 skill
  categories: [],   // 分类列表
  activeCategory,   // null = all
  activeTier,       // "all" | "master" | "category" | "deep"
  query,            // 搜索词
  githubRepo,       // 用于生成 blob/raw URL
  githubBranch
}
```

#### 关键函数

| 函数 | 职责 |
|---|---|
| `bootstrap()` | 数据加载后初始化：渲染 hero/marquee/侧栏，绑定搜索/快捷键/hash 路由/install/ZIP modal |
| `renderHero()` | 填充版本号、skill 数、分类数、行数、构建时间到 hero 与 footer |
| `pickFeaturedSkills()` | 选取跑马灯 chip：所有 master + category + 每分类行数最多的 deep |
| `renderCategoryNav()` | 渲染分类侧栏（"All skills" + 18 个分类按钮） |
| `rerender()` | 主渲染入口：把 activeCategory/activeTier 拼成 qualifier 注入 query，调用 `HackSkillsSearch.search`，按是否有自由 token 决定分类分节渲染或扁平渲染 |
| `renderCard(skill, tokens)` | 渲染单张 skill 卡片（tier 标签、分类、标题、id、描述高亮、行数、安装命令） |
| `applyQuery(v, src)` | 双搜索框（hero + toolbar）双向同步 + 80ms debounce |
| `applyHashState()` / `syncHash()` | URL hash 路由（`#category=auth&tier=deep&q=xss`），支持深链接 |
| `bindKeyboard()` | 快捷键：`/` 聚焦搜索、`Esc` 清空、`1-9` 选分类、`0` 选全部 |
| `openZipModal()` / `fetchZipVersion()` | ZIP 下载弹框 + 异步拉取 `version.txt`（主 CDN 失败回退备用 CDN） |

#### `buildInstallSnippet(skill)` → `string`

生成 per-skill 安装命令：`npx skills add yaklang/hack-skills/<skill-id>`。

### 6.5 前端效果 — [effects.js](file:///workspace/site/assets/js/effects.js)

暴露为全局 `window.HackSkillsFx`。

| 函数 | 职责 |
|---|---|
| `applyTheme(pref)` | 应用主题（light/dark/system），设置 `data-theme` 属性 |
| `cycle()` | 主题循环：system → light → dark → system |
| `copyText(text)` | 复制到剪贴板（优先 `navigator.clipboard`，回退 `execCommand`） |
| `showToast(msg)` | 1.4s 短暂 Toast 反馈 |
| `bindGlobalCopy()` | 委托监听所有 `[data-copy-target]` / `[data-copy-text]` 元素的点击复制 |

### 6.6 前端背景 — [matrix.js](file:///workspace/site/assets/js/matrix.js)

在 `#ambient-canvas` 上绘制环境 dot grid。设计原则：极克制、跟随主题（读取 `--grid-dot` CSS 变量）、零帧动画（仅 resize / 主题变化时重绘）。通过 `MutationObserver` 监听 `data-theme` 属性变化触发重绘。

---

## 7. 数据流与构建管线

### 7.1 skills.json 数据流

```
skills/*/SKILL.md  ──┐
                      │  frontmatter 解析 (name/description)
                      │  行数统计 + 补充文档收集
site/data/categories.yaml ──┤  双向一致性校验 (目录 ⇔ 声明)
                      │  tier 推断 (inferTier)
                      ▼
               scripts/build-skills-index.yak
                      │
                      ▼
            site/data/skills.json (schema: hack-skills-index/v1)
                      │
                      ▼
            site/assets/js/app.js (fetch + 渲染)
```

### 7.2 skills.json Schema

```jsonc
{
  "schema": "hack-skills-index/v1",
  "version": "YYYYMMDD-shortsha",
  "commit": "abc1234",
  "buildTime": "2026-04-29T06:12:56Z",
  "totalSkills": 101,
  "totalCategories": 18,
  "totalLines": 28000,        // 累计行数
  "totalSize": 1200000,       // 累计字节数
  "tierCounts": { "master": 1, "category": 6, "deep": 94 },
  "githubRepo": "yaklang/hack-skills",
  "githubBranch": "main",
  "categories": [ /* 按 order 排序，含 skills 数组 */ ],
  "skills": [ /* 扁平化的全部 skill 元数据 */ ]
}
```

每个 skill 元数据包含：`id` / `name` / `description` / `category` / `tier` / `skillLines` / `skillSize` / `extraDocs[]` / `extraLines` / `totalLines` / `path` / `blobUrl` / `rawUrl`。

### 7.3 加密 ZIP 数据流

```
skills/**/*.md  ──→  递归收集 (仅 .md)
                ──→  注入 version.txt manifest
                ──→  zip.CompressRawWithPassword(AES-256, "hack-skills")
                ──→  三重回环验证
                ──→  hack-skills.zip
                ──→  OSS 上传 (latest/ + versioned/)
                ──→  HEAD 验证 (OSS 直连 + 双 CDN)
                ──→  端到端下载校验 (sha256 + 公开密码解压)
```

---

## 8. 依赖关系

### 8.1 运行时依赖（前端）

**零外部依赖**。前端使用原生 HTML/CSS/JavaScript，无 npm 包、无构建步骤、无 CDN 引用。所有 JS 通过 `<script defer>` 加载，相互通过全局对象通信：

- `window.HackSkillsSearch`（search.js 暴露，app.js 消费）
- `window.HackSkillsFx`（effects.js 暴露，app.js 消费）

### 8.2 构建时依赖

| 依赖 | 用途 | 版本 |
|---|---|---|
| **Yak 引擎** | 执行 `.yak` 构建脚本 | `1.4.7-alpha0428-1`（CI 固定） |
| Yak stdlib | `cli` / `file` / `filesys` / `yaml` / `json` / `zip` / `log` / `str` / `time` / `os` | 随 Yak 引擎 |

Yak 引擎在 CI 中从 `https://yaklang.oss-accelerate.aliyuncs.com/yak/<version>/yak_linux_amd64` 下载。

### 8.3 CI/CD 依赖

| 依赖 | 用途 |
|---|---|
| GitHub Actions (`ubuntu-22.04`) | 运行环境 |
| `actions/checkout@v4` | 检出代码 |
| `actions/upload-pages-artifact@v3` | 上传 Pages 产物 |
| `actions/deploy-pages@v4` | 部署 Pages |
| `actions/upload-artifact@v4` | 上传 ZIP 构建产物 |
| 阿里云 OSS（bucket: `yaklang`） | 加密 ZIP 存储 |
| OSS Secrets (`OSS_KEY_ID` / `OSS_KEY_SECRET`) | OSS 上传凭证 |

### 8.4 模块间依赖图

```
categories.yaml ──被读取──> build-skills-index.yak
skills/*/SKILL.md ─被读取──┘            │
                                         ▼
                                   skills.json ──被消费──> app.js ──调用──> search.js
                                                                        ──调用──> effects.js
                                                                        ──调用──> matrix.js

skills/**/*.md ──被读取──> build-hack-skills-zip.yak ──产物──> hack-skills.zip
```

### 8.5 姊妹项目（外部生态）

| 项目 | 站点 | 关系 |
|---|---|---|
| Yak Skills | skills.yaklang.io | Yaklang 编程 + 热加载技能库，HackSkills 发现需定制工具时切换过去 |
| yaklang-ai-training-materials | GitHub | 更复杂的 Yak 代码与 stdlib 实战 |
| hackbenchmark.com | — | AI Agent 对抗真实 Web 漏洞的 Benchmark |

---

## 9. 项目运行方式

### 9.1 作为知识库安装（终端用户）

```bash
# 推荐：一键安装全部技能
npx skills add yaklang/hack-skills

# 单个技能
npx skills add yaklang/hack-skills/<skill-id>

# 直接拉取原始 SKILL.md
curl -fsSL https://raw.githubusercontent.com/yaklang/hack-skills/main/skills/hack/SKILL.md

# 本地克隆作为知识库
git clone https://github.com/yaklang/hack-skills.git
cd hack-skills
```

### 9.2 本地预览静态站点

`site/` 是纯静态站点，无需构建。直接用任意静态服务器即可预览（但需要先生成 `skills.json`，否则前端会显示加载错误）。

#### 方式 A：已有 skills.json 时直接预览

```bash
cd site
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000/
```

#### 方式 B：从零构建 skills.json + 预览

需要先安装 Yak 引擎（<https://yaklang.io>），然后：

```bash
# 1. 构建 skills.json
yak scripts/build-skills-index.yak \
  --skills-dir skills \
  --categories site/data/categories.yaml \
  --output site/data/skills.json \
  --version "local-dev" \
  --commit "local" \
  --github-repo "yaklang/hack-skills" \
  --github-branch "main"

# 2. 启动静态服务
cd site && python3 -m http.server 8000
```

> `--strict` 标志在 CI 中默认开启，本地调试可省略以跳过分类一致性硬校验。

### 9.3 本地构建加密 ZIP

```bash
yak scripts/build-hack-skills-zip.yak \
  --src skills \
  --output hack-skills.zip \
  --password hack-skills \
  --version "local-dev"

# 解压验证
7z x -phack-skills hack-skills.zip
```

### 9.4 使用入口建议

按三层路由推荐顺序使用：

1. **总入口** [hack](file:///workspace/skills/hack/SKILL.md)：新目标、未知攻击面时优先加载，做全局路由
2. **分类入口**（如 `recon-for-sec` / `api-sec` / `auth-sec`）：按攻击面分流
3. **深度专题**（如 `xss-cross-site-scripting`）：按需下钻完整攻击手册

技能选择速查表见 [README.md 的 Skill Selection Guide](file:///workspace/README.md#L297)（按"现象 → 推荐入口"映射）。

---

## 10. 部署与分发

### 10.1 GitHub Pages 部署（[deploy-pages.yml](file:///workspace/.github/workflows/deploy-pages.yml)）

触发条件：push 到 `main` 且 `skills/` / `site/` / `scripts/build-skills-index.yak` / workflow 自身有变更，或手动 `workflow_dispatch`。

流程：
1. Checkout（fetch-depth=1）
2. 计算构建元数据：`version = YYYYMMDD(Asia/Shanghai)-shortSha`
3. 下载 Yak 引擎（带 3 次重试）
4. 运行 `build-skills-index.yak --strict` 生成 `skills.json`
5. Sanity check：验证 `schema` / `hack-skills-index/v1` / `totalSkills` 字段存在
6. Sanity check `site/` 目录完整性
7. `actions/upload-pages-artifact` 上传 `site/` 为 `github-pages` artifact
8. `actions/deploy-pages` 部署到 `github-pages` 环境

并发控制：`concurrency.group: pages`，`cancel-in-progress: false`（避免半部署状态）。

自定义域名通过 [site/CNAME](file:///workspace/site/CNAME)（`skills.hackbenchmark.com`）配置。

### 10.2 加密 ZIP 分发（[upload-hack-skills.yml](file:///workspace/.github/workflows/upload-hack-skills.yml)）

触发条件：push 到 `main` 且 `skills/` / `scripts/build-hack-skills-zip.yak` / workflow 自身有变更，或手动。

流程：
1. Checkout + 计算版本元数据
2. 下载 Yak 引擎
3. 运行 `build-hack-skills-zip.yak` 生成 AES-256 加密 ZIP（`file` 命令校验含 `AES`）
4. 计算 SHA-256，生成 `version.txt`
5. **自检解压**：公开密码正向解压 + 错误密码反向验证（必须失败）
6. 上传 OSS（4 个对象：`latest/zip`、`latest/version.txt`、`versioned/zip`、`versioned/zip.sha256`）
7. **多域名 HEAD 验证**：OSS 直连 + `oss-qn.yaklang.com` + `aliyun-oss.yaklang.com`，每个域名 × 4 路径，最多 6 次重试（应对 CDN 缓存延迟）
8. **跨域名内容一致性校验**：`version.txt` 与 `sha256` 三处必须对得上
9. **端到端实下载**：从主 CDN 拉 ZIP，校验字节级 sha256 + 公开密码解压

#### 关于 ZIP 密码

ZIP 采用 **AES-256** 加密，密码是**公开常量** `hack-skills`。

> **这不是访问控制**——任何人都能下载、任何人都能解压，密码在 README、网页版、workflow 和 CI 日志里都明示。它存在的唯一目的是绕过 AV / EDR / 浏览器内容扫描器对明文攻防 markdown 的启发式特征命中，避免文件在传输过程中被静默拦截或隔离。

| CDN | URL |
|---|---|
| 主 | <https://oss-qn.yaklang.com/hack-skills/latest/hack-skills.zip> |
| 备 | <https://aliyun-oss.yaklang.com/hack-skills/latest/hack-skills.zip> |
| 版本号 | <https://oss-qn.yaklang.com/hack-skills/latest/version.txt> |

### 10.3 三种分发视图对照

| 渠道 | 产物 | 适用场景 |
|---|---|---|
| **Web UI** | 静态站点（GitHub Pages） | 日常查阅、模糊搜索、分享链接、演示 |
| **GitHub 源码** | 原生 `SKILL.md` | diff 审阅、贡献 PR、离线深度阅读 |
| **加密 ZIP** | AES-256 ZIP（CDN） | 隔离网络、网速慢、AV 误报场景 |

三者每次 push `main` 同步刷新。

---

## 11. 设计原则与约束

### 11.1 内容设计原则

- 安全知识优先于花哨包装
- 内容可审查性优先于数量扩张
- 优先服务授权测试、合法研究与防御验证场景
- 目录名尽量让人一眼看出安全语义
- 不包含任何特定客户信息；所有内容均为通用教育性方法论

### 11.2 无害化 PoC 政策

技能文档教如何**证明**漏洞、在授权场景下取得访问权，而非提供唯一作用就是不可逆销毁数据或让目标下线的 payload。

| 边界 | 处理 |
|---|---|
| **移除/无害化** | 数据销毁（`DROP`/`TRUNCATE`/大范围 `DELETE`/`FLUSHALL`）、可用性销毁（`shutdown`/DoS）→ 替换为时间盲注或只读证明 |
| **保留** | 非破坏性访问原语：WebShell 写入、反弹 Shell、命令执行；只读侦察命令；防御加固片段 |

### 11.3 构建约束

- `categories.yaml` 是分类映射的**单一真相源**，新增 skill 目录必须登记
- `--strict` 模式（CI 默认）下，磁盘目录与 `categories.yaml` 不一致会直接失败
- `skills.json` 写出后做回环验证（reload + `totalSkills` 校验）
- 加密 ZIP 必须通过 `file` 命令的 AES 校验 + 三重回环解压验证
- CI 并发控制：`cancel-in-progress: false`，避免半部署状态

### 11.4 前端约束

- 纯客户端、零后端、零追踪
- 零外部 JS 依赖（无 npm、无 CDN）
- 主题系统支持 light/dark/system 三态，避免 FOUC（内联早期主题应用脚本）
- 搜索引擎零依赖，支持字段限定语法与加权 fuzzy 评分

---

*本 Wiki 基于仓库当前快照生成，如需了解最新技能清单与行数统计，请参阅 [README.md](file:///workspace/README.md) 或访问 <https://skills.hackbenchmark.com>。*
