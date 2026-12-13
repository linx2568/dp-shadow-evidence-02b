# 交付验证记录 — DP-SHADOW-EXECUTION-EVIDENCE-02B

- 提交：`ed8876f64205b7dfecb2323b92d63c19138a9c43`
- 仓库：`linx2568/dp-shadow-evidence-02b`（public，匿名可读）
- 验证时间：2026-12-14 04:4x +08:00

## 1. 直连 raw（本机）

| 文件 | HTTP | 字节 | SHA256 | 一致 |
| --- | --- | --- | --- | --- |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-code-delta.rs` | 200 | 45987 | `b7daf4fafee1d894a32be62cf3017931656ed98be8b4a8ed8ebbd99601a16b59` | True |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-data-dictionary.md` | 200 | 22950 | `1af30402dfa0b996a5bdd7a795a79c0bdf761de1b5e34dae516e86a21e6a785c` | True |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-GENERATION-FLOW.md` | 200 | 18504 | `e0912406ea182d0a2bdbb6b43d5daec3e79cc990389109e0660e4454ba368757` | True |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-MANIFEST.json` | 200 | 7956 | `847703380d7cb0dcde0d363b452774535d84f404fbca99cd7f53cf3ff05d0186` | True |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-REPORT.md` | 200 | 20685 | `1a621ec3538440e84983a67521ce8f9e2cedd6e10429f9f162f8f55124995b9e` | True |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-SAMPLE.json` | 200 | 1926 | `77630ab26a78bad9b73cbca514e459608bdeff4a0f2ef7cdbcfd5f664981f987` | True |
| `DP-SHADOW-EXECUTION-EVIDENCE-02B-schema.json` | 200 | 18250 | `eeb3971419b10f3e42211a1d04a850009f59a8c79110e3fd6be83d74ed6af5ac` | True |
| `README.md` | 200 | 1678 | `c39eca3129dca14a33cad5a1d49f8b7a26e2a4ae2d526fcd37805a9c2cdc0562` | True |

## 2. 第三方网络可达性（关键：本机 200 不足以证明）

通过 `api.allorigins.win` 服务端抓取（其自有出口 IP，非本机、非本项目网络），
下载内容与本地 SHA256 逐字节比对。**8/8 全部通过。**

个别文件首次尝试遇到 allorigins 自身瞬时 5xx，重试后 200 且哈希一致——
这是代理的抖动，不是仓库不可达（直连 raw 始终 200）。

## 3. 语义完整性（校验的是下载字节，不是本地字节）

- 三个 JSON 均能被 `json.load` 解析；
- `MANIFEST.json` 的 6 条 `deliverables[].sha256` 与**下载后**文件逐一相符；
- **下载的** `schema.json` 验证**下载的** `SAMPLE.json` 通过（Draft 2020-12），
  `schema_version=shadow-execution-evidence-v2`、`evidence_level=E2`、
  `book_generation == generation_id == active_generation_at_sample == 3`、
  `generation_status=GENERATION_MATCHED`、`degradations=[]`。

## 4. Content-Type 说明（诚实声明）

`raw.githubusercontent.com` 对所有文本文件统一返回 `text/plain; charset=utf-8`，
不区分 `.json` / `.md` / `.rs`。因此 **MIME 头不能作为格式判据**；
本记录改用更强判据：字节 SHA256 一致 + 内容按声明格式实际解析成功 + schema 交叉验证。

## 5. 未公开的内容

本仓库只含本轮 7 份证据文件 + README + 本记录。**不含**：主项目源码仓库、
交易密钥、API token、session key、私有配置、生产数据、个人身份信息。
`...-code-delta.rs` 为脱敏差异清单（仅本轮 02B 的 14 段改动，每段带锚点自检）。

## 6. 清理

临时公开仓库。主脑确认收到后可删除：`gh repo delete linx2568/dp-shadow-evidence-02b --yes`