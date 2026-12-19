# Documents

本目录用于存放主题相对完整、适合持续阅读和分享的文档。

## 文档目录

- [PDF Rendering Compatibility Lab](./pdf-rendering-compatibility-lab/README.md)：设计一个面向开发人员的 PDF 渲染兼容性测试平台，支持多引擎/多版本独立渲染、多实例工作台组合、渲染结果对比及本地测试记录。
- [服务端系统架构演化指南](./server-architecture-evolution/README.md)：以商城业务为例，从最初的前端、后端和数据库，逐步演化到大型、高可用、云原生服务端系统。包含分阶段架构、技术栈变化、业务案例、架构图和演化决策。
- [Vue Router — 核心原理模拟实现与可视化演示](<./Vue Router — 核心原理模拟实现与可视化演示/README.md>)：通过自主实现一套简化路由系统，配合源码解析和可视化演示，讲解 History / Hash 两种模式下的前端路由核心原理。
- [Vue 3 列表渲染 Key 差异可视化实验设计文档](<./Vue 3 列表渲染 Key 差异可视化实验设计文档/README.md>)：设计一个可交互实验，对比未配置 key、index key、不稳定唯一 key 和稳定唯一 key 四种策略对 VNode Diff、DOM 复用及组件内部状态的影响。
- [HTTP API Definition Converter Skill 设计文档](./http-api-definition-converter/README.md)：以统一的 HTTP API Definition Model 为枢纽，通过大模型理解多形态接口文档并归一化建模，再转换为 TypeScript、OpenAPI 等目标格式。含形式化模型定义（`model/`）与端到端案例（`examples/`）。
- [在线笔试系统设计文档](./online-exam-system/README.md)：以学习为目的的移动端在线笔试系统产品文档，重点复刻笔试流程与前端媒体能力（采集、录制、转码、截图、上传、监控自愈），包含功能需求、流程与状态、运行时观测与诊断、验收清单及技术学习映射；服务端与检测服务保持最小化与函数模拟。
