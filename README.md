# 技术需求与成果双向匹配

**Tech Demand–Achievement Matching**

把企业技术需求与高校、科研机构的成果做双向匹配：先按领域和关键词缩小候选，再用大模型重排序。针对本地大型库、低内存服务器做了流式读取与内存上限控制。

Matches enterprise technical demands with research achievements: field tags and keywords first, then LLM reranking. Designed for large local databases on low-memory servers, with streaming reads and memory caps.

> 核心实现未开源。本仓库仅提供用途说明、架构与脱敏示例。
> The core implementation is not open-sourced. This repository is documentation and mock examples only.

## 用途

技术转移日常会同时面对两类清单：一边是企业提出的技术需求，一边是科研单位登记的成果。人工逐条对照速度慢，也容易漏掉跨领域的相近项。本工具给出可重复的粗筛 + 重排流程，输出带理由的候选列表，供人工确认，而不是自动成交。

## 功能特点

- **双向**：既可以为一条需求推荐成果，也可以为一条成果推荐需求
- **分层检索**：领域标签过滤 → 关键词与规则打分 → 大模型重排序
- **低内存友好**：对本地大型库采用流式扫描、分批打分和内存上限，避免一次性载入全部文本
- **结果可解释**：每条候选保留匹配依据（领域、关键词、模型简述），便于人工取舍
- **不确定即标注**：领域缺失、关键词过泛或模型理由不足时，在结果中标记，不假装高置信

重排序通过 **OpenAI 兼容接口** 调用模型，与具体厂商无关，也可以使用 Grok API。

## 架构

```mermaid
flowchart LR
    D[需求库] --> F[领域过滤]
    A[成果库] --> F
    F --> K[关键词与规则打分]
    K --> T[取 Top 候选]
    T --> R[LLM 重排序]
    R --> O[带理由的匹配表]
```

低内存路径：

```mermaid
flowchart TB
    S[磁盘上的本地库] --> Q[按批次流式读取]
    Q --> M{内存是否达到上限?}
    M -->|是| P[先写出中间分并释放]
    P --> Q
    M -->|否| K[本批打分]
    K --> Q
    Q --> R[合并后再做 LLM 重排]
```

## 数据流

1. 规范化需求与成果字段（标题、领域、关键词、摘要、预算或成熟度等，能缺则缺）。
2. 先用领域标签做硬过滤；领域为空的记录进入「待人工补标」通道，同时可用关键词弱匹配。
3. 在过滤后的子集上计算关键词与规则分，截取每条记录的 Top N。
4. 分批调用模型重排序，要求输出名次、简短理由和置信提示。
5. 导出匹配表。最终是否联系、是否披露细节，由人工决定。

## 示例输入 / 输出

见 [`examples/`](examples/)（均为虚构数据）：

- [`demands.mock.json`](examples/demands.mock.json) — 示例需求
- [`achievements.mock.json`](examples/achievements.mock.json) — 示例成果
- [`matches.mock.json`](examples/matches.mock.json) — 双向粗筛后的示例匹配

## 限制与说明

- 核心检索、打分、重排与内存控制代码不在本仓库。
- 匹配结果只是候选，不能替代专业判断，也不能保证技术领域完全对齐。
- 在极低内存或磁盘极慢的环境中，吞吐量会下降，但设计目标是「能跑完」而不是「全进内存」。
- 本仓库示例均为虚构，不对应真实企业、高校或项目。

## 许可

MIT License。文档与示例可自由参考；不包含可运行的核心流水线。
