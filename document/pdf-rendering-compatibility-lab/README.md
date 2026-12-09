# PDF Rendering Compatibility Lab

## 1. 项目定位

**PDF Rendering Compatibility Lab** 是一个面向开发人员的 PDF 渲染兼容性测试平台。

平台通过加载不同 PDF 渲染引擎及其不同版本，对同一份 PDF 进行渲染，并提供多实例展示、渲染结果对比、差异分析和问题复现能力。

项目重点回答以下问题：

- 同一份 PDF 在不同渲染引擎下是否存在显示差异？
- 同一渲染引擎的不同版本，渲染结果是否发生变化？
- 不同渲染配置是否会影响最终结果？
- 如何快速复现和定位 PDF 渲染问题？

核心操作是：**对比、分析、复现。**

本项目不是 PDF 阅读器、PDF 编辑器，也不是 PDF 处理工具集合，而是一个专注于 PDF 渲染兼容性验证的实验室。

## 2. 产品目标与范围

### 2.1 核心目标

1. 支持加载本地 PDF 文件。
2. 支持多种 PDF 渲染引擎及同一引擎的多个版本。
3. 支持多个渲染实例同时运行。
4. 支持灵活组合不同渲染实例。
5. 支持渲染结果的可视化对比。
6. 支持查看渲染日志、状态和性能指标。
7. 支持保存测试记录，方便问题复现。

### 2.2 首期范围

第一阶段以 PDF.js 为主要目标，重点验证：

- 同一 PDF 在不同 PDF.js 版本下的渲染差异。
- 多个版本同时运行时的隔离能力。
- 多实例工作台的组合能力。
- 内置版本和官方 CDN 版本的加载能力。
- 渲染结果和基础性能信息的采集能力。

后续再扩展 PDFium、MuPDF 等其他渲染引擎。

## 3. 核心产品功能

### 3.1 PDF 文件管理

支持用户从本地选择或拖拽 PDF 文件。

基本功能：

- 选择 PDF 文件、拖拽文件。
- 展示文件名称、大小、页数等基本信息。
- 替换当前 PDF。
- 清除当前 PDF。

PDF 文件优先在浏览器本地处理，不要求上传到服务端。

### 3.2 渲染引擎与版本管理

平台通过统一的引擎定义管理不同 PDF 渲染引擎。首期支持 PDF.js，后续可扩展 PDFium、MuPDF。

每个引擎需要定义：

- 引擎标识和名称。
- 支持的版本。
- 资源解析方式。
- 渲染适配器。
- 支持的配置项和能力。

同一引擎的多个版本可以并行运行。版本资源只支持以下两种来源：

**Built-in：内置版本**

- 项目内置少量常用版本。
- 用户可以直接选择并使用。
- 不需要额外从 CDN 获取对应版本的主库资源。

**CDN：官方版本**

- 提供常用版本快捷选择。
- 用户可以输入指定版本号。
- 平台根据对应引擎的官方资源规则，从官方发布渠道或 CDN 加载该版本。
- 不需要将所有版本预先打包到项目中。

用户输入版本号，仅代表选择官方发布的对应版本，不代表可以自定义资源。

第一阶段不支持自定义 JS Entry、Worker、WASM 或其他依赖资源地址，也不支持加载用户自行构建或修改的引擎资源。

资源加载需要进行基本校验：

- 版本是否存在。
- 资源 URL 是否有效、是否能够正常访问。
- 是否存在跨域问题。
- Worker 等必要依赖是否能够正常加载。
- 主库与 Worker 是否属于同一版本及兼容的构建体系。

不同引擎的官方资源结构可能不同，因此每个引擎需要实现自己的 CDN Resolver，不能简单地通过拼接版本号生成所有资源地址。

### 3.3 渲染实例管理

一个 Renderer Instance 代表一次独立的 PDF 渲染运行环境。

每个实例包含：

