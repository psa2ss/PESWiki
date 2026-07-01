# PESWiki 规则配置

## 基本信息
- **Wiki 名称**: PESWiki — 电力电子系统知识库
- **根目录**: `E:\workbuddy\PESWiki`
- **原始资料目录**: `raw/`（只读，用户投放）
- **知识编译目录**: `wiki/`（LLM 编译维护）
- **默认分支**: `main`

## 三层分离结构

```
PESWiki/
├── raw/              ← 第一层：原始资料（只读，用户投放）
│   ├── paper-xxx.pdf
│   ├── article-xxx.md
│   └── notes-xxx.md
├── wiki/             ← 第二层：LLM 编译维护的知识层
│   ├── index.md      ← 内容目录索引
│   ├── log.md        ← 变更时间线日志
│   ├── entities/     ← 实体页面（人物、机构、产品等）
│   ├── concepts/     ← 概念页面（理论、技术、方法论等）
│   └── topics/       ← 主题综述页面
└── SCHEMA.md         ← 第三层：Wiki 规则配置文件（本文件）
```

## 页面命名规范
- 使用 `kebab-case`，如 `complex-frequency.md`
- 实体页前缀目录：`entities/`
- 概念页前缀目录：`concepts/`
- 主题页前缀目录：`topics/`

## Wiki 链接格式
- 使用 `[[relative-path]]` 格式，如 `[[concepts/complex-frequency]]`
- 跨层引用原始资料：`[[raw/Complex_Frequency.pdf]]`

## 知识质量标准
- **Never Hallucinate**：所有内容必须来源于 `raw/` 中的原始资料或明确标注的 AI 推理
- **Always Cite**：每个知识点必须标注来源 `[[raw/xxx]]`
- **Mark Conflicts**：不同来源对同一问题有不同说法时，用 `⚠️ 矛盾标注` 引用块标记
- **Incremental Updates**：更新已有页面时保留历史，追加新内容，在变更记录中注明

## .gitignore 规则
- `raw/` 目录不追踪（原始资料体积大，适合本地管理）
- `.workbuddy/` 目录不追踪（工具内部配置）

---

## 页面模板

以下为本 Wiki 所有页面的标准模板结构：

```markdown
# {页面标题}

> **类型**: entity | concept | topic | comparison
> **创建时间**: YYYY-MM-DD
> **最后更新**: YYYY-MM-DD
> **来源**: [[raw/source-file]]

## 摘要
{一段话概括核心内容}

## 详情
{详细内容，可包含多个子标题}

## 关联
- 相关实体: [[entities/xxx]], [[entities/yyy]]
- 相关概念: [[concepts/xxx]]
- 参见: [[topics/xxx]]

## 引用来源
- [1] [[raw/xxx]] — {引用说明}
- [2] [[raw/yyy]] — {引用说明}

## 变更记录
- YYYY-MM-DD: 初始创建，来源 [[raw/xxx]]
- YYYY-MM-DD: 更新 XXX 部分，来源 [[raw/yyy]]
```

### 模板字段说明

| 字段 | 说明 |
|------|------|
| **类型** | `entity`（实体）、`concept`（概念）、`topic`（主题综述）、`comparison`（对比分析） |
| **创建时间** | 页面首次创建日期 |
| **最后更新** | 最近一次修改日期 |
| **来源** | 促成本页面创建的原始资料路径 |
| **摘要** | 一段话概括，方便快速浏览和索引 |
| **详情** | 正文内容，按逻辑分子标题 |
| **关联** | 双向 wiki link，建立知识网络 |
| **引用来源** | 列出所有原始资料引用及说明 |
| **变更记录** | 按时间倒序记录每次修改 |

### 矛盾标注格式

当不同来源对同一问题存在分歧时：

```markdown
> ⚠️ **矛盾标注**: [[entities/xxx]] 与 [[entities/yyy]] 在 ZZZ 问题上有分歧：
> - 来源 A 认为 …
> - 来源 B 认为 …
> - 待验证方向：…
```
