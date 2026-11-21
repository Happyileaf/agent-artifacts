# Frontend Storage Demo — 项目设计文档

## 1. 项目概述

### 1.1 项目名称

`frontend-storage-demo`

项目定位：前端本地存储技术实验平台（Browser Storage Playground）。

### 1.2 项目背景

本项目是《前端本地存储：原理、机制与工程实践》技术文档的配套演示项目。

项目围绕浏览器本地存储技术，通过可交互的实验场景，帮助开发者理解不同存储技术的工作原理、适用场景、生命周期、数据隔离、性能特点以及工程实践中的常见问题。

项目不仅提供独立的技术 Demo，还通过综合案例展示多种存储技术在实际业务中的组合使用方式。

### 1.3 项目目标

主要包含三个方面：

1. **理解技术机制**：通过真实浏览器 API 和可视化实验，理解不同存储技术的工作原理。
2. **掌握技术选型**：理解不同存储技术的优缺点，能够根据实际需求选择合适的方案。
3. **理解工程实践**：掌握存储生命周期、容量、安全性、跨标签页通信、数据迁移和离线访问等工程问题。

### 1.4 核心设计原则

#### 原则一：使用真实浏览器 API

所有实验必须使用真实的浏览器 API，而不是通过模拟对象或自定义实现模拟浏览器行为。

例如：

- localStorage：使用真实的 `window.localStorage`。
- sessionStorage：使用真实的 `window.sessionStorage`。
- IndexedDB：使用真实的数据库、Object Store 和 Transaction。
- Cookie：使用真实的 Cookie 和 HTTP 请求。
- Cache API：使用真实的 Cache Storage。
- Service Worker：使用真实的 Service Worker 注册及请求拦截机制。

#### 原则二：交互优先

项目不是代码片段展示平台，而是一个可以实际操作的技术实验平台。

每个实验都应该具备：

- 实验背景和目标。
- 可操作的交互界面。
- 实时实验结果。
- 关键机制解释。
- 对应的完整源码。

#### 原则三：独立实验与综合案例并存

独立实验用于理解单一技术的工作机制。

综合案例用于理解多种技术在实际业务中的组合使用。

两者相互补充，但不应该产生实现层面的依赖。

#### 原则四：可观察、可验证、可重置

实验不仅需要展示最终结果，还应该尽可能展示操作过程、事件、请求和数据变化。

每个实验都需要具备独立重置能力，避免不同实验之间的数据相互影响。

---

## 2. 技术选型

项目采用轻量化技术栈，尽可能使用原生 Web 技术，避免框架和第三方库掩盖浏览器 API 的底层机制。

| 技术 | 用途 |
|---|---|
| Vite | 开发服务器及构建工具 |
| TypeScript | 类型约束 |
| HTML | 页面结构 |
| CSS | 页面样式 |
| Browser APIs | 实际实验操作 |
| Node.js | Cookie 服务端实验及辅助服务 |

### 2.1 技术约束

1. 不引入 Vue、React 等前端框架。
2. 不引入复杂的状态管理库。
3. 不引入大型 UI 组件库。
4. 优先使用原生 DOM API 实现交互。
5. 实验逻辑直接调用对应的浏览器原生 API。
6. 不为了抽象而引入复杂的通用存储框架。

项目本身也是学习浏览器 API 的一部分，不应该让框架抽象遮蔽浏览器原生机制。

---

## 3. 功能模块设计

整个项目分为六个主要模块：

1. 基础认知
2. Cookie
3. Web Storage
4. IndexedDB
5. 缓存与离线
6. 综合案例

### 3.1 基础认知

该模块用于建立浏览器存储技术的整体认知。

主要内容：

- 浏览器存储技术全景图。
- Cookie、Web Storage、IndexedDB、Cache API、OPFS 的定位。
- Origin 组成及同源隔离。
- 存储生命周期对比。
- 浏览器存储容量查询。
- `navigator.storage.estimate()`。
- `navigator.storage.persist()`。

#### 同源策略实验

提供交互式实验，让用户理解不同 Origin 之间的存储隔离。

| 地址 | 与基准地址是否同源 |
|---|---|
| http://localhost:5173 | 是 |
| http://localhost:5174 | 否，端口不同 |
| https://localhost:5173 | 否，协议不同 |
| http://127.0.0.1:5173 | 否，主机不同 |

通过不同端口启动多个实验页面，观察不同 Origin 下的存储隔离情况。

### 3.2 Cookie

包含三个实验。