- 实例 ID。
- 渲染引擎和版本。
- 资源信息。
- 渲染配置。
- 当前 PDF。
- 当前页码。
- 渲染状态。
- 日志和性能信息。

支持创建、删除、重新加载实例，以及切换引擎、版本和渲染配置。不同实例之间相互独立，一个实例出现异常不应影响其他实例。

### 3.4 渲染配置

每个渲染实例可以独立配置渲染参数。首期考虑：

- DPR。
- Scale。
- 文本图层开关。
- 注释图层开关。
- 字体相关配置。
- 图像处理相关配置。

具体配置项应根据不同引擎的实际能力定义。不要求所有引擎支持完全相同的配置；对于不支持的能力，需要明确标记，而不是模拟实现。

### 3.5 工作台与展示布局

平台使用统一的 Workspace 管理多个 Renderer Instance。

单引擎展示和多引擎展示不是两个独立页面，而是同一个工作台的不同组合方式。

支持：

- 单实例展示。
- 双实例并排展示。
- 多实例网格或多列展示。
- 调整实例顺序。
- 添加和删除实例。
- 调整展示布局。

布局变化不应导致渲染实例重新初始化。删除一个实例不应影响其他实例。切换某个实例的引擎或版本，只需要替换对应实例。

### 3.6 多实例同步操作

支持实例之间的同步操作：

- 同步翻页。
- 同步缩放。
- 同步滚动。

同时保留独立操作模式。同步能力由 Workspace 层负责，不应依赖某个具体渲染引擎的内部 API。

### 3.7 渲染结果对比

首期支持：

- 并排对比。
- 透明度叠加。
- 像素差异高亮。

后续可以扩展差异像素比例、差异区域定位、差异坐标展示、局部区域放大和对比结果报告。

进行图像对比时，需要尽量统一页面尺寸、DPR、Scale 和输出分辨率，避免将配置差异误判为引擎渲染差异。同时需要考虑字体抗锯齿、颜色管理等因素带来的正常像素差异，并允许设置合理的比较容差。

### 3.8 日志与性能监控

每个渲染实例独立记录运行信息。

**运行状态**

- 初始化状态。
- PDF 加载状态。
- 页面渲染状态。
- 渲染完成状态。
- 错误状态。

**异常日志**

- 引擎初始化异常。
- PDF 加载失败。
- Worker 加载失败。
- WASM 加载失败。
- 页面渲染异常。
- 资源加载异常。

**性能信息**

- 初始化耗时。
- PDF 加载耗时。
- 页面渲染耗时。
- 页面尺寸。
- 渲染配置。

性能数据应来自真实运行过程，不使用模拟数据。

### 3.9 测试记录

支持保存测试记录，方便后续复现问题。记录内容包括：

- PDF 文件 SHA-256。
- 引擎名称和版本。
- 资源来源。
- 渲染配置。
- 浏览器和操作系统信息。
- 测试时间。
- 渲染状态、日志和对比结果。

第一阶段使用 IndexedDB 在浏览器本地保存，不引入用户系统和服务端数据库。

## 4. 总体架构

项目采用分层架构，将应用交互、工作台管理、渲染实例管理、资源加载和具体引擎运行环境分离。

```text
PDF Rendering Platform
│
├── Application Layer
│   └── UI / PDF File / User Interaction
│
├── Workspace Layer
│   ├── Workspace Manager
│   ├── Layout Manager
│   └── Synchronization
│
├── Renderer Instance Manager
│   ├── Instance Lifecycle
│   ├── Instance State
│   └── Instance Communication
│
├── Renderer Resource Loader
│   ├── Built-in Resolver
│   ├── CDN Resolver
│   └── Resource Manifest
│
├── Renderer Runtime
│   └── Renderer Adapter
│       ├── PDF.js
│       ├── PDFium
│       └── MuPDF
│
└── Comparison Engine
    ├── Image Comparison
    ├── Difference Analysis
    └── Performance Analysis
```

