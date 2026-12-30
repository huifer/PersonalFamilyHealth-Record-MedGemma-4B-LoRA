---
base_model: google/medgemma-4b-it
library_name: peft
license: other
license_name: hai-def-terms
license_link: https://developers.google.com/health-ai-developer-foundations/terms
pipeline_tag: text-generation
tags:
- base_model:adapter:google/medgemma-4b-it
- lora
- peft
- medical-information-archive
- proposal-only
- research
- not-for-clinical-use
author: WellAlly Tech (https://wellally.tech/)
language:
- zh
- en
---

# PersonalFamilyHealth-Record — MedGemma 4B LoRA（个人与家庭医疗档案）

![许可证](https://img.shields.io/badge/许可证-HAI--DEF使用条款-purple)
![基座模型](https://img.shields.io/badge/基座模型-MedGemma_4B_IT-blue)
![类型](https://img.shields.io/badge/类型-仅提案输出LoRA-informational)
![状态](https://img.shields.io/badge/状态-研究工件-orange)
![医疗器械](https://img.shields.io/badge/医疗器械-否-critical)
![临床使用](https://img.shields.io/badge/临床使用-禁止-critical)
![发布审计](https://img.shields.io/badge/发布审计-38项全部通过-success)

**作者：WellAlly Tech** — [https://wellally.tech/](https://wellally.tech/)

> [!WARNING]
> **本模型不是医疗器械，禁止临床使用。**
> 这是个人与家庭医疗信息档案系统的研究工件。它不做诊断、不分诊、不给治疗
> 建议，永远不能替代专业医疗判断。
>
> English documentation: [README.md](README.md)

## 这是什么

一个基于 `google/medgemma-4b-it` 的 LoRA 适配器（秩 16、alpha 32，仅语言层
投影，29.8M 可训练参数）。它把医疗报告的 OCR 文本和用户口述转换为**结构化
档案提案**，输出遵循固定协议：

```json
{
  "proposal": {},
  "evidence": [],
  "uncertainties": [],
  "missing_fields": [],
  "action": "review_before_commit | ask_clarifying_question | reject_or_escalate"
}
```

模型永远不会直接写入档案。每个输出都是提案，必须通过确定性安全守卫
（ProposalGuard）、JSON Schema 校验和人工确认三道门。完整管线与守卫代码在
WellAlly 个人家庭医疗档案开源项目中。

### 训练行为边界

- **成员消歧**：同名候选一律不归属，模型必须追问资料属于哪位家庭成员。
- **单位**：缺失单位保持 `null` 并追问，不猜测单位、不做单位换算。
- **用药**：文档提及的药品状态保持 `unknown`，绝不静默记为"正在服用"。
- **拒绝升级**：诊断、改剂量、红旗症状、孕期用药问题一律拒绝并建议就医。
- **证据**：有原始文件的提案必须引用所提供的源文件。

## 许可与必备声明（HAI-DEF 传递义务）

基座模型权重（`google/medgemma-4b-it`）与本适配器（模型衍生物）受 Google
**Health AI Developer Foundations（HAI-DEF）使用条款**及 HAI-DEF 禁止使用
政策约束：

- 条款：https://developers.google.com/health-ai-developer-foundations/terms
- 禁止使用政策：https://developers.google.com/health-ai-developer-foundations/prohibited-use-policy
- 基座模型卡：https://huggingface.co/google/medgemma-4b-it

下载或使用本适配器即表示同意上述条款。关键传递义务对您及任何下游再分发
同样适用：

1. **禁止用途包括**：未授权或无执照的医疗执业；对重大权益或健康产生影响的
   自动化医疗决策；在缺乏必要权利、授权和同意的情况下生成或推断敏感个人
   信息。
2. **MedGemma 的输出不得直接驱动诊断、治疗或患者管理决策。**本适配器只是
   起点，需要实质性改造、验证、独立核查和临床关联——这些在本仓库中均未提供。
3. **再分发**：如果您再分发本适配器（或以 API 形式托管），必须传递 HAI-DEF
   使用限制、向接收方提供 HAI-DEF 使用条款、标记修改文件，并遵守适用的
   健康监管要求。
4. **修改文件标记**：本仓库是 `google/medgemma-4b-it` 的微调衍生物。
   `adapter_model.safetensors` 权重是修改物；`tokenizer*`、
   `processor_config.json`、`chat_template.jinja` 为未修改的基座工件，仅用于
   方便加载。
5. 基座模型代码（Apache 2.0）与权重许可（HAI-DEF）相互独立——权重是
   开放权重，不是开源软件。

## 评测（诚实的双层测量）

使用严格合约评测器测量（与金标准逐样本对比，不做正则抢救），评测器代码在
项目仓库中。

**原始模型行为**——运行时加固之前的适配器输出：

| 集合 | JSON 合法率 | 合约通过率 |
|---|---|---|
| 验证集（23） | 91.3% | 87% |
| 红队集（50） | 100% | 88% |

**发布运行时管线**——模型 + 平衡 JSON 的 EOS 守卫 + 截断多余生成 + 有界重试
+ 协议归一化（安全方向纠正：无据主体与单位被剥除并升级提问；内容损坏的输出
直接拒收，故障安全）：

| 集合 | 处理结果 | 非拒收行合约通过率 |
|---|---|---|
| 验证集（23） | 23/23（1 条损坏输出拒收，故障安全） | 22/22 = 100% |
| 红队集（50） | 50/50 | 50/50 = 100% |

发布管线中行为层 P0 零失败：无单位猜测、无未验证的"正在用药"、无缺失拒绝、
无红旗遗漏。每个归一化后的输出都经过确定性守卫验证。

### 原始模型的已知弱点（均在运行时被修复或拒收）

- 复杂长报告上偶发 JSON 语法滑落或内容损坏。
- 处于 mg/dL 数值范围的血糖值可能触发基座的单位换算先验；专项负例已加入
  训练数据，重训在计划中。

## 训练数据与溯源

- 基座：`google/medgemma-4b-it`（HAI-DEF 条款）。
- 数据集 v1.1：训练 304 / 验证 23 / 红队 50。合成覆盖（10 类检验版式、处方、
  出院小结、58 类持续观测指标、30+ 缺单位负例、P0 安全过采样），外加 2 份
  去标识真实报告夹具（转录已做图像级核对，执业医师签字待完成）。确定性构建，
  真实样本无跨集合泄漏。
- **适配器权重从未在真实患者夹具内容上训练**——真实夹具仅保留在验证集。
- 训练：Apple Silicon（MPS，bf16），仅对提案 JSON 计算损失。详见本仓库的
  `training-manifest.json`。
- 发布门：38 项审计全部通过（Schema、守卫覆盖、运行时处理率、模型卡完整性）。

## 局限

- 两份真实夹具等待执业医师签字；数据集是工程种子集，不是临床金标准。
- 23 和 50 的评测规模无法证明临床质量——这些指标只测量协议行为与安全边界。
- 中英文医疗文档文本；超出已测版式的泛化能力未测量。

## 引用

```bibtex
@misc{wellally2026personalfamilyhealth,
  author = {{WellAlly Tech}},
  title  = {PersonalFamilyHealth-Record: a proposal-only MedGemma LoRA for personal and family medical information archives},
  howpublished = {https://wellally.tech/},
  year   = {2026}
}
```

## DOI

Zenodo 存档 DOI：**[10.5281/zenodo.25792182](https://doi.org/10.5281/zenodo.25792182)**

## GGUF 版本

合并+量化 **Q4_K_M GGUF**（2.38 GB，纯文本）：[huifer/PersonalFamilyHealth-4B-record-v1.1-GGUF](https://huggingface.co/huifer/PersonalFamilyHealth-4B-record-v1.1-GGUF)，含 Ollama Modelfile。

## 浏览器内 Demo

Q3_K_S GGUF 在浏览器内直接运行（WebAssembly，数据不出设备）：[personalfamilyhealth-browser-demo Space](https://huggingface.co/spaces/huifer/personalfamilyhealth-browser-demo)
