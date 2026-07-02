# Project Agent Instructions

## Fork Branch Workflow

- Keep `master` clean and aligned with `origin/master`; do not put local RSS source enhancements on `master`.
- For each RSS source or classification task, create a new branch from clean `master` using `codex/<task-name>`.
- Keep `local/rss-sources` as the long-lived local aggregation branch for personal RSS source enhancements.
- After a task branch is validated, merge it into `local/rss-sources`; do not merge local-only source changes back to `master` unless explicitly requested.
- Before starting RSS source work, confirm `git status --short --branch` and avoid carrying unrelated dirty files into the task branch.

## RSS Data Ownership And Backup

- The user's actual subscribed RSS feed list is stored in plugin settings at `settings.feeds`.
- In the default metadata mode, back up:
  - `<vault>/.obsidian/plugins/rss-dashboard/data.json`
- If Metadata Storage is configured to a vault location, back up:
  - `<vault>/.rss-dashboard-data/data.json`
  - `<vault>/.rss-dashboard-data/feeds/` when feed shards are enabled
- `src/discover/discover-feeds.json` is only the built-in Discover catalog. It is not the user's personal subscription source of truth.

## Discover Classification Model

- The plugin's Discover category tree is:
  - `domain -> subdomain -> area -> topic`
- Use `area` as the main reading classification for AI feeds.
- Use Chinese labels for AI reading categories.
- Use `tags` only for maintenance metadata such as source, feed type, language, and resolution status. Do not use `tags` as the primary reading taxonomy.

## AI Taxonomy

- AI-related sources should use `domain = ["AI"]`.
- AI `subdomain` should be one of:
  - `AI应用`
  - `AI开发`
  - `AI研究`
  - `AI产业`
  - `AI治理`
- AI `area` should be one of:
  - `应用产品`
  - `编程工具`
  - `Agent自动化`
  - `模型动态`
  - `多模态创作`
  - `研究论文`
  - `基础设施`
  - `商业行业`
  - `安全治理`
  - `中文生态`
  - `提示词工作流`
  - `待分类`
- AI `topic` should use short Chinese labels such as:
  - `模型发布`
  - `产品更新`
  - `代码生成`
  - `MCP`
  - `智能体`
  - `视频生成`
  - `图像生成`
  - `语音音频`
  - `推理部署`
  - `评测基准`
  - `融资并购`
  - `政策监管`

## Source Import Rules

- AI HOT sources:
  - Preserve source metadata in `tags`, including `aihot` and the original source kind such as `rss`, `x_search`, `mp_account`, `web_list`, or `json_list`.
  - Only add a source when its RSS/Atom URL is known or verified.
  - Do not force unresolved AI HOT sources into `discover-feeds.json`; record them separately with `tags = ["unresolved"]` or in a report.
- BestBlogs sources:
  - Preserve `bestblogs` in `tags`.
  - AI-related feeds should follow the AI taxonomy above.
  - Non-AI feeds may use general Chinese domains such as `软件开发`, `产品设计`, `商业科技`, or `科学文化`.
- If a source cannot be reliably classified, use `area = ["待分类"]` and add `needs-classification` to `tags`.

## Validation Checklist

- `src/discover/discover-feeds.json` must parse as JSON.
- Feed URLs must be deduplicated after normalizing protocol, trailing slash, and fragment.
- Every Discover feed must include `domain`, `subdomain`, `area`, `topic`, and `tags`.
- AI feed `area` values must be Chinese and come from the AI area list above.
- Non-Nitter AI HOT RSS URLs should be checked as valid RSS/Atom before inclusion.
- Run `npm run build` before considering a source catalog change ready.