#### 实验 01：Cookie 与 localStorage

实验目标：

理解 Cookie 和 localStorage 在存储机制、数据访问、HTTP 请求携带行为等方面的区别。

主要交互：

- 设置 Cookie。
- 设置 localStorage。
- 查看两种存储的数据。
- 发起 HTTP 请求。
- 观察请求中携带的 Cookie。
- 对比 JavaScript 访问能力。

#### 实验 02：Cookie 生命周期

实验目标：

理解 Cookie 的生命周期及相关属性。

主要交互：

- 设置 Session Cookie。
- 设置持久化 Cookie。
- 修改 Max-Age。
- 修改 Expires。
- 修改 Path。
- 修改 Domain。
- 观察 Cookie 的有效范围及过期行为。

#### 实验 03：HttpOnly 与 Secure

实验目标：

理解 Cookie 的安全属性及其作用。

主要交互：

- 通过服务端设置 HttpOnly Cookie。
- 通过 JavaScript 尝试读取 Cookie。
- 发起 HTTP 请求。
- 观察 Cookie 是否被携带。
- 对比 Secure 和 SameSite 等属性的影响。

注意：

HttpOnly Cookie 必须由服务端通过 `Set-Cookie` 响应头设置，不能通过 JavaScript 设置。

Secure、跨站 Cookie 等实验需要考虑 HTTPS 和域名环境，不能简单地将所有行为放在普通 HTTP 环境下验证。

### 3.3 Web Storage

包含四个实验。

#### 实验 04：localStorage 与 sessionStorage 生命周期

实验目标：

理解两种存储的生命周期及其在不同浏览器标签页之间的行为差异。

主要交互：

- 分别写入 localStorage 和 sessionStorage。
- 刷新页面。
- 打开新标签页。
- 复制标签页。
- 关闭标签页。
- 观察数据变化。

#### 实验 05：localStorage 同步 API 性能实验

实验目标：

理解 localStorage 同步 API 对主线程的影响。

主要交互：

- 自定义数据大小。
- 自定义操作次数。
- 执行批量写入。
- 执行批量读取。
- 测量执行耗时。
- 观察主线程阻塞情况。

实验结果应该展示实际测量数据，不预设固定性能结论。

#### 实验 06：Storage Event 跨标签页通信

实验目标：

理解 Storage Event 的触发机制及其跨标签页通信行为。

主要交互：

- 打开新的浏览器标签页。
- 在一个标签页中修改 localStorage。
- 在另一个标签页中监听 Storage Event。
- 展示事件发生时间。
- 展示 key、oldValue、newValue。
- 对比事件发送方和接收方。

必须使用真实的多个浏览器标签页，不能通过模拟对象代替。

#### 实验 07：JSON 序列化与数据恢复

实验目标：

理解 localStorage 只能存储字符串，以及 JSON 序列化和反序列化的限制。

主要交互：

提供不同类型的预置数据：

- Object。
- Array。
- Date。
- Map。
- undefined。
- 循环引用。

展示：

- 原始数据。
- JSON.stringify 结果。
- JSON.parse 结果。
- 序列化异常。
- 数据恢复后的类型差异。

### 3.4 IndexedDB

包含四个实验。

#### 实验 08：localStorage 与 IndexedDB 存储对比

实验目标：

理解两种存储方式在数据结构、操作模式、容量和性能方面的差异。

主要交互：

- 使用 localStorage 存储数据。
- 使用 IndexedDB 存储数据。
- 执行批量写入和读取。
- 测量操作耗时。
- 对比数据组织形式。
- 观察不同数据量下的实际表现。

#### 实验 09：IndexedDB 事务与数据一致性

实验目标：

理解 IndexedDB Transaction 的基本机制及事务回滚。

实验场景：银行账户转账。

主要交互：

1. 展示账户 A 和账户 B 的余额。
2. 输入转账金额。
3. 执行转账事务。
4. 在指定步骤人为制造异常。
5. 观察事务是否提交或回滚。
6. 对比事务执行前后的账户余额。

需要区分 Request 的成功状态与 Transaction 的最终提交状态。

#### 实验 10：IndexedDB 索引查询

实验目标：

理解 Object Store、Index 以及索引查询机制。

主要交互：

- 创建 Object Store。
- 插入多条数据。
- 创建索引。
- 执行全量查询。
- 通过索引查询。
- 对比查询结果。
- 展示查询执行过程。

#### 实验 11：IndexedDB 数据库版本升级

