# How-Agentic 第 2 章打卡｜工具与执行

## 实验范围

本章围绕旅行助手的 Harness 展开。程序在 Agent Loop 中登记 `search_web`、`read_plan` 和 `save_plan` 等工具，让模型把杭州两日游方案真实写入 `itinerary.md`，再回读核对。实验也把工具参数校验、文件版本检查和反馈丢失后的恢复过程单独拿出来验证。

课程实验路线包含基础版、2-1 参数与更新、2-2 结果恢复、2-3 地图 MCP、2-4 Skill 检查和 2-5 工具发现。本次已完成全部项目。地图连通性检查通过，高德地图 MCP 返回了龙翔桥地铁站的位置。地图实验从 `travel_assistant/.env` 读取现有配置，密钥没有写入报告。

| 项目 | 本次状态 | 结果 |
| --- | --- | --- |
| 基础版 | 已完成 | 保存并回读 `itinerary.md` |
| 2-1 参数与版本 | 已完成 | 格式错误被拒绝，过期版本被拒绝，合并后保存成功 |
| 2-2 结果恢复 | 已完成 | 丢失反馈后回读确认文件已经写入 |
| 2-3 地图 MCP | 已完成 | 查询 3 个 POI 和两段步行路线，写入并回读行程 |
| 2-4 Skill 检查 | 已完成 | 有无 Skill 两组路线相同，均为 2,662 米 |
| 2-5 工具发现 | 已完成 | 按需发现组多两次发现调用，成功保存并回读 |

## 基础版运行

在 `code/chapter02/travel_assistant` 目录执行：

```bash
uv run --locked python run.py
```

运行成功后生成了 `itinerary.md`、`answer.md`、`messages.json`、`requests.jsonl` 和 `usage.jsonl`。模型读取了 `A.md`、`B.md`，执行了网页搜索，保存了杭州两日游方案并回读确认。最终方案以浙江省博物馆孤山馆、西湖步行游览和中国丝绸博物馆为主，预算估算为 890–1430 元，保留第二天 17:00 前回龙翔桥附近取行李的约束。

[基础版实际保存的 itinerary.md](assets/base-itinerary.md)

基础版的输出目录由程序按时间戳创建。每次运行都要以终端打印的“本次输出”路径为准，文件不会直接出现在 `travel_assistant/` 根目录。

## 实验 2-1｜参数检查与版本冲突

运行命令：

```bash
uv run --locked --project ../travel_assistant python run_experiment.py
```

实验结果如下。

- 把正文传成数值时，参数校验直接拒绝请求，原文件保持不变。
- 另一个修改先写入后，旧版本提交收到 `version_conflict`，过期内容没有覆盖新内容。
- 重新读取最新版本，将室内活动和 16:00 前返程要求合并后，保存成功。

最终文件内容为“上午参观，下午改为室内活动，16:00 前返程。”，说明版本检查解决的是“修改依据是否过期”，重新保存的正文仍需要调用方负责合并业务要求。

![实验 2-1 结果页，展示版本冲突和重新合并](assets/validation-update.png)

[2-1 结构化结果](assets/validation-result.json)

## 实验 2-2｜未知结果与回读恢复

运行命令：

```bash
uv run --locked --project ../travel_assistant python run_experiment.py
```

实验人为丢弃第一次保存的返回结果，但文件写入已经发生。直接用相同参数重试时触发版本冲突，回读 `itinerary.md` 后确认正文“第二天 16:00 前返程。”已经落盘。这个过程说明，工具调用报错只能说明调用方没有拿到成功反馈，不能单独证明目标文件没有变化。面对未知结果，先查询当前状态再决定是否重试更安全。

![实验 2-2 结果页，展示反馈丢失、盲目重试和回读](assets/result-recovery.png)

[2-2 结构化结果](assets/recovery-result.json)

## 实验 2-3｜通过 MCP 查询真实路线

我依次启动了以下命令：

```bash
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py --check
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py
```

连通性检查发现高德地图 MCP 的地点、详情和步行路线工具，并在杭州搜索到了龙翔桥地铁站。完整实验随后查询了三个地点的 POI，逐一读取 POI 详情坐标，依序查询两段步行路线，最后保存并回读行程文件。