### 4.1 Application Layer

负责平台整体 UI 和用户交互：

- PDF 文件选择。
- 引擎和版本选择。
- 渲染配置管理。
- Workspace 展示。
- 实例操作。
- 对比结果展示。
- 日志和性能信息展示。

应用层不直接依赖具体 PDF 引擎的 API。

### 4.2 Workspace Layer

负责组织多个 Renderer Instance：

- 管理工作台和实例排列。
- 管理展示布局。
- 管理同步操作。
- 管理实例之间的组合关系。

Workspace 不关心底层使用的是 PDF.js 还是 PDFium。

### 4.3 Renderer Instance Manager

负责渲染实例的生命周期管理：

- 创建和销毁实例。
- 初始化渲染环境。
- 建立通信连接。
- 传递 PDF 文件和渲染配置。
- 接收渲染结果、运行状态和异常。
- 处理实例重建。

每个实例都应具备独立的生命周期。

### 4.4 Renderer Resource Loader

负责解析和加载渲染引擎资源，只支持两种资源来源：

- Built-in：项目内置版本。
- CDN：官方发布版本。

通过不同引擎对应的 Resolver 生成统一的 Resource Manifest。Manifest 描述某个引擎版本运行所需要的资源。具体资源字段根据引擎实际需要定义，不要求所有引擎都必须具有 Worker 或 WASM。

Renderer Runtime 只接收解析完成的资源清单，不需要关心资源是从内置版本还是官方 CDN 获取的。

```text
Renderer Resource Loader
├── Built-in Resolver
├── CDN Resolver
└── Resource Manifest
```

### 4.5 Renderer Runtime 与运行时隔离

这是项目中最重要的隔离层。

**一个 Renderer Instance = 一个独立、可创建、可销毁、可替换的渲染运行环境。**

推荐使用独立 iframe 作为运行环境。每个 iframe 拥有独立的：

- JavaScript 执行上下文。
- DOM 和 Canvas。
- 引擎依赖。
- Worker。
- WASM 实例。
- 渲染状态。

主应用不直接调用 PDF.js、PDFium 等引擎 API，而是通过通信协议与 iframe 交互。不同实例之间不能共享引擎全局变量、引擎对象或 Worker。

**通信方式**

推荐使用 MessageChannel，为每个 Renderer Instance 建立独立通信通道。通信消息需要包含：

- `instanceId`
- `requestId`
- `action`
- `payload`

PDF 文件通过 ArrayBuffer 传递，渲染结果可根据需要通过 ImageBitmap 等方式传递。

**隔离边界**

iframe 可以隔离 JavaScript 执行上下文，但不代表每个实例拥有独立的操作系统进程，也不能完全隔离 CPU 和内存资源。因此还需要：

- 控制同时运行的实例数量。
- 支持渲染超时和取消渲染。
- 实例销毁时及时释放 PDF、页面和 Canvas 资源。
- 实例异常时支持独立销毁和重建。

生产部署时，建议主应用与渲染 Runtime 使用不同 Origin，并结合 iframe sandbox、CSP 和消息来源校验，降低第三方渲染资源对主应用的影响。

### 4.6 Renderer Adapter

不同引擎通过 Adapter 接入统一的 Renderer Runtime。Adapter 负责将具体引擎的 API 转换为统一的操作接口。

首期实现 PDF.js Adapter。后续扩展 PDFium、MuPDF 时，不应要求修改 Workspace 和 Application 层。

不同引擎的能力可能存在差异，因此 Adapter 需要提供能力描述，供上层判断某项功能是否可用。

### 4.7 Comparison Engine

负责处理不同渲染实例的输出结果：

- 获取渲染图像。
- 统一图像尺寸。
- 进行图像叠加。
- 计算像素差异。
- 高亮差异区域。
- 汇总性能数据。