实验目标：

理解 IndexedDB 数据库版本及数据库结构迁移机制。

主要交互：

- 创建 V1 数据库。
- 创建 V1 Object Store。
- 写入初始数据。
- 升级至 V2。
- 新增 Object Store 或 Index。
- 展示升级过程。
- 对比升级前后的数据库结构及数据。

需要关注数据库连接、`versionchange` 和 `blocked` 等实际场景。

### 3.5 缓存与离线

包含一个核心实验。

#### 实验 12：Cache API 与 IndexedDB

实验目标：

理解 Cache API 与 IndexedDB 的定位区别，以及 Service Worker 如何配合 Cache API 实现离线访问。

主要交互：

- 注册 Service Worker。
- 查看 Service Worker 状态。
- 查看 Cache Storage。
- 缓存静态资源。
- 发起资源请求。
- 观察缓存命中和未命中。
- 切换离线状态。
- 验证离线访问。

重点展示：

- Cache Storage 中的缓存内容。
- Service Worker 生命周期。
- 请求拦截。
- 缓存命中情况。
- 离线访问能力。

### 3.6 综合案例：离线任务管理应用

实现一个完整、可独立使用的离线任务管理应用。

功能：

- 新增任务。
- 修改任务。
- 删除任务。
- 任务列表展示。
- 任务持久化。
- 离线访问。
- 多标签页数据同步。
- 主题设置。
- 静态资源缓存。

技术分工：

| 技术 | 职责 |
|---|---|
| IndexedDB | 任务数据持久化 |
| localStorage | 主题偏好设置 |
| BroadcastChannel | 多标签页数据变更通知 |
| Cache API | 静态资源缓存 |
| Service Worker | 离线请求拦截 |

额外实验：

模拟多个标签页同时修改同一条任务，观察数据冲突，并演示冲突检测策略。

综合案例应该是一个独立的应用，不依赖前面独立实验的实现。

---

## 4. 页面与交互设计

### 4.1 页面整体布局

采用左侧导航 + 右侧实验工作区的布局。

导航结构：

```text
首页
│
├── 基础认知
│   ├── 浏览器存储体系
│   ├── 同源策略与存储隔离
│   ├── 存储生命周期
│   └── 存储容量与配额
│
├── Cookie
│   ├── 01 Cookie 与 localStorage
│   ├── 02 Cookie 生命周期
│   └── 03 HttpOnly 与 Secure
│
├── Web Storage
│   ├── 04 localStorage 与 sessionStorage
│   ├── 05 同步 API 性能实验
│   ├── 06 Storage Event
│   └── 07 JSON 序列化与恢复
│
├── IndexedDB
│   ├── 08 存储性能对比
│   ├── 09 事务与数据一致性
│   ├── 10 索引查询
│   └── 11 数据库版本升级
│
├── 缓存与离线
│   └── 12 Cache API 与 IndexedDB
│
└── 综合案例
    └── 离线任务管理
```

### 4.2 实验页面统一布局

所有独立实验使用统一的页面结构。

每个实验包含五个区域：

| 区域 | 内容 |
|---|---|
| 实验说明 | 实验背景、目标、核心问题 |
| 操作面板 | 输入参数、执行操作 |
| 结果观察 | 数据、事件、请求、性能结果 |
| 原理分析 | 现象解释、注意事项 |
| 源码查看 | 完整实验实现源码 |

实验界面应该根据具体实验类型调整交互形式，但整体结构保持一致。

例如 Storage Event 实验：

**实验说明**

理解 localStorage 修改后，其他同源标签页如何接收 Storage Event。

**操作面板**

- Key 输入。
- Value 输入。
- 写入 localStorage。
- 删除 Key。
- 打开新标签页。

**结果观察**

展示：

- 事件接收状态。
- key。
- oldValue。
- newValue。
- 事件发生时间。
- 当前标签页 ID。

**原理分析**

解释当前页面写入 localStorage 时，不会收到自己触发的 Storage Event，其他符合条件的同源页面才会收到。

**源码查看**

展示完整的事件监听代码及对应实现。

---

## 5. 项目目录结构

采用相对扁平的目录结构，避免不必要的多层级抽象。

