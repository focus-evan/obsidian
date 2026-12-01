---
type: codex-session
domain: rag-production
project: D:\Evan\Files\kd_demo; D:\Evan\Codes\s-ai-agent
status: limited-production-release
source_session: 01a22510-147f-7ca2-94d8-1df9451f53aa
source_rollout: 2026-11-29T02-09-00-tTZg-qwen_sft_dpo_dto_course_rag_html_analysis.md
artifact_path: C:\Users\bzsj_\Documents\ChatGPT\宝藏AI\outputs\kd-demo-qdrant-full-20261129\full_version_verification.json
commit: not-recorded
validation: 38,191点逐点对账、三节点检索及接口权限验收；真实管理员浏览器未复测
deployed: admin-free-and-card-chat-only
next_action: 真实账号引用权限回归、Chunk质量整改
created: 2026-12-01
updated: 2026-12-01
tags:
  - rag/production
  - qdrant/verified
---
# kd_demo全量Qdrant与生产RAG切换

## 事实

- 日期：2026-11-30（北京时间）；来源：session `01a22510-147f-7ca2-94d8-1df9451f53aa`及对应rollout；项目路径：`D:\Evan\Files\kd_demo`、`D:\Evan\Codes\s-ai-agent`。
- CPU向量化32,230个唯一文本，专用Qdrant版本`v20261129`写入38,191点（证据25,116、参考13,075），逐点摘要与归属回查。产物：`C:\Users\bzsj_\Documents\ChatGPT\宝藏AI\outputs\kd-demo-qdrant-full-20261129\full_version_verification.json`。
- 首轮只读版本之后，管理员自由问答和卡片问答接入新库优先、旧库回退；普通用户、专项、实时及弱命中保持原路径。旧集合保留。三生产节点检索题与未登录/无效令牌接口检查通过，未用真实管理员浏览器会话做最终联调。

## 推断

- 全量点位对账证明数据已装入新版本，仍不能推断其语义Chunk、标签和教师判断标准全部合格；线上路由只对明确范围生效。

## 行动项

- [ ] 用真实有权账号验证检索、引用原文与权限边界，并保留旧库回滚演练。
- [ ] 新规范Chunk/标签先在影子版本验收，避免直接覆写已运行集合。