Comparison Engine 不直接依赖具体 PDF 引擎。

## 5. 核心数据模型

以下是核心模型的概念性 TypeScript 定义，后续实现时应进一步落实为明确类型。

### 5.1 RendererEngineDefinition

描述一个渲染引擎。

```ts
interface RendererEngineDefinition {
  id: string;
  name: string;
  versions: RendererVersionDefinition[];
}
```

### 5.2 RendererVersionDefinition

描述某个引擎的具体版本。

```ts
interface RendererVersionDefinition {
  id: string;
  version: string;
  source: 'builtin' | 'cdn';
  capabilities: string[];
}
```

### 5.3 RendererResourceManifest

描述运行某个版本所需要的资源。

```ts
interface RendererResourceManifest {
  engineId: string;
  version: string;
  source: 'builtin' | 'cdn';
  resources: {
    entry: string;
    worker?: string;
    wasm?: string[];
    assets?: Record<string, string>;
  };
}
```

以上字段为通用示意。不同引擎的实际资源结构由对应 Resolver 负责解析，不应强制所有引擎使用相同的资源结构。

### 5.4 RendererInstance

描述一个独立渲染实例。

```ts
interface RendererInstance {
  id: string;
  engineId: string;
  version: string;
  resourceManifest: RendererResourceManifest;
  config: Record<string, unknown>;
  status:
    | 'initializing'
    | 'ready'
    | 'loading'
    | 'rendering'
    | 'error'
    | 'destroyed';
}
```

### 5.5 RendererWorkspace

描述一个工作台。

```ts
interface RendererWorkspace {
  id: string;
  instances: RendererInstance[];
  layout: 'single' | 'split' | 'grid';
  sync: {
    page: boolean;
    zoom: boolean;
    scroll: boolean;
  };
}
```

## 6. 关键技术约束

### 6.1 实例隔离

- 每个 Renderer Instance 使用独立 iframe。
- 不同引擎和版本不能共享运行时全局变量。
- 每个实例独立创建和销毁 Worker。
- 单实例失败不能导致整个工作台崩溃。

### 6.2 资源加载

- 只允许加载项目内置版本或官方发布版本。
- 用户输入版本号时，只能解析为对应的官方版本。
- 不允许用户输入自定义资源 URL。
- 不同引擎使用各自的资源解析规则。
- PDF.js 主库和 Worker 必须保持版本及构建体系一致。
- 需要处理 CDN 跨域和 Worker 加载限制。
- 不应假设远程 Worker 可以直接加载，具体策略需要针对引擎验证。
- 版本资源应使用稳定、不可变的官方版本地址。

### 6.3 渲染性能

- 控制同时运行的渲染实例数量。
- 支持取消不再需要的渲染任务。
- 实例销毁时及时释放资源。
- 避免重复加载相同 PDF。
- 根据实际情况控制 Canvas 和图像缓存。

### 6.4 图像比较

- 尽量统一图像尺寸和分辨率。
- 考虑字体抗锯齿和颜色管理差异。
- 支持设置像素比较容差。
- 避免将正常渲染差异误判为引擎缺陷。

### 6.5 本地优先

第一阶段不需要用户系统、云端 PDF 存储或服务端数据库。主要计算工作在浏览器本地完成：

- PDF 文件读取。
- 引擎渲染。
- Canvas 图像处理。
- 差异分析。
- 测试记录保存。

## 7. 技术选型

| 模块 | 技术选型 |
|---|---|
| 前端应用 | Next.js + React |
| 运行环境隔离 | iframe |
| 实例通信 | MessageChannel |
| 首期渲染引擎 | PDF.js |
| 后续渲染引擎 | PDFium、MuPDF |
| 图像展示 | Canvas |
| 图像传输 | ImageBitmap |
| 文件读取 | File API、ArrayBuffer |
| 资源管理 | Resource Resolver |
| 本地持久化 | IndexedDB |
| 图像比较 | Canvas / 像素分析 |