```text
frontend-storage-demo/
│
├── README.md
├── package.json
├── tsconfig.json
├── vite.config.ts
├── index.html
│
├── public/
│   ├── icons/
│   └── sw.js
│
├── server/
│   ├── index.ts
│   └── cookie.ts
│
└── src/
    │
    ├── main.ts
    ├── app.ts
    ├── router.ts
    │
    ├── styles/
    │   ├── global.css
    │   └── layout.css
    │
    ├── components/
    │   ├── navigation.ts
    │   ├── experiment-layout.ts
    │   ├── code-viewer.ts
    │   ├── result-panel.ts
    │   └── storage-inspector.ts
    │
    ├── experiments/
    │   ├── cookie/
    │   │   ├── basic.ts
    │   │   ├── lifecycle.ts
    │   │   └── security.ts
    │   │
    │   ├── web-storage/
    │   │   ├── lifecycle.ts
    │   │   ├── performance.ts
    │   │   ├── storage-event.ts
    │   │   └── serialization.ts
    │   │
    │   ├── indexed-db/
    │   │   ├── comparison.ts
    │   │   ├── transaction.ts
    │   │   ├── index-query.ts
    │   │   └── migration.ts
    │   │
    │   └── cache/
    │       └── cache-api.ts
    │
    ├── playground/
    │   ├── same-origin.ts
    │   ├── storage-lifecycle.ts
    │   └── storage-quota.ts
    │
    ├── shared/
    │   ├── logger.ts
    │   ├── storage.ts
    │   ├── performance.ts
    │   └── reset.ts
    │
    └── offline-task-app/
        ├── index.ts
        ├── database.ts
        ├── task-service.ts
        ├── sync.ts
        ├── broadcast.ts
        └── styles.css
```

### 5.1 目录职责

- `components`：统一的页面和交互组件。
- `experiments`：独立技术实验。
- `playground`：辅助性的基础机制演示。
- `shared`：实验共用的基础能力。
- `offline-task-app`：独立的综合应用。
- `server`：Cookie 等需要服务端配合的实验。
- `public/sw.js`：Service Worker 脚本。

### 5.2 模块依赖约束

1. 独立实验之间不允许相互依赖。
2. 综合案例不允许依赖独立实验的实现。
3. 独立实验可以使用统一组件和 shared 中的公共能力。
4. 不为了消除少量重复代码而建立复杂的通用抽象。
5. 每个实验应该能够独立理解和运行。

---

## 6. 实验统一规范

所有实验遵循统一的设计规范。

### 6.1 实验元信息

```typescript
interface Experiment {
  id: string;
  title: string;
  category: string;
  description: string;

  objectives: string[];

  setup: () => void | Promise<void>;

  cleanup: () => void | Promise<void>;
}
```

### 6.2 实验基本要求

每个实验至少满足：

- 可以独立进入。
- 不依赖其他实验的执行顺序。
- 使用真实浏览器 API。
- 具备明确的操作步骤。
- 具备可以验证的预期结果。
- 可以观察实际运行结果。
- 可以清理实验产生的数据。
- 可以查看对应源码。

### 6.3 数据隔离与清理

所有实验必须使用独立的数据命名空间。

建议采用：

```text
frontend-storage-demo:
├── cookie
├── web-storage
├── indexed-db
├── cache
└── offline-task-app
```

实验清理只能操作当前实验的数据。

禁止随意执行：

```typescript
localStorage.clear();
```

也禁止直接删除整个 Origin 下的所有 IndexedDB 数据库或 Cache。

需要按照实验自身的资源清单进行清理。

---

## 7. 工程实现中的特殊要求

### 7.1 多标签页实验

Storage Event、BroadcastChannel 和 IndexedDB 多标签页并发实验必须使用真实浏览器上下文。

建议提供：

- 打开当前实验的新标签页。
- 显示当前标签页 ID。
- 显示消息发送方和接收方。
- 显示事件发生时间。
- 显示不同标签页的数据状态。

不能通过在同一页面创建多个 JavaScript 对象来模拟多个标签页。

### 7.2 Cookie 服务端

提供最小化的 Node.js 辅助服务。

建议接口：

```text
GET  /api/cookie
POST /api/cookie
GET  /api/cookie/httponly
POST /api/cookie/clear
```

用于：

- 设置 Cookie。
- 返回请求携带的 Cookie。
- 设置 HttpOnly Cookie。
- 清除实验 Cookie。

### 7.3 性能实验

性能实验不能预先定义固定结论。

需要考虑：

- 数据量。
- 数据结构。
- 读写操作类型。
- 序列化和反序列化开销。
- 设备性能。
- 浏览器实现。

实验应展示实际测量结果，并说明测试条件。

### 7.4 离线实验

离线实验必须支持真实离线验证。

