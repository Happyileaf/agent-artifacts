# 前端本地存储：原理、机制与工程实践

## 一、分享概述

### 1.1 分享主题

前端本地存储：原理、机制与工程实践

### 1.2 分享目标

面向有一定前端开发经验的开发人员，系统介绍浏览器本地存储技术，帮助听众理解不同存储方案的设计原理、使用场景、技术差异和工程实践。

本次分享不仅介绍 API 的使用方法，还将通过大量可运行的代码示例、实际业务场景和横向对比实验，让听众建立完整的浏览器存储知识体系。

### 1.3 分享基本信息

| 项目 | 内容 |
|---|---|
| 目标听众 | 有一定前端开发经验的开发人员 |
| 分享时长 | 90 分钟 |
| 分享形式 | 技术文档 |
| 技术深度 | 原理与实践 |
| 技术环境 | HTML、JavaScript、TypeScript |
| 演示方式 | 浏览器 DevTools + 可运行代码 |
| 项目框架 | Vite + TypeScript |
| 分享方式 | 知识体系讲解 + 场景化实验 + 综合案例 |

### 1.4 核心目标

希望听众最终具备三种能力：

1. 理解机制：了解浏览器提供的存储能力，理解不同存储技术的工作机制。
2. 正确选型：面对不同业务需求，能够判断应该选择哪种存储方案。
3. 工程实践：能够处理存储生命周期、容量限制、数据安全、跨标签页通信和数据迁移等实际问题。

---

## 二、整体内容规划

本次分享采用由浅入深的组织方式：

1. 浏览器本地存储的背景与整体认知
2. 浏览器存储体系与基础机制
3. 核心存储技术原理
4. 存储方案对比与技术选型
5. 场景化实验与工程实践
6. 总结与交流

### 2.1 时间安排

| 模块 | 时间 | 主要内容 |
|---|---:|---|
| 第一部分：背景与整体认知 | 5 分钟 | 使用场景、技术全景 |
| 第二部分：浏览器存储体系 | 10 分钟 | 同源策略、生命周期、容量 |
| 第三部分：核心技术原理 | 25 分钟 | Cookie、Web Storage、IndexedDB |
| 第四部分：存储方案对比与选型 | 10 分钟 | 横向对比、业务选型 |
| 第五部分：案例与代码演示 | 32 分钟 | 技术实验、业务案例 |
| 第六部分：总结与交流 | 8 分钟 | 知识回顾、问题讨论 |
| 合计 | 90 分钟 | |

---

# 三、详细分享内容

## 第一部分：背景与整体认知（5 分钟）

### 3.1 为什么需要前端本地存储？

从实际开发问题切入：

- 页面刷新后，为什么有些数据还在？
- 关闭浏览器重新打开，为什么登录状态可能还在？
- 为什么一些 Web 应用断网后仍然可以使用？
- 为什么有些网站第二次访问明显更快？
- 为什么同一个网站打开多个标签页，修改一个页面的设置后，其他页面也能感知？

引出核心问题：

浏览器不仅负责运行 JavaScript，还提供了多种数据存储和缓存能力。

### 3.2 前端本地存储解决什么问题？

主要包括：

1. 数据持久化：避免页面刷新导致数据丢失。
2. 状态保存：保存用户偏好、操作进度和业务状态。
3. 性能优化：减少网络请求，缓存数据和资源。
4. 离线能力：网络不可用时仍然提供部分服务。

### 3.3 浏览器本地存储技术全景

介绍浏览器主要存储能力：

| 分类 | 技术 | 主要用途 |
|---|---|---|
| HTTP 状态管理 | Cookie | 身份认证、会话管理 |
| Web Storage | localStorage | 持久化 Key-Value 数据 |
| Web Storage | sessionStorage | 标签页会话级数据 |
| 浏览器数据库 | IndexedDB | 大量结构化业务数据 |
| 资源缓存 | Cache API | HTTP 请求与响应缓存 |
| 文件存储 | OPFS | 浏览器私有文件存储 |
| 其他 | 内存、File System Access API | 临时数据及文件访问 |

注意区分：这些技术并不是同一种存储机制，有些服务于业务数据，有些服务于 HTTP 状态管理，还有些主要用于网络资源缓存和文件操作。

---

## 第二部分：浏览器存储体系（10 分钟）

