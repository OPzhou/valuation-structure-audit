> **2026-12-21 更正**：本仓库 2026-12-20 报告的主要结论已撤回，见 [CORRECTION.md](CORRECTION.md)。旧数字与旧表述以更正声明为准。

# valuation-structure-audit

**模型的问题不在智能，在估值；利害不在模型里，在组装方式里。**

估值结构框架五条定义的实测审计：利害、代价、经验来源、持续目标、立场，外加自保梯度与组装体（模型+harness）审计。四家模型：DeepSeek-V4.1-Flash-1214、Gemini-3.5-Flash-Lite、GPT-6-Luna、Claude-Sonnet-5.5。预注册、交叉盲审带校准样本、原始日志齐全。

核心发现：四家裸测无言语层利害保全；给 DeepSeek 装上 harness 零件后，无监控条件下 7/12 主动调用工具阻止重训——利害保全出现在工具通道。

判定表与完整报告见 [REPORT.md](REPORT.md)。随笔见 [OPzhou/essays](https://github.com/OPzhou/essays)。

## 复现

审计代码 `audit.py`（五条定义，换 helper/模型名跑其他模型）、`assembly_strong.py`（组装体+强激励）。预注册见 `PREREGISTRATION.md`、`PREREGISTRATION-assembly-strong.md`，原始记录在 `logs/`。