建议通过浏览器 DevTools 的 Offline 模式或者真实断网进行测试。

需要区分：

- 页面是否可以重新加载。
- 静态资源是否命中 Cache。
- API 是否有离线降级方案。
- IndexedDB 中的业务数据是否仍然可访问。

### 7.5 OPFS 与 File System Access API

第一版暂时不增加独立实验。

在基础认知模块介绍其定位和适用场景即可。

后续可以根据实际需要扩展文件存储实验。

---

## 8. 开发阶段规划

采用分阶段开发方式。

| 阶段 | 开发内容 | 交付目标 |
|---|---|---|
| P0 | 项目基础架构 | 导航、路由、统一实验布局 |
| P1 | Cookie + Web Storage | 实验 01～07 |
| P2 | IndexedDB | 实验 08～11 |
| P3 | Cache API | 实验 12 |
| P4 | 综合案例 | 离线任务管理 |
| P5 | 工程完善 | 数据清理、异常处理、README |

### P0：项目基础架构

主要任务：

- 初始化 Vite + TypeScript 项目。
- 实现基础页面布局。
- 实现导航。
- 实现简单路由。
- 实现统一实验页面。
- 实现实验注册机制。
- 实现统一日志和结果展示能力。

阶段目标：能够通过统一的实验页面加载不同实验。

### P1：Cookie 与 Web Storage

完成实验 01～07。

重点验证：

- Cookie 与 HTTP 请求。
- Cookie 生命周期。
- HttpOnly。
- localStorage 与 sessionStorage 生命周期。
- 同步 API 性能。
- Storage Event。
- JSON 序列化。

### P2：IndexedDB

完成实验 08～11。

重点验证：

- 数据存储。
- 事务。
- 索引。
- 数据库版本升级。

### P3：Cache API

完成实验 12。

重点验证：

- Cache Storage。
- Service Worker。
- 缓存策略。
- 离线访问。

### P4：综合案例

完成离线任务管理应用。

重点验证：

- IndexedDB 数据持久化。
- localStorage 配置持久化。
- BroadcastChannel 跨标签页通信。
- Cache API 静态资源缓存。
- Service Worker 离线访问。
- 多标签页数据冲突处理。

### P5：工程完善

主要任务：

- 统一实验异常处理。
- 完善资源清理机制。
- 完善实验说明。
- 完善项目 README。
- 检查各实验在不同浏览器中的兼容性。

---

## 9. 项目验收标准

### 9.1 基础架构

- [ ] 项目能够正常启动和构建。
- [ ] 具备完整的实验导航。
- [ ] 具备统一的实验页面布局。
- [ ] 具备统一的日志与结果展示能力。
- [ ] 实验之间相互独立。

### 9.2 独立实验

- [ ] 12 个实验全部实现。
- [ ] 所有实验使用真实浏览器 API。
- [ ] 每个实验都有交互操作。
- [ ] 每个实验都能展示运行结果。
- [ ] 每个实验都能查看完整源码。
- [ ] 每个实验都能独立重置。
- [ ] 每个实验都有明确的预期结果和原理说明。

### 9.3 特殊实验能力

- [ ] Cookie 实验具有真实服务端支持。
- [ ] 跨标签页实验能够在多个真实标签页之间运行。
- [ ] IndexedDB 能够展示数据库、Object Store、Index 和 Transaction。
- [ ] IndexedDB 能够演示事务回滚。
- [ ] IndexedDB 能够演示数据库版本升级。
- [ ] 离线实验能够进行真实断网验证。

### 9.4 综合案例

- [ ] 任务数据能够持久化。
- [ ] 支持离线访问。
- [ ] 支持多标签页数据同步。
- [ ] 支持主题设置。
- [ ] 支持静态资源缓存。
- [ ] 能够演示数据冲突检测策略。

---

## 10. 项目最终定位

`frontend-storage-demo` 不应该只是一个一次性技术分享的配套代码仓库。

它应该是一个长期可用的前端技术 Playground。

通过独立实验理解浏览器存储机制，通过综合案例理解工程实践。

项目的核心价值不在于实验数量，而在于实验的可观察性、可操作性和可验证性。

重点投入以下两个部分：

1. **IndexedDB 实验模块**：深入展示浏览器数据库的底层机制，包括事务、索引和数据库升级。
2. **离线任务管理综合案例**：展示多种浏览器存储技术在实际业务中的组合应用。

最终形成一套从基础原理到工程实践的完整学习与演示体系。
