# DSS功能简介

DSS作为一站式数据应用开发门户，定位为闭环涵盖数据应用的全流程，将满足从数据ETL、数据研发、可视化展现、数据治理、数据输出到工作流调度的数据应用全生命周期开发场景。

现已经集成的组件，如下图所示：

![functions](https://github.com/WeBankFinTech/DataSphereStudio/blob/master/images/zh_CN/chapter3/manual/functions.png)

- **工作流服务——Workflow**: 支持工作流的托拉拽生成，支持串连打通所有已集成的组件，支持实时执行，支持发布到工作流调度系统。

- 数据研发———Scriptis：为DSS集成数据开发能力，支持各类型脚本语言的在线开发，详细使用文档请点击[Scriptis使用手册](https://github.com/WeBankFinTech/Scriptis/blob/master/docs/zh_CN/ch4/Scriptis%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C.md)

- 数据可视化——Visualis: 提供可视化能力，允许数据大屏和仪表盘作为DSS应用开发节点，详细使用文档请点击[Visualis使用手册](https://github.com/WeBankFinTech/Visualis)；

- 数据发送——SendEmail: 为DSS集成数据发送能力，支持Table，DashBoard，文本等的发送；

- 数据质量——Qualitis： 为DSS集成数据校验能力，将数据质量系统集成到DSS工作流开发中，对数据完整性、正确性等进行校验，详细使用文档请点击[Qualitis使用手册](https://github.com/WeBankFinTech/Qualitis/blob/master/docs/zh_CN/ch1/%E7%94%A8%E6%88%B7%E6%89%8B%E5%86%8C.md)；

- 信号节点：信号的发送和接收，用于信号跨工程和工作流的传递，需要配对使用；

- 功能节点：连接节点（空节点），用于做连接用，子工作流，用于工作流嵌套。

更多信息，请查看右侧导航栏！