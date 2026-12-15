# How-Agentic 第 1 章打卡｜旅行助手的 Agent Loop

## 实验运行

我在 macOS 的 Python 3.13 虚拟环境中，从 How-Agentic 课程仓库的 `code/chapter01` 目录运行旅行助手。模型服务负责决定何时调用工具，Tavily 提供网页搜索结果。 [课程配套代码与运行指南](https://github.com/datawhalechina/how-agentic/tree/main/code/chapter01/travel_assistant)

```bash
python -X utf8 travel_assistant/main.py
```

12 月 15 日这次运行用了 3 轮模型调用。第一轮读取 `A.md` 和 `B.md`，第二轮发起 4 次网页搜索，第三轮用文件内容和搜索结果生成杭州两日游。第一天安排西湖东岸、杭州博物馆和河坊街，第二天安排中国茶叶博物馆双峰馆区和郭庄，计划 16:00 回龙翔桥附近取行李，给 17:00 的截止时间留出余量。方案估算含机动金的预算为 730–1230 元，也给出了闭馆时的备选安排。我核对了方案引用的 6 个链接，都来自本次搜索结果。

## 实验截图

截图来自本次实际运行。公开版遮盖了本机账号、设备名称、个人目录路径和工具调用编号。

**终端运行**。终端显示了启动命令、模型和工具调用，以及最后输出的旅行建议。

![终端运行旅行助手的截图](assets/terminal-run.png)

**Agent Loop 运行轨迹**。`messages.json` 记录了模型发起的两次文件读取请求，以及程序返回的工具消息。

![编辑器中的 messages.json 工具调用记录截图](assets/agent-loop-messages.png)

**行程结果**。`answer.md` 保存了两天的路线、分项预算、需确认事项和搜索来源。

![编辑器中的 answer.md 杭州两日游方案截图](assets/travel-plan-output.png)

## 打卡总结

第 1 章从感知、判断和行动讲起，介绍了智能体怎样把工具的执行结果放回上下文，用来决定下一步。工作流通常按预设步骤推进，而旅行助手会根据已读到的资料决定查什么、何时结束。这个反复决策和执行的过程就是 Agent Loop，运行系统（Harness）负责组织消息、接入工具和限制调用范围。

这次我最直观的收获，是在 `messages.json` 里看清了模型和程序各自做了什么。模型先提出要读哪个文件，Python 执行读取，再把正文连同对应的调用编号交回模型。这样我就能回溯第二轮为什么会搜西湖交通和博物馆预约。

[课程原文｜第 1 章 认识智能体](https://datawhalechina.github.io/how-agentic/zh/#chapter01)
