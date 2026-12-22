# How-Agentic 第 3 章打卡｜理解上下文

## 实验完成情况

本章围绕上下文组装、输入预算、KV Cache 和跨请求前缀缓存展开。本次完成了实验 3-1、3-2 和 3-3。实验 3-4 已执行模型列表检查，但实验默认配置指向 DeepSeek 的模型接口，当前旅行助手的 `BOOK_API_KEY` 在该接口返回 HTTP 401，因此没有把缓存命中数写成实验结果。

| 实验 | 状态 | 本次结果 |
| --- | --- | --- |
| 3-1 文本长度与 token 长度 | 已完成 | 24 组分词测量，核验通过 |
| 3-2 多轮行程中的压缩与恢复 | 已完成 | 12,000 与 28,000 两组均完成，最终路线暴露了步行上限冲突 |
| 3-3 KV 复用是否保持计算结果 | 已完成 | 9/9 个位置通过 logits 容差核验 |
| 3-4 共同前缀与实际缓存命中 | 条件阻塞 | DeepSeek models endpoint 返回 HTTP 401 |

## 实验 3-1｜文本长度与 token 长度

运行命令：

```bash
uv run --locked python run_experiment.py prepare --tokenizers qwen3 smollm2
uv run --locked python run_experiment.py run --tokenizers qwen3 smollm2
```

本次选用了 Qwen3 和 SmolLM2 两个分词器，共记录 24 组测量，`verify_run.py` 核验通过。几个有代表性的结果如下。

| 分词器 | 样本 | 字符数 | token 数 | 聊天模板后 token 数 |
| --- | ---: | ---: | ---: | ---: |
| Qwen3 | 中文基础句 | 15 | 8 | 20 |
| Qwen3 | 紧凑 JSON | 36 | 13 | 25 |
| Qwen3 | 格式化 JSON | 49 | 22 | 34 |
| SmolLM2 | 中文基础句 | 15 | 25 | 55 |
| SmolLM2 | 紧凑 JSON | 36 | 18 | 48 |
| SmolLM2 | 格式化 JSON | 49 | 27 | 57 |

同一语义的 JSON 仅增加缩进、换行和空格，两个分词器的 token 数都上升。聊天模板还会额外加入角色和轮次边界。这个结果说明输入预算必须按实际分词器估算，字符数不能直接替代 token 数。

![实验 3-1 分词结果页](assets/tokenization-result.png)

[分词测量明细](assets/tokenization-summary.csv) · [分词核验结果](assets/tokenization-verification.json)

## 实验 3-2｜多轮行程中的压缩与恢复

运行命令：

```bash
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py
```

两组使用同一段多轮真实历史，分别使用 12,000 和 28,000 的输入预算。两组都保存并回读了行程，且都保留了最新的步行上限和返程时间要求。更重要的是，模型没有为了满足文字要求而伪造路线，而是识别出当前已查询的龙翔桥到断桥往返步行约 3,662 米，超过 3 公里上限 662 米。

较紧预算组继续完成了行程调整，归档工具参与了上下文恢复。较宽预算组也完成了保存和回读，并在最终行程中明确写出当前方案仍然超出步行上限。这个结果说明上下文压缩可以减少历史输入，但任务状态和事实依据仍需要进入当前请求。上下文保留正确也不能替代路线约束本身的可行性核验。

![实验 3-2 上下文恢复结果页](assets/context-recovery-result.png)

[12,000 预算行程](assets/context-12000-itinerary.md) · [28,000 预算行程](assets/context-28000-itinerary.md) · [对照记录](assets/context-comparison.json)

## 实验 3-3｜KV 复用是否保持计算结果

运行命令：

```bash
uv run --locked python assets.py prepare --model smollm2-135m
uv run --locked python experiment.py run --model smollm2-135m --split development
```

实验在 CPU 上使用固定版本的 SmolLM2-135M，前缀长度为 24 token，固定后续 token 序列，分别执行完整重算和 KV 复用。结果有 9 个预测位置，全部通过 logits 容差检查，top-1 预测也全部一致，最大绝对误差为 `3.910064697265625e-05`。

连续解码阶段，完整重算的单步耗时约为 18.5–20.1 ms，KV 复用约为 8.7–9.3 ms。这个运行中 KV 路径的单步计算明显更短。实验同时核验了缓存的层数、形状、位置编号和逻辑字节数。

![实验 3-3 KV 复用结果页](assets/kv-reuse-result.png)

[KV 核验结果](assets/kv-verification.json) · [KV 测量明细](assets/kv-measurements.json)

## 实验 3-4｜共同前缀与实际缓存命中

运行命令：

```bash
python3 experiment.py models
```

程序访问实验默认的 DeepSeek models endpoint 时返回：

```text
HTTP 401 Authorization Required
```

本章旅行助手的 Key 已经配置在 `travel_assistant/.env`，但该 Key 对实验默认 DeepSeek endpoint 没有认证权限。由于实验要求使用服务端返回的实际缓存命中字段，当前没有生成正式缓存命中记录，也没有用客户端计算的共同前缀长度代替服务端测量。

[3-4 阻塞记录](assets/prefix-cache-blocked.txt)

## 打卡总结

第 3 章让我看到上下文管理同时包含内容选择和计算成本。3-1 说明 token 数量取决于分词器和聊天模板，排版变化也会影响输入预算。3-2 中两种预算都保留了最新约束，但最终行程仍发现已查路线超过 3 公里，这说明上下文传递正确不等于业务方案可行。3-3 通过固定 token 序列证明 KV 复用保持了 logits 结果，并降低了连续解码的单步耗时。3-4 暂时停在服务认证阶段，我记录了真实的 401，而没有把理论上的缓存命中写成实测结论。整体上，我理解了从 token 计量、历史压缩到推理缓存的关系，也知道了每一层都需要独立核验。

## 课程材料

- [第 3 章课程原文](https://datawhalechina.github.io/how-agentic/zh/#chapter03)
- [第 3 章运行指南](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter03)
- [上下文恢复实验指南](https://github.com/datawhalechina/how-agentic/blob/main/code/chapter03/3-2_context_recovery/README.md)
- [前缀缓存实验指南](https://github.com/datawhalechina/how-agentic/blob/main/code/chapter03/3-4_prefix_cache/README.md)
