# b30179 · AI 应用开发与 FDE

**计算机科学与技术 · 2027 届 · 寻找 AI 应用开发 / FDE 实习**

[联系邮箱](mailto:2394252752@qq.com)

## 重点项目

### [Steven 校园行政 AI 助手](https://github.com/b30179/mzx-steven-admin)

某中学的报价、标书和盘点资料散在扫描件、Word 和 Excel 里。Steven 把录入、人工确认、独立审批和文件归档接到同一工作台，行政人员可以按事项找回当时审批和导出的版本。

我负责梳理业务规则、推进三模块开发和验收。独立 Windows runner 用发布的同一份 ZIP 验证了标书、采购和库存的审批、双版本导出和重启回查。

[**看中文录屏**](https://b30179.github.io/mzx-steven-admin/windows-demo/) · [**看 Windows 验收证据**](https://github.com/b30179/mzx-steven-admin/blob/main/docs/showcase/windows-portable-validation.md) · [下载 Windows 版](https://github.com/b30179/mzx-steven-admin/releases/tag/v1.1.0) · [报价字段实测](https://github.com/b30179/mzx-steven-admin/blob/main/docs/showcase/quote-field-evaluation.md)

### [多 Agent 合同合规审查](https://github.com/b30179/contract-compliance-review)

长合同的初审难在定位原句、核对候选依据，以及确认修订有没有处理原来的问题。系统用 LangGraph 串起条款抽取、场景路由、规则检查与报告生成，复核人员可以从报告回到原文，再登记意见、比较修订和跟进履约。

这是我的本科毕业设计。我负责确定功能范围、拆解开发任务和定义验收。证据包含冻结规则样本、45 项原文定位与引用回归，以及法规索引切换的隔离实测。

[**看中文录屏**](https://b30179.github.io/contract-compliance-review/) · [**看评测与复现**](https://github.com/b30179/contract-compliance-review/blob/main/docs/showcase/evaluation-evidence.md) · [索引切换验收](https://github.com/b30179/contract-compliance-review/blob/main/docs/reports/W103_report.md) · [四步审查案例](https://github.com/b30179/contract-compliance-review/blob/main/docs/showcase/sample-contract-review.md)

## 其他实践

- **SteamSense 游戏智能雷达**。将自然语言偏好转成候选搜索、排序和推荐理由。固定样例可体验偏好解析、单游戏分析和双游戏对比。 [看推荐样例](https://b30179.github.io/steam-sense/#recommend) · [比较两款游戏](https://b30179.github.io/steam-sense/#compare) · [源码](https://github.com/b30179/steam-sense)
- **全域旅游规划助手**。用工具调用把天气、地点与知识库结果接进多轮对话。两轮样例展示如何只修改指定日期，并在页面回查工具输出。 [广州两日游演示](https://github.com/b30179/All-Area-Tourism-Planning-Assistant#两轮演示)
- **敏感信息抽取**。负责需求拆解、技术选型和架构把关，采用规则引擎与 OCR 后处理，项目获 2026 年广东省大学生计算机设计大赛相关赛道省三等奖。
- **AI 辅助研发**。使用 Codex、Claude Code 和 MCP 支持任务拆解、编码与复核。实现过 Node.js / stdio 只读 MCP 工具，用于在隔离工作区核对代码。

**常用技术** · Python、FastAPI、LangGraph、RAG、PaddleOCR、Next.js、TypeScript、PostgreSQL、Docker、pytest