### 4.1 浏览器存储架构

介绍浏览器提供的存储能力及其关系。

重点理解：

- 浏览器存储 API 的整体分类。
- 业务数据存储与资源缓存的区别。
- Service Worker 与 Cache API 的关系。
- IndexedDB 在离线应用中的作用。

### 4.2 同源策略与存储隔离

重点讲解：

- 什么是 Origin？
- Origin 由协议、域名和端口组成。
- 为什么不同域名不能直接访问彼此的本地数据？
- 不同端口是否属于同一个 Origin？
- HTTP 与 HTTPS 的存储是否隔离？
- Cookie 的 Domain、Path 与 Web Storage 的同源隔离有什么区别？

示例：

```text
https://example.com
https://example.com:8443
http://example.com
https://app.example.com
```

通过实例理解存储隔离规则。

### 4.3 存储生命周期

重点讲解：

- 内存数据与持久化数据。
- Cookie 的过期机制。
- localStorage 的生命周期。
- sessionStorage 的会话生命周期。
- IndexedDB 的持久化特征。
- 用户主动清除浏览器数据的影响。
- 隐私浏览模式下的差异。

### 4.4 存储容量与配额管理

重点讲解：

- 浏览器存储配额。
- 不同存储技术的容量差异。
- 存储空间不足时的处理。
- 浏览器存储淘汰策略。
- 临时存储与持久化存储。
- `navigator.storage.estimate()`。
- `navigator.storage.persist()`。

注意：浏览器存储容量不是所有浏览器统一固定的数值，不能将浏览器本地存储当作绝对可靠的永久数据库。

---

## 第三部分：核心技术原理（25 分钟）

本部分是整场分享的技术核心。

重点讲解 Cookie、localStorage、sessionStorage 和 IndexedDB。

### 5.1 Cookie（6 分钟）

核心问题：Cookie 为什么会自动携带到 HTTP 请求中？

#### 基本原理

- Cookie 的产生和保存。
- 服务端通过 Set-Cookie 设置 Cookie。
- 浏览器根据请求地址和 Cookie 属性决定是否携带。
- JavaScript 通过 document.cookie 读取和设置 Cookie。
- Cookie 的有效期与作用域。

#### 重要属性

| 属性 | 作用 |
|---|---|
| Expires | 指定过期时间 |
| Max-Age | 指定有效期 |
| Domain | 控制域名匹配范围 |
| Path | 控制路径匹配 |
| Secure | 限制 Cookie 通过安全连接传输 |
| HttpOnly | 禁止 JavaScript 读取 |
| SameSite | 控制跨站请求携带行为 |

#### 代码示例

```javascript
// 设置 Cookie
document.cookie =
  "theme=dark; Max-Age=3600; Path=/; SameSite=Lax";

// 读取 Cookie
console.log(document.cookie);
```

#### 需要重点讨论的问题

- Cookie 和 localStorage 有什么区别？
- Cookie 为什么会自动随 HTTP 请求发送？
- HttpOnly 为什么不能被 JavaScript 读取？
- Cookie 是否适合存储大量数据？
- SameSite 如何影响跨站请求？

### 5.2 localStorage（5 分钟）

核心问题：为什么 localStorage 刷新页面后数据仍然存在？

#### 基本原理

- Key-Value 存储模型。
- 同步 API 特征。
- 数据持久化。
- 同源隔离。
- 字符串序列化。
- Storage Event 跨标签页通知。

#### 代码示例

```javascript
// 写入
localStorage.setItem(
  "user",
  JSON.stringify({
    id: 1,
    name: "Tom"
  })
);

// 读取
const user = JSON.parse(
  localStorage.getItem("user") || "null"
);

// 删除
localStorage.removeItem("user");

// 清空
localStorage.clear();
```

#### 需要重点讨论的问题

- 为什么不能直接保存 JavaScript 对象？
- 大量读写为什么可能影响页面性能？
- localStorage 为什么不适合大量数据？
- 多标签页如何同步数据？
- localStorage 中的数据是否安全？

### 5.3 sessionStorage（3 分钟）

核心问题：sessionStorage 和 localStorage 最大的区别是什么？

#### 基本原理

- 页面会话生命周期。
- 标签页级别的存储隔离。
- 刷新页面后数据是否存在。
- 关闭标签页后的行为。
- 通过 window.open 创建页面时的初始复制行为。

