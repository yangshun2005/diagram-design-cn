# ADR 0016：合并需要同一 head 的 Greptile 评分达到 4 或 5

**状态：** 已接受

## 背景

Greptile 在此审查 Pull Request，并给出满分 5 的置信度评分。维护者策略（`.maintainer-policy.json`）未指定审查提供方，因此无法阻止基于 Greptile 给分支早期提交的评分进行合并，也无法阻止在完全没有评分的情况下合并。最近几次合并都基于最终提交之前的 4/5 评分，导致这些提交未经审查就进入了 `main`。

## 决定

`.maintainer-policy.json` 中的 `gates.review` 指定 `greptile` 为提供方，最低评分为 `4`，并设置 `require_same_head: true`。只有当 Greptile 对当前 head 给出 4 或 5 的评分时，Pull Request 才能合并。现有门禁仍然适用：基础分支最新、无冲突、对话已解决、无请求的更改、完整的本地测试套件，以及同一 head 上的 CI 通过。

任何新提交都需要在合并前获得新的 Greptile 审查。这包括仅为满足分支保护的最新规则而进行的 `main` 合并。任何评分的未解决 Greptile 讨论都会阻止合并，因为对话必须解决。

## 后果

从 `main` 更新分支会在合并前增加一轮 Greptile 审查。4/5 的评分足以合并，不要求 5/5。Greptile 只是多个门禁之一，不能替代本地测试套件或 CI。