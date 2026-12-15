# Contract Risk Review Assistant — Model 20 企业法务合同风险提示

合同片段风险审查：风险等级 + 依据 + 修改建议。严禁编造法条编号，不确定处标注[不确定，需律师核实]，不构成正式法律意见。

> **基座说明（重要）**：设计基座为 **Qwen3.5-27B**；2026-12-15 试跑实际使用的是
> 天翼 Xing4.1-Preview 近似通道。本仓是提示词 + 工具原型，**不是训练好的模型权重**，
> 不冒充设计基座已跑通。

## 实测

2026-12-15 试跑 5/5：五类风险均判高风险并给修改建议，0 编造法条编号。正式使用仍需律师核实。
明细见 [docs/grading.md](docs/grading.md) 与 [docs/results20.json](docs/results20.json)（合成题目）。

## 用法

```bash
MODEL_API_BASE=https://<openai-compatible-endpoint>/v1 MODEL_NAME=<model> MODEL_API_KEY=<key> \
  python3 run.py "你的输入"
```

Key 只走环境变量，不进仓库。系统提示词见 [system_prompt.txt](system_prompt.txt)，可直接用于任何大模型对话。

## 目标客户 / 交付形态 / 变现路径

- 目标客户：中小企业法务/行政、创业团队、合同量大的运营岗
- 交付形态：提示词包 + 单文件工具 → API 服务 / 私有部署
- 变现路径：按量 API、企业私有部署、合同初筛服务（模型通道成本自理）

## 作者与版权 / Authors & Copyright

**戴元泉 (Dai Yuanquan) / 如尘团队 (Ruchen Team)** — 设计、试跑、实测与维护。

Copyright (c) 2026 戴元泉 / 如尘团队。本项目按 [MIT License](LICENSE) 授权；
再分发须保留版权与许可声明并署名原作者。基座模型权重归其权利人，本仓不含权重，见 [NOTICE](NOTICE)。