技术选型以简单、可扩展和浏览器本地运行优先。

## 8. 项目实施计划

### Phase 1：PDF.js 多版本渲染平台

目标：完成核心架构和多版本渲染能力。

主要工作：

1. 搭建基础 Web 应用。
2. 实现 PDF 文件管理。
3. 实现 Renderer Instance Manager。
4. 实现独立 iframe Runtime。
5. 实现 MessageChannel 通信。
6. 实现 PDF.js Adapter。
7. 实现 Built-in Resolver。
8. 实现 CDN Resolver。
9. 支持少量常用内置版本。
10. 支持选择官方 CDN 版本。
11. 支持输入版本号加载对应官方版本。
12. 实现多实例工作台。
13. 实现单列、双列和网格布局。
14. 实现同步翻页和缩放。
15. 实现基础日志和性能监控。

### Phase 2：多引擎扩展

目标：支持不同 PDF 渲染引擎。

主要工作：

1. 实现 PDFium Adapter。
2. 实现 MuPDF Adapter。
3. 为不同引擎实现资源解析规则。
4. 完善引擎能力描述。
5. 验证多引擎同时运行。
6. 验证不同引擎之间的隔离能力。

### Phase 3：渲染差异分析

目标：完善 PDF 渲染兼容性测试能力。

主要工作：

1. 实现透明度叠加。
2. 实现像素差异高亮。
3. 实现差异区域定位。
4. 实现差异像素比例。
5. 完善性能数据对比。
6. 实现测试记录管理。
7. 支持测试结果导出。

## 9. 第一阶段验收标准

1. 能够选择和加载本地 PDF。
2. 至少支持三个不同 PDF.js 官方版本。
3. 支持项目内置版本。
4. 支持从官方 CDN 动态加载版本。
5. 支持输入版本号加载未预置的官方版本。
6. 不支持自定义资源 URL。
7. 不同版本运行在独立 iframe 中。
8. 不同实例使用独立的 Worker 和运行时依赖。
9. 同一份 PDF 可以同时交给多个实例渲染。
10. 支持单实例、双实例和多实例展示。
11. 支持同步翻页和缩放。
12. 删除一个实例不影响其他实例。
13. 单实例异常不导致整个工作台崩溃。
14. 切换布局不需要重新初始化实例。
15. 增加新的官方版本时，不需要修改主应用业务逻辑，只需扩展对应引擎的版本配置和资源解析规则。

## 10. 第一阶段非目标

第一阶段暂时不考虑：

- 用户登录和权限系统。
- 云端 PDF 文件存储。
- PDF 编辑和批注。
- PDF 格式转换工具集合。
- 自动化测试集群。
- 大规模并发渲染。
- 完整测试管理后台。
- 所有引擎版本预先打包。
- 用户自定义 JS、Worker、WASM 等资源地址。
- 用户自行构建的引擎接入。

## 11. 核心设计原则

1. **渲染实例独立隔离**：每个实例拥有独立运行环境，避免不同引擎和版本互相影响。
2. **渲染与展示解耦**：Renderer Instance 负责渲染，Workspace 负责组织和展示，两者不互相绑定。
3. **多实例自由组合**：单引擎、多版本、多引擎使用同一套工作台架构。
4. **引擎接入标准化**：通过 Adapter 和 Resolver 接入新引擎，不影响上层业务。
5. **资源来源简单可控**：首期只支持 Built-in 和官方 CDN，不引入自定义资源管理。
6. **本地优先**：尽量在浏览器完成文件读取、渲染、图像比较和记录保存。
7. **按阶段扩展**：先完成 PDF.js 多版本验证，再扩展多引擎和高级差异分析。

**最终目标：构建一个可以灵活组合不同 PDF 渲染引擎及版本，并能够独立运行、对比和分析渲染结果的 PDF 渲染兼容性实验室。**
