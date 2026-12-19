# How-Agentic 第 2 章打卡｜工具与执行

## 实验范围

本章围绕旅行助手的 Harness 展开。程序在 Agent Loop 中登记 `search_web`、`read_plan` 和 `save_plan` 等工具，让模型把杭州两日游方案真实写入 `itinerary.md`，再回读核对。实验也把工具参数校验、文件版本检查和反馈丢失后的恢复过程单独拿出来验证。

课程实验路线包含基础版、2-1 参数与更新、2-2 结果恢复、2-3 地图 MCP、2-4 Skill 检查和 2-5 工具发现。本次已执行基础版、2-1 和 2-2。2-3 至 2-5 已实际启动检查，均因本章 `.env` 未配置 `AMAP_API_KEY` 在启动阶段停止，因此报告保留这一阻塞事实，没有把样例结果写成本次结果。

| 项目 | 本次状态 | 结果 |
| --- | --- | --- |
| 基础版 | 已完成 | 保存并回读 `itinerary.md` |
| 2-1 参数与版本 | 已完成 | 格式错误被拒绝，过期版本被拒绝，合并后保存成功 |
| 2-2 结果恢复 | 已完成 | 丢失反馈后回读确认文件已经写入 |
| 2-3 地图 MCP | 配置阻塞 | 缺少 `AMAP_API_KEY` |
| 2-4 Skill 检查 | 配置阻塞 | 缺少 `AMAP_API_KEY` |
| 2-5 工具发现 | 配置阻塞 | 缺少 `AMAP_API_KEY` |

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

## 地图、Skill 与工具发现实验

我依次启动了以下命令：

```bash
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py --check
uv run --locked --project ../travel_assistant --extra mcp python run_experiment.py
```

这些命令分别对应 2-3、2-4 和 2-5。三项实验都在调用模型或连接地图前检查到同一个配置缺项：

```text
请配置 AMAP_API_KEY，见 travel_assistant/地图服务配置.md。
```

因此本次没有生成真实地图路线、Skill 对照或工具发现对照结果。补充高德 Web 服务 Key 后，可以按[地图服务配置](https://github.com/datawhalechina/how-agentic/blob/main/code/chapter02/travel_assistant/%E5%9C%B0%E5%9B%BE%E6%9C%8D%E5%8A%A1%E9%85%8D%E7%BD%AE.md)重新运行三项实验。

## 打卡总结

第 2 章让我把第一章的行动循环进一步落到了可检查的执行层。模型可以选择调用工具，但工具登记表负责限制可用能力，参数校验负责拒绝格式错误，版本摘要负责阻止基于旧内容的覆盖写入。2-2 的反馈丢失实验尤其直观，接口返回失败时文件可能已经改变，先回读状态再决策比直接重试更可靠。基础版还让我看到，最终回答里写着“已保存”不能代替打开实际的 `itinerary.md` 核对内容。地图实验暂时被高德 Key 阻塞，也提醒我把环境配置和实验结论分开记录。

## 课程材料

- [第 2 章课程原文](https://datawhalechina.github.io/how-agentic/zh/#chapter02)
- [第 2 章运行指南](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter02/travel_assistant)
- [实验操作路线](https://github.com/datawhalechina/how-agentic/blob/main/code/chapter02/%E5%AE%9E%E9%AA%8C%E6%93%8D%E4%BD%9C%E8%B7%AF%E7%BA%BF.md)