| 路段 | 距离 | 地图预计步行时间 |
| --- | ---: | ---: |
| 龙翔桥地铁站 → 断桥残雪 | 1,831 米 | 1,465 秒（约 24 分 25 秒） |
| 断桥残雪 → 平湖秋月 | 831 米 | 665 秒（约 11 分 5 秒） |
| **合计** | **2,662 米** | **2,130 秒（约 35 分 30 秒）** |

地图提供的预计时间只覆盖两段路线本身，没有包含地铁站内步行、具体出入口接驳、景区内额外游览或停留。若 3 公里是全部步行上限，剩余 338 米需要容纳这些额外路程。

![实验 2-3 实际运行结果页，展示地图 POI 查询与路线信息](assets/map-route.png)

[2-3 实际保存的行程](assets/map-route-itinerary.md)

## 实验 2-4｜用 Skill 检查步行行程

两组都按龙翔桥地铁站 → 断桥残雪 → 平湖秋月的顺序查询地点和路线。没有加载 Skill 的一组执行 11 次工具调用，加载 Skill 的一组执行 12 次，其中包含一次 `load_skill`。两组最终都核对到总距离 2,662 米，未超过 3,000 米上限，因此均保留了平湖秋月，不需要修改路线。这个样本里 Skill 被成功读取，但没有改变已满足距离上限的路线。

| 组别 | 工具调用 | 行程结果 |
| --- | ---: | --- |
| 未加载 Skill | 11 | 保留三个地点，总步行 2,662 米 |
| 按需加载 Skill | 12 | 调用一次 `load_skill`，保留三个地点，总步行 2,662 米 |

![实验 2-4 无 Skill 与按需加载 Skill 的实际对照结果](assets/skill-comparison.png)

[未加载 Skill 的实际行程](assets/skill-without-itinerary.md) · [加载 Skill 的实际行程](assets/skill-with-itinerary.md)

## 实验 2-5｜按需发现旅行工具

两组最终都成功查询相同的三处地点和两段路线，保存并回读行程。全量提供工具定义组进行了 12 次工具调用，按需发现组进行了 15 次，其中有 2 次 `discover_tools` 调用。单次运行的模型用量记录分别为 103,833 和 120,927 个总 token，按需发现组在这次任务中多用了 17,094 个 token。额外发现步骤增加了请求轮次，本次短工具清单没有抵消这些调用开销。

| 组别 | 工具调用 | 发现工具调用 | 本次总 token | 路线结果 |
| --- | ---: | ---: | ---: | --- |
| 全量提供工具定义 | 12 | 0 | 103,833 | 2,662 米，保留三个地点 |
| 按需发现工具 | 15 | 2 | 120,927 | 2,662 米，保留三个地点 |

![实验 2-5 全量工具定义与按需发现工具的实际对照结果](assets/tool-discovery-comparison.png)

[全量工具定义组的实际行程](assets/tools-full-itinerary.md) · [按需发现工具组的实际行程](assets/tools-discovery-itinerary.md)

调用次数和 token 用量是本次路线及模型运行的记录。更换模型、任务或工具清单后数值会改变，不能据这一次对照推断所有任务的固定开销。

[实验用量与工具调用统计](assets/experiment-summary.json)

## 打卡总结

第 2 章让我把第一章的行动循环进一步落到了可检查的执行层。模型可以选择调用工具，但工具登记表负责限制可用能力，参数校验负责拒绝格式错误，版本摘要负责阻止基于旧内容的覆盖写入。2-2 的反馈丢失实验尤其直观，接口返回失败时文件可能已经改变，先回读状态再决策更可靠。基础版还让我看到，最终回答里写着“已保存”不能代替打开实际的 `itinerary.md` 核对内容。MCP 实验把模型生成的地点文字落到了地图 POI 和步行数据上。两组对照也让我看到，加载 Skill 或按需发现工具会增加上下文或调用步骤，是否有帮助需要结合实际任务结果和执行开销判断。

## 课程材料

- [第 2 章课程原文](https://datawhalechina.github.io/how-agentic/zh/#chapter02)
- [第 2 章运行指南](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter02/travel_assistant)
- [实验操作路线](https://github.com/datawhalechina/how-agentic/blob/main/code/chapter02/%E5%AE%9E%E9%AA%8C%E6%93%8D%E4%BD%9C%E8%B7%AF%E7%BA%BF.md)
