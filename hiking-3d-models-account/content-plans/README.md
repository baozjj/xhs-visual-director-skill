# 内容策划方案归档

本目录按**年 / 月 / 日期**存放每一篇小红书图文的策划方案、提示词记录与生成图片。

## 目录命名规范

```text
content-plans/
└── YYYY/                    # 年份，如 2026
    └── MM/                  # 月份，两位数字，如 06
        └── YYYY-MM-DD/      # 发布日或策划日，如 2026-06-30
            ├── plan.md      # 图文策划主文档（从 templates/daily_plan_stub.md 复制）
            ├── caption.md   # 标题、正文、标签、评论引导（可选，可合并入 plan.md）
            └── images/      # 视觉确认图与最终交付图（生成图片时再创建）
```

## 文件职责

| 文件 | 内容 |
| --- | --- |
| `plan.md` | 选题判断、风格报告、页面结构、逐页提示词、自检清单 |
| `caption.md` | 发布文案（若与 plan 分开管理） |
| `images/` | `confirm-cover.png` 视觉确认图；`page-01.png` … 最终页图 |

## 创建新方案

```bash
# 示例：创建 2026 年 6 月 30 日的方案目录
mkdir -p content-plans/2026/06/2026-06-30
cp ../templates/daily_plan_stub.md content-plans/2026/06/2026-06-30/plan.md
```

或在 Cursor 中直接说明日期与主题，由 Agent 创建目录并填充 `plan.md`。

## 与账号规范的关系

- 策划前必读：[../README.md](../README.md)
- 选题分类参考：[../docs/content_categories.md](../docs/content_categories.md)
- 输出格式遵循：[../../templates/xhs_carousel_plan_template.md](../../templates/xhs_carousel_plan_template.md)

## 当前状态

目录已预建至 `2026/06/`，待填入具体日期方案。暂无已完成的单日策划文档。