#### 代码示例

```javascript
sessionStorage.setItem("formStep", "2");

console.log(
  sessionStorage.getItem("formStep")
);
```

#### 需要重点讨论的问题

- sessionStorage 为什么适合保存临时表单状态？
- 为什么同源的两个标签页通常不能直接共享 sessionStorage？
- sessionStorage 与浏览器会话恢复是什么关系？

### 5.4 IndexedDB（11 分钟）

核心问题：当数据量变大、数据结构复杂时，为什么需要 IndexedDB？

#### 基本原理

- IndexedDB 的数据库模型。
- Database、Object Store、Index、Transaction。
- 异步读写机制。
- 事务与数据一致性。
- 索引与查询。
- 结构化数据与二进制数据。
- 数据库版本升级。

#### 基础代码示例

```javascript
const request = indexedDB.open("TaskDB", 1);

request.onupgradeneeded = (event) => {
  const db = event.target.result;

  db.createObjectStore("tasks", {
    keyPath: "id",
    autoIncrement: true
  });
};

request.onsuccess = (event) => {
  const db = event.target.result;

  const transaction = db.transaction(
    "tasks",
    "readwrite"
  );

  const store = transaction.objectStore("tasks");

  store.add({
    title: "学习 IndexedDB",
    completed: false
  });
};
```

#### 需要重点讨论的问题

- IndexedDB 为什么是异步的？
- IndexedDB 与 localStorage 的核心区别是什么？
- 什么是 Object Store？
- 什么是事务？
- 如何使用索引查询数据？
- 数据库结构发生变化时如何升级？
- 多个标签页同时访问数据库会发生什么？

注意：IndexedDB 需要通过事务的 complete、error、abort 等事件判断事务最终状态，不能把单次请求的 success 等同于事务提交成功。

---

## 第四部分：存储方案对比与技术选型（10 分钟）

### 6.1 核心技术横向对比

| 对比维度 | Cookie | localStorage | sessionStorage | IndexedDB |
|---|---|---|---|---|
| 数据模型 | 名值对 | Key-Value | Key-Value | 对象数据库 |
| API 特征 | 同步访问接口 | 同步 | 同步 | 异步 |
| 生命周期 | 可配置 | 持久化为主 | 页面会话 | 持久化为主 |
| 数据类型 | 字符串 | 字符串 | 字符串 | 结构化数据 |
| 容量 | 较小 | 较小 | 较小 | 相对较大 |
| HTTP 自动携带 | 符合条件时 | 否 | 否 | 否 |
| 跨标签页共享 | 取决于作用域 | 是 | 通常否 | 同源共享 |
| 事务支持 | 否 | 否 | 否 | 是 |

### 6.2 典型业务场景选型

| 业务场景 | 推荐方案 | 选择原因 |
|---|---|---|
| 用户主题设置 | localStorage | 数据简单，需要长期保存 |
| 登录会话 | HttpOnly Cookie | 适合服务端会话管理 |
| 页面临时步骤 | sessionStorage | 标签页会话级别 |
| 复杂表单草稿 | IndexedDB | 结构化数据 |
| 大量离线业务数据 | IndexedDB | 数据库查询和事务能力 |
| 静态资源缓存 | Cache API | 请求和响应缓存 |
| 大型文件处理 | OPFS | 文件级存储能力 |

### 6.3 技术选型思路

从以下维度进行判断：

1. 数据类型：简单字符串还是复杂对象？
2. 数据规模：少量数据还是大量数据？
3. 生命周期：临时数据还是长期数据？
4. 性能要求：是否需要异步操作？
5. 数据一致性：是否需要事务？
6. 安全要求：是否涉及认证信息或敏感数据？
7. 离线需求：是否需要离线访问和操作？

需要强调：不存在适用于所有业务场景的最佳存储方案。

---

## 第五部分：场景化实验与工程实践（32 分钟）

本部分是整场分享的重点实践环节。

设计 12 个独立实验，全部提供可运行代码和预期结果。现场选择重点实验进行操作，其余通过运行结果和代码进行讲解。

### 7.1 Cookie 实验

#### 实验 01：Cookie 与 localStorage 的区别

使用场景：保存用户主题设置。

演示内容：

- 分别使用 Cookie 和 localStorage 保存数据。
- 刷新页面观察数据。
- 关闭浏览器后重新打开。
- 观察 JavaScript 是否能够读取。
- 观察 HTTP 请求是否自动携带 Cookie。
- 在 DevTools 中查看两种数据。

核心结论：Cookie 不仅是本地存储机制，还与 HTTP 请求机制紧密相关。

#### 实验 02：Cookie 生命周期

使用场景：模拟用户登录状态。

分别设置：

- 会话 Cookie。
- 1 小时有效期 Cookie。
- 7 天有效期 Cookie。

观察刷新、关闭标签页、关闭浏览器和重新打开后的行为。

注意会话恢复可能影响会话 Cookie 的实际生命周期表现。

#### 实验 03：HttpOnly 与 Secure

使用场景：模拟服务端登录认证。

通过 Node.js 服务端设置：

```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

观察：

- JavaScript 无法读取 HttpOnly Cookie。
- 浏览器仍然可以在符合条件的请求中携带它。
- Secure 对 HTTPS 的限制。
- SameSite 对跨站请求的影响。

### 7.2 Web Storage 实验

#### 实验 04：localStorage 与 sessionStorage 生命周期对比

使用场景：多标签页数据隔离。

操作步骤：

1. 打开两个同源标签页。
2. 分别写入 localStorage 和 sessionStorage。
3. 在另一个标签页读取数据。
4. 刷新页面。
5. 关闭标签页。
6. 重新打开页面。

观察不同存储机制的行为差异。

#### 实验 05：localStorage 同步 API 性能实验

使用场景：保存大量业务数据。

操作内容：

- 写入 1 条数据。
- 写入 1000 条数据。
- 写入较大的字符串。
- 循环执行大量读取。

使用 performance.now() 记录执行耗时。

重点观察：

- 同步操作对主线程的影响。
- 数据规模与执行耗时的关系。
- 页面交互可能受到的影响。

注意：性能数据受到设备和浏览器影响，不能直接将单次实验结果当作通用结论。

#### 实验 06：Storage Event 跨标签页通信

使用场景：多个标签页同步主题设置。

演示：

- storage 事件监听。
- event.key。
- event.oldValue。
- event.newValue。
- event.storageArea。

重点观察：写入 localStorage 的当前 Window 不会收到自己触发的 storage 事件。

#### 实验 07：JSON 序列化与数据恢复

使用场景：保存复杂 JavaScript 数据。

分别测试：

- 普通对象。
- 数组。
- Date。
- Map。
- undefined。
- 循环引用对象。

重点讨论 JSON.stringify 和 JSON.parse 的行为与局限。

### 7.3 IndexedDB 实验

#### 实验 08：localStorage 与 IndexedDB 数据存储对比

使用场景：保存 1000 条任务数据。

分别实现：

- localStorage：JSON 序列化后整体保存。
- IndexedDB：使用 Object Store 保存记录。

比较：

- 写入耗时。
- 查询耗时。
- 更新单条数据的复杂度。
- 删除单条数据的复杂度。
- 数据结构管理。
- 查询能力。

重点理解 IndexedDB 更适合结构化和规模较大的业务数据。

#### 实验 09：IndexedDB 事务与数据一致性

使用场景：模拟银行账户转账。

业务逻辑：

1. 账户 A 减少 100。
2. 账户 B 增加 100。
3. 如果第二步失败，第一步也不能单独生效。

通过事务演示：

- readonly。
- readwrite。
- complete。
- error。
- abort。

重点理解事务与数据一致性。

#### 实验 10：IndexedDB 索引查询

使用场景：保存大量用户记录，根据用户名和状态查询。

分别实现：

- 全量读取后使用 JavaScript 过滤。
- 使用 IndexedDB Index 查询。

理解索引的作用，以及索引维护的额外成本。

#### 实验 11：IndexedDB 数据库版本升级

使用场景：业务系统升级导致数据库结构发生变化。

第一版：

```javascript
{
  id: 1,
  name: "Tom"
}
```

第二版：

```javascript
{
  id: 1,
  name: "Tom",
  email: "tom@example.com"
}
```

演示：

- 数据库版本号。
- onupgradeneeded。
- Object Store 创建。
- 索引创建。
- 旧数据迁移。
- 多标签页占用数据库时的 blocked 事件。

### 7.4 缓存与文件存储实验

#### 实验 12：Cache API 与 IndexedDB 的区别

使用场景：实现离线 Web 应用。

分别缓存：

- HTML 页面。
- CSS、JS 静态资源。
- API 返回的 JSON 数据。

比较 Cache API 和 IndexedDB 的数据模型与适用场景。

重点讲解：

- Cache API。
- Service Worker。
- IndexedDB。
- 离线应用的基本工作机制。

注意：Service Worker 是运行在独立上下文中的脚本，不是存储技术本身，它可以与 Cache API、IndexedDB 配合实现离线能力。

---

## 第六部分：综合案例——离线任务管理应用

设计一个完整的任务管理应用，将前面学习的存储技术组合起来。

### 8.1 业务需求

实现一个简单的任务管理应用，支持：

1. 新增、修改、删除任务。
2. 页面刷新后任务仍然存在。
3. 离线时仍然能够查看任务。
4. 多个标签页之间同步任务变化。
5. 缓存应用静态资源。
6. 记录用户主题偏好。

### 8.2 技术方案

| 功能 | 使用技术 |
|---|---|
| 任务数据 | IndexedDB |
| 主题偏好 | localStorage |
| 跨标签页通知 | BroadcastChannel |
| 静态资源缓存 | Cache API |
| 离线请求拦截 | Service Worker |

### 8.3 演示流程

1. 在线访问任务管理应用。
2. 新增若干任务。
3. 刷新页面，观察任务是否保留。
4. 打开第二个标签页，修改任务。
5. 观察另一个标签页的同步效果。
6. 修改主题设置，观察偏好保存。
7. 断开网络，重新访问应用。
8. 观察应用静态资源和业务数据是否仍然可用。

### 8.4 重点讨论

- 为什么任务数据选择 IndexedDB？
- 为什么主题设置选择 localStorage？
- 为什么静态资源使用 Cache API？
- BroadcastChannel 和 Storage Event 有什么区别？
- 离线状态下产生的数据如何同步到服务端？
- 多标签页同时修改同一条数据，如何处理冲突？

这个案例需要突出：一个实际 Web 应用通常会根据不同数据的特征组合使用多种存储技术，而不是只使用一种方案。

---

# 四、工程实践中的注意事项

除了各个技术的独立限制，还需要集中讲解以下工程问题。

## 9.1 存储容量与异常处理

- 存储空间不足。
- QuotaExceededError。
- 浏览器存储配额查询。
- 数据清理策略。
- 存储不可用时的降级方案。

## 9.2 数据安全

- XSS 与本地存储数据泄露。
- Cookie 的 HttpOnly、Secure、SameSite。
- 不应随意将高敏感数据保存在 localStorage。
- 本地数据不应被当作可信数据源。
- 认证和授权仍然需要服务端验证。

## 9.3 数据生命周期

- 数据过期时间。
- TTL 设计。
- 定期清理。
- 用户主动删除。
- 浏览器自动淘汰。
- 本地数据与服务端数据的一致性。

## 9.4 数据版本管理

- 数据结构变化。
- IndexedDB Schema 升级。
- 旧数据迁移。
- 迁移失败处理。
- 多版本客户端兼容。

## 9.5 多标签页数据一致性

- Storage Event。
- BroadcastChannel。
- IndexedDB 多标签页访问。
- 并发修改。
- 冲突检测。
- 数据同步策略。

---

# 五、代码演示项目设计

## 10.1 项目目标

建立一个统一的 Demo 网站，集中展示所有存储实验。

要求：

- 每个实验可以独立运行。
- 提供明确的操作入口。
- 展示操作结果。
- 可以清理和重置测试数据。
- 提供代码示例和原理说明。
- 方便分享现场快速切换。
- 分享结束后可以作为学习资料继续使用。

## 10.2 技术选型

| 技术 | 用途 |
|---|---|
| Vite | 开发和构建 |
| TypeScript | 类型约束 |
| HTML / CSS | 演示界面 |
| 原生浏览器 API | 实际存储操作 |

不依赖 React、Vue 等框架，避免将分享重点转移到框架本身。

## 10.3 项目目录结构

```text
frontend-storage-demo/
├── README.md
├── index.html
├── package.json
├── src/
│   ├── cookie/
│   │   ├── basic.ts
│   │   ├── lifecycle.ts
│   │   └── server-demo/
│   ├── local-storage/
│   │   ├── basic.ts
│   │   ├── performance.ts
│   │   └── serialization.ts
│   ├── session-storage/
│   │   └── lifecycle.ts
│   ├── indexed-db/
│   │   ├── basic.ts
│   │   ├── transaction.ts
│   │   ├── index-query.ts
│   │   └── migration.ts
│   ├── cache-api/
│   │   └── basic.ts
│   ├── cross-tab/
│   │   ├── storage-event.ts
│   │   └── broadcast-channel.ts
│   ├── form-draft/
│   │   └── index.ts
│   ├── storage-adapter/
│   │   └── index.ts
│   └── offline-task-app/
│       ├── db.ts
│       ├── sync.ts
│       ├── service-worker.ts
│       └── index.ts
└── public/
```

## 10.4 Demo 案例统一规范

每个实验必须包含：

| 项目 | 内容 |
|---|---|
| 实验编号 | 唯一编号 |
| 所属技术 | 对应存储方案 |
| 使用场景 | 为什么需要这个实验 |
| 演示目标 | 希望听众理解什么 |
| 操作步骤 | 现场如何操作 |
| 代码示例 | 完整可运行代码 |
| 预期结果 | 正常情况下的现象 |
| 对比方案 | 与什么技术进行比较 |
| 注意事项 | 限制、风险和常见误区 |
| 时间预算 | 演示需要多少时间 |

每个实验还应该尽可能提供重置功能，确保现场重复操作时不会受到历史数据影响。

---

# 六、分享过程中的重点强调

整场分享需要重点突出以下观点：

1. 浏览器本地存储并不只有 localStorage，浏览器提供了多种不同定位的存储能力。
2. Cookie 不只是本地数据存储，还与 HTTP 请求机制密切相关。
3. localStorage 和 sessionStorage 是同步 API，不适合大量数据和复杂数据管理。
4. IndexedDB 是浏览器端重要的结构化数据存储方案，尤其适合离线业务和大量数据。
5. Cache API 与 IndexedDB 的定位不同，前者主要面向请求和响应缓存。
6. Service Worker 是离线能力的重要组成部分，但不是存储技术本身。
7. 浏览器本地存储不等于永久存储，需要考虑配额、淘汰、用户清理和数据恢复。
8. 多标签页通信和数据一致性是实际工程中需要独立设计的问题。
9. 本地存储不能替代服务端持久化，也不能作为可信的安全边界。
10. 实际项目通常需要组合多种存储技术，而不是寻找一种万能方案。

---

# 七、最终材料交付规划

本次分享建议交付两项成果。

## 11.1 技术分享文档

文件名：`frontend-local-storage.md`

要求：

- 完整覆盖六个分享模块。
- 具有清晰的章节层级。
- 包含必要的原理图和架构图。
- 包含技术对比表格。
- 包含完整的代码示例。
- 包含实际业务使用场景。
- 对关键技术点说明注意事项和常见误区。
- 能够作为独立的学习资料使用，而不只是演讲提纲。

## 11.2 可运行 Demo 项目

项目名：`frontend-storage-demo`

要求：

- 覆盖设计的 12 个独立实验。
- 提供统一的实验导航界面。
- 所有核心实验可以实际操作。
- 提供预期结果和对比说明。
- 提供统一的测试数据清理能力。
- 包含完整的离线任务管理综合案例。
- 提供 README 和运行说明。

---

# 八、内容设计原则

为了保证最终分享质量，所有章节和实验遵循以下原则：

1. 原理与实践并重：不只讲 API，还要解释技术设计和行为机制。
2. 场景驱动：尽量通过真实业务问题引出技术。
3. 丰富的可演示案例：核心技术必须有可以实际操作的实验。
4. 重视横向对比：同一需求尽可能使用不同方案实现，展示实际差异。
5. 重视注意事项：明确技术限制、常见错误和安全风险。
6. 强调工程价值：从单个 API 延伸到项目中的架构设计和管理策略。
7. 控制分享节奏：完整准备所有案例，现场根据 90 分钟时间选择重点演示。

最终希望听众不仅知道浏览器有哪些本地存储 API，更能够理解这些技术的设计目的，知道什么时候应该使用、什么时候不应该使用，以及如何在实际项目中组合应用。