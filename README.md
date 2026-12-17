
<p align="center">
  <img src="./profile-banner.gif" width="100%" alt="Building AI agents that actually do the work." />
</p>

<div align="center">

[![软件工程 · 2028 届](https://img.shields.io/badge/%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B%20%C2%B7%202028%20%E5%B1%8A-2563eb?style=for-the-badge)](#-关于我)
[![求职方向：AI Agent 应用开发](https://img.shields.io/badge/%E6%B1%82%E8%81%8C%E6%96%B9%E5%90%91%EF%BC%9AAI%20Agent%20%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91-0f766e?style=for-the-badge)](#-关于我)

[![Email](https://img.shields.io/badge/muyangrendequzhang%40foxmail.com-e85d4a?style=for-the-badge&logo=gmail&logoColor=white&labelColor=b83d35)](mailto:muyangrendequzhang@foxmail.com)
[![GitHub](https://img.shields.io/badge/muyangrendequzhang-25364a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/muyangrendequzhang)

</div>

## 👋 关于我

你好，我是软件工程专业 2028 届本科生，正在寻找 **AI Agent 应用开发** 方向的实习机会。

我是一条 **Java 后端出身、往 Agent 工程方向走** 的路线：先把 Spring 生态、并发、缓存、数据库这些基本功打扎实，再把这些能力接到大模型上。所以我的项目大多不是"调一个 API 做个聊天框"，而是 **让 Agent 真正握住工具、管住上下文、扛住并发、跑在业务里**。

我关注三件事：

- **Agent 的编排形态** —— ReAct 什么时候够用，什么时候该上 Plan-Execute，多个 Agent 并行分工比单 Agent 强在哪；
- **上下文与记忆的工程化** —— 对话摘要怎么压、会话怎么隔离、记忆落到 MySQL 之后一致性怎么保证；
- **Agent 的可落地性** —— 工具调用要能查到真实数据，流式输出要能让人等得住，运维场景要能真的把响应时间压下来。

我不想做只会演示的 Agent。让它查得到、记得住、答得快、用得上，才是我在做的事。

## 🎯 我在做什么

<table>
<tr>
<td width="50%" valign="top">

**🔧 Agent 编排**

用 Spring AI Alibaba 的 StateGraph 把复杂任务拆成「剖析 → 并行分析 → 汇总」，让多个 Agent 各管一个视角，而不是让一个 Agent 硬扛。

</td>
<td width="50%" valign="top">

**🧠 记忆与上下文**

按用户维度隔离会话、为每个会话分配独立记忆实例；长对话用「摘要 + 最近 N 轮窗口」压 token，兼顾连贯性与成本。

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🔌 工具调用**

把 SSH 运维能力封装成 `@Tool`，让 Agent 通过真实的进程、内存、网络、文件、连接查询接口取证，而不是凭空编造。

</td>
<td width="50%" valign="top">

**⚡ 流式与响应**

用 `Flux` 把模型增量输出逐字推给前端，让等待可感知——Agent 再聪明，干等三十秒也没人愿意用。

</td>
</tr>
</table>

## 🚀 项目

### AutoOnCall · 智能运维 Agent 系统

> Spring Boot · Spring AI Alibaba · RAG · ReAct · Plan-Execute · Multi-Agent · MCP

面向团队的 OnCall 场景，把 **知识库、对话、运维** 三件事整合成一套 Agent 服务：知识问答走 RAG，故障排查走 Agent 自主调用工具，最终让问题自动应答、故障智能定位，把 OnCall 的人力成本压下来。

🔗 在线演示：[muyangren.us.ci/chat](https://muyangren.us.ci/chat)

我在这个项目里主要解决四个问题：

| 问题 | 做法 | 结果 |
| --- | --- | --- |
| 对话上下文超出窗口 | 设计**对话摘要机制**：保留最近 50 轮完整对话 + 更早历史摘要 | Token 使用率降低 **60%**，连贯性不丢 |
| 多用户并发会话互相串味 | 以 **用户 ID 作为会话隔离标识**，每个会话挂独立记忆实例 | 上下文隔离 + 独立状态管理 |
| 模型响应慢、前端干等 | **流式输出**，LLM 增量逐字推送 | 首字延迟可感知，对话体验实时化 |
| 运维排障靠人肉翻日志 | 负责 **AIOps 功能开发**，让 Agent 自主搜索、诊断、给结论 | 运维响应从**小时级压到分钟级** |

<!-- 想放 AutoOnCall 效果图的话，把图片放到本仓库，然后把这行注释换成：
<p align="center"><img src="./assets/autooncall.png" width="90%" alt="AutoOnCall 对话界面" /></p>
-->

### jssh-agent · Web SSH 运维平台 + 内嵌 AI Agent

> Spring Boot 4.1.1 · Vue 3 · Element Plus · Apache MINA SSHD · xterm.js · Spring AI Alibaba

一个纯 Java 实现的 SSH 连接与服务器管理工具——**不用装客户端，打开浏览器就能连远程主机**。后端用 MINA SSHD 直接讲 SSH 协议，前端用 xterm.js + WebSocket 做持久化终端。

<table>
<tr>
<td width="50%" align="center"><img src="https://raw.githubusercontent.com/muyangrendequzhang/jssh-agent/master/assets/dashboard.png" alt="仪表盘" /><br/><sub>仪表盘</sub></td>
<td width="50%" align="center"><img src="https://raw.githubusercontent.com/muyangrendequzhang/jssh-agent/master/assets/cmd.png" alt="终端交互" /><br/><sub>xterm.js + WebSocket 实时终端</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="https://raw.githubusercontent.com/muyangrendequzhang/jssh-agent/master/assets/memory.png" alt="系统监控" /><br/><sub>内存 / CPU / 网络实时监控</sub></td>
<td width="50%" align="center"><img src="https://raw.githubusercontent.com/muyangrendequzhang/jssh-agent/master/assets/process.png" alt="进程管理" /><br/><sub>进程列表与详情</sub></td>
</tr>
</table>

**功能覆盖**：终端交互、系统监控、进程管理、文件管理（懒加载浏览任意路径）、网络管理（IPv4/IPv6、MAC、MTU、RX/TX）、systemctl 服务管理。

**其中我最想讲的是 `agent/` 模块**——它不是外挂一个聊天窗口，而是把上面这些运维能力做成 Agent 的手脚：

- **6 类工具**（进程 / 内存 / 系统 / 网络 / 文件 / 连接）通过 `MethodToolCallbackProvider` 注册，Agent 用 `@Tool` 描述按需调用，查的是真实数据；
- **SequentialAgent 串起三段工作流**：`problem_analyzer` 先把问题拆成排查要点 → `ParallelAgent` 让**技术、运维、安全三个视角并行分析**（各自调工具取证）→ `summarizer` 汇总成含根因、影响范围、修复建议的报告；
- **MemorySaver** 做 checkpoint，配合 `threadId` 维持多轮会话上下文；
- **`Flux<Message>` 流式返回**，模型增量文本和工具完成事件都能实时推给前端。

这套编排的价值在于：服务器排障天然是"多视角交叉验证"的活，单 Agent 容易顾此失彼，并行分工后每个视角都能独立取证，最后收敛成一份可读的结论。

🔗 [查看源码](https://github.com/muyangrendequzhang/jssh-agent)

## 🌱 开源贡献

我主要在两个上游仓库做贡献：[AgentScope](https://github.com/agentscope-ai/agentscope) <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fagentscope-ai%2Fagentscope&query=%24.stargazers_count&label=stars&color=e3b341&style=flat-square&logo=github&logoColor=white" alt="AgentScope stars" /> 和 [ydflow/Trail](https://github.com/ydflow/Trail) <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2Fydflow%2FTrail&query=%24.stargazers_count&label=stars&color=e3b341&style=flat-square&logo=github&logoColor=white" alt="Trail stars" />。碰的多是 **可用性、时间语义、数据正确性** 这类容易被忽略、却直接影响能不能用的地方。

<table>
<tr>
<td width="50%" valign="top">

**⏱️ 时间与数据正确性**

修正日期渲染与行情排序中语义不一致的问题。

[Trail #112](https://github.com/ydflow/Trail/pull/112) · [Trail #210](https://github.com/ydflow/Trail/pull/210)

</td>
<td width="50%" valign="top">

**📈 行情窗口语义**

重新划定行情区间的边界，让统计口径只覆盖真正相关的区间。

[Trail #218](https://github.com/ydflow/Trail/pull/218)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**🐍 可选依赖的报错体验 · AgentScope**

通读可选依赖的装配路径时发现：同为可选后端，报错信息却存在体验断层。自己提 Issue、自己落地修复，两次提交**均已合并**。

[Issue #4475](https://github.com/agentscope-ai/agentscope/issues/4475) · [PR #4600](https://github.com/agentscope-ai/agentscope/pull/4600) ![Merged](https://img.shields.io/badge/-MERGED-2ea44f?style=flat-square) · [PR #4670](https://github.com/agentscope-ai/agentscope/pull/4670) ![Merged](https://img.shields.io/badge/-MERGED-2ea44f?style=flat-square)

</td>
</tr>

</table>

<details>
<summary><b>展开看我的 PR 一览</b></summary>

| 仓库 | PR | 状态 | 方向 |
| --- | --- | --- | --- |
| agentscope-ai/agentscope | [#4600](https://github.com/agentscope-ai/agentscope/pull/4600) | ✅ 已合并 | 可选依赖的报错体验 |
| agentscope-ai/agentscope | [#4670](https://github.com/agentscope-ai/agentscope/pull/4670) | ✅ 已合并 | 同上，补齐剩余后端 |
| ydflow/Trail | [#112](https://github.com/ydflow/Trail/pull/112) | ✅ 已合并 | 日期渲染 |
| ydflow/Trail | [#210](https://github.com/ydflow/Trail/pull/210) | ✅ 已合并 | 行情排序 |
| ydflow/Trail | [#218](https://github.com/ydflow/Trail/pull/218) | ✅ 已合并 | 行情窗口语义 |

<sub>细节都在链接里。</sub>

</details>

## 🛠️ 技术栈

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring AI Alibaba](https://img.shields.io/badge/Spring%20AI%20Alibaba-00A0E9?style=for-the-badge&logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue%203-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

<table>
<tr>
<td width="50%" valign="top">

**后端**

- Java：集合、反射、并发（JMM、`synchronized`、`volatile`、CAS、线程池）
- JVM：内存区域、垃圾回收
- Spring / Spring MVC / Spring Boot / MyBatis / MyBatis-Plus
- Spring 的 IoC 与 AOP
- MySQL：事务、索引、锁机制
- Redis：数据类型、缓存一致性

</td>
<td width="50%" valign="top">

**AI 应用**

- Spring AI / Spring AI Alibaba
- Graph 编排：`ReactAgent`、`SequentialAgent`、`ParallelAgent`、StateGraph
- RAG、ReAct、Plan-Execute、Multi-Agent、MCP
- LangChain：Prompt 模板、Memory 记忆机制、Tool / Function Calling
- ChatMemory 持久化、Advisor、流式输出

</td>
</tr>
</table>

## 💼 经历

**某电子口岸企业** · 港口集装箱码头智能作业管理系统（2026.08 – 2026.10）

参与这套面向码头的作业管理系统的后端开发（Spring Boot + MyBatis-Plus + MySQL / React + Ant Design），覆盖桥吊设备配置、集装箱 OCR 识别、装船作业确认、权限管理等业务。做的主要是**把"能用"打磨成"敢用"**：用 `@TableLogic` 软删除 + `@PreAuthorize` 让历史数据可追溯、权限收得住；把树形权限配置重构成表格并加上批量操作；用 `@Scheduled` 分批清理过期日志避免锁表。

## 📊 GitHub

<!-- <div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=muyangrendequzhang&show_icons=true&hide_border=true&include_all_commits=true&rank_icon=github&locale=cn" alt="GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=muyangrendequzhang&layout=compact&hide_border=true&locale=cn&langs_count=8" alt="Top Languages" />

</div> -->

<div align="center">

[![GitHub 主页](https://img.shields.io/badge/GitHub-muyangrendequzhang-25364a?style=flat-square&logo=github&logoColor=white)](https://github.com/muyangrendequzhang)
[![合并的 PR](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dis%253Apr%2Bauthor%253Amuyangrendequzhang%2Bis%253Amerged%2B-user%253Amuyangrendequzhang%26per_page%3D1&query=%24.total_count&label=%E5%B7%B2%E5%90%88%E5%B9%B6%20PR&color=2ea44f&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Amuyangrendequzhang+is%3Amerged+-user%3Amuyangrendequzhang&type=pullrequests)

</div>

## 📫 联系我

想聊 Agent 编排、上下文工程，或者有 **AI Agent 应用开发实习** 的机会，都欢迎直接找我：

<div align="center">

[![Email](https://img.shields.io/badge/muyangrendequzhang%40foxmail.com-e85d4a?style=for-the-badge&logo=gmail&logoColor=white&labelColor=b83d35)](mailto:muyangrendequzhang@foxmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-muyangrendequzhang-25364a?style=for-the-badge&logo=github&logoColor=white)](https://github.com/muyangrendequzhang)

<sub>软件工程 · 2028 届</sub>

</div>

<!--
─────────────────────────────────────────────
  维护清单（这段注释不会在主页显示）
─────────────────────────────────────────────

【1】想给 AutoOnCall 放效果图
  把正文里「## 🚀 项目」下那行注释取消掉（就是写着
  「想放 AutoOnCall 效果图的话…」的那段 HTML 注释），
  并在本仓库根目录建 assets/ 目录，放入 autooncall.png。

【2】jssh-agent 的 4 张截图
  现在指向 raw.githubusercontent.com，GitHub 页面能正常显示，
  但国内网络直接打开链接会被重置（不影响主页渲染，因为 GitHub 走 camo 代理）。
  如果想让本地预览也正常，把图复制到本仓库 assets/ 后改成相对路径：
    <img src="./assets/dashboard.png" ... />

【3】GitHub 统计卡片
  github-readme-stats.vercel.app 在国内访问会超时。
  GitHub 页面渲染时由 camo 代理取图，通常能显示；
  若确实显示不出来，直接删掉「## 📊 GitHub」下的两张 <img>，
  保留下面的动态徽章即可（徽章走 img.shields.io，实测可用）。

【4】动态徽章会自动更新
  「已合并 PR」用 shields.io 的 dynamic/json 实时查询 GitHub API，
  数字会随你的 PR 状态自动变化，不需要手动改。
  （原来还有一枚「开放中 PR」，因当前开放数为 0 会显示 0，已移除；
    以后攒到几条开放中的 PR 想加回来，直接复制下面这行：）

  [![开放的 PR](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Fissues%3Fq%3Dis%253Apr%2Bauthor%253Amuyangrendequzhang%2Bis%253Aopen%2B-user%253Amuyangrendequzhang%26per_page%3D1&query=%24.total_count&label=%E5%BC%80%E6%94%BE%E4%B8%AD%20PR&color=168b83&style=flat-square)](https://github.com/search?q=is%3Apr+author%3Amuyangrendequzhang+is%3Aopen+-user%3Amuyangrendequzhang&type=pullrequests)

  注意：GitHub API 未认证请求限制 60 次/小时/IP，
  如果有人频繁刷新导致徽章显示 "invalid"，过一会儿会自动恢复。

【5】隐私处理（已按你的要求执行）
  - 学校名称：已全文移除，徽章与正文只保留「软件工程 · 2028 届」。
  - 地址：已移除「福建 · 厦门」徽章及页脚地点。
  - 公司全称：经历里改为「某电子口岸企业」（原名含城市，会间接暴露地址）。
  - 手机号：未公开。
  - 邮箱：965812158@qq.com → muyangrendequzhang@foxmail.com（顶部与页脚两处均已改）。
  - muyangren-ai 仓库：按你的要求未在主页提及。

  想恢复某一项时，直接把对应文字加回来即可，不影响其余结构。

【6】其他项目与荣誉（为聚焦 AI Agent 方向未写入正文）
  想补的话，在「## 💼 经历」后加一节即可：
    ## 🏆 荣誉
    - 第十六届蓝桥杯（省赛）C++ 开发组 二等奖（2025.04）
    - 第十五届 MathorCup 数学应用挑战赛（省赛）团体三等奖（2025.05）
    - CET-4 / CET-6
  注：竞赛区块如需保留赛区信息，同样会带出省份，自行权衡。
-->
