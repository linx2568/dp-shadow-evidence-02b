# DP-SHADOW-EXECUTION-EVIDENCE-02B — 公开证据（临时）

Generation Provenance Propagation 的交付物，通过 GitHub raw 直链交给主脑审阅。

**性质：** 本地源码实施。未部署 Shadow，未 SSH，未访问 VPS，未启动 Live，
未改变 Kill Switch。主项目未提交、未推送；本仓库只承载本轮证据文件。

## 本轮做了什么

建立完整 Generation 通路，使每条执行证据能说明 Book 来自哪一次订阅：

```
RxProbe / SubGen → BookEvents.generation → on_book_events_from
  → IncrementalBookTracker → execute_due_tracks → ExecutionEvidence
```

核心规则：`book_generation` 在 **snapshot 重建 Book 的那一刻**记录，
**绝不**在执行时刻查询全局 current_generation。`active_generation_at_sample`
仅作对照，不取代 `book_generation`。

## 文件

| 文件 | 内容 |
| --- | --- |
| `...-REPORT.md` | 完整报告（含 Book vs Active 对照案例表） |
| `...-GENERATION-FLOW.md` | Generation Flow 图 + 数据来源表（第一阶段） |
| `...-schema.json` | Schema v2（v1 记录被 `const` 拒绝） |
| `...-SAMPLE.json` | 真实 `build()` 输出（E2，代次自洽） |
| `...-data-dictionary.md` | 数据字典（§14 为本轮新增） |
| `...-code-delta.rs` | 脱敏代码差异清单（14 段，每段带锚点自检） |
| `...-MANIFEST.json` | 交付物 SHA256 + 源码/测试/账本证据 |

## 校验

每个文件的 SHA256 见 `MANIFEST.json` 的 `deliverables[].sha256`。
`SAMPLE.json` 与 `schema.json` 配对：schema 验证该 sample 通过（Draft 2020-12）。

## 清理

本仓库为临时交付通道，主脑确认收到后可删除。
