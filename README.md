<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Zahn @Gankidea — Full-Stack & AI Systems" src="./assets/header-light.svg" width="100%">
</picture>

<br>

### Engineering Principles · 工程主张

<table>
  <tr>
    <td width="33.3%" valign="top">
      <strong>Local-First &amp; Zero-Bloat</strong><br>
      <sub>核心数据与凭据本地可控，拒绝臃肿依赖；用纯标准库、原生 WebGL 与分层架构保持长期可维护性。</sub>
    </td>
    <td width="33.3%" valign="top">
      <strong>Verifiable by Default</strong><br>
      <sub>架构守卫、数百项自动化回归、端到端浏览器回环与加密灾备演练随代码同行，不靠口头假设交付。</sub>
    </td>
    <td width="33.3%" valign="top">
      <strong>Crafted End-to-End</strong><br>
      <sub>从底层二进制/内核事件、网络协议到 3D 交互人体、移动端手势与 AI 记忆系统，打通完整体验闭环。</sub>
    </td>
  </tr>
</table>

---

### Selected Work · 精选项目

#### Open Source · 开源项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Gankidea/AgentMemoryManager">AgentMemoryManager</a> &nbsp;<code>Public</code></h4>
      <p>面向 <strong>LangChain / LangGraph</strong> 的 AI Agent 三层记忆管理微服务，将长短期记忆从业务逻辑中解耦。</p>
      <ul>
        <li><strong>三层模型</strong>：会话记忆 + 用户跨会话画像 + Agent Skill / 人设</li>
        <li><strong>双模检索</strong>：pgvector 余弦相似度 + 全文检索，支持可选 LLM 自动摘要与降级</li>
        <li><strong>即插即用</strong>：Docker Compose 一键部署、3 行接入 Python SDK 与单页调试台</li>
      </ul>
      <sub><code>Python</code> · <code>FastAPI</code> · <code>PostgreSQL</code> · <code>pgvector</code> · <code>LangChain</code> · <code>Docker</code></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Gankidea/OptLab">OptLab · 最优化实验室</a> &nbsp;<code>Public</code></h4>
      <p>面向《最优化理论与方法》的 <strong>Web 交互式教学实验平台</strong>，融合动态算法演示与前端感知 AI 助教。</p>
      <ul>
        <li><strong>核心实验</strong>：一维搜索、线性规划单纯形/两阶段法、SVM 与 SMO 核技巧三维可视化</li>
        <li><strong>前端感知助教</strong>：识别页面控件与 SVG 元数据，自然语言高亮引导并自动总结实验笔记</li>
        <li><strong>工程闭环</strong>：JWT 认证、实验持久化、CSV 导出与统一自动评测集构建框架</li>
      </ul>
      <sub><code>FastAPI</code> · <code>D3.js</code> · <code>Three.js</code> · <code>MathJax</code> · <code>LangChain</code> · <code>PostgreSQL</code></sub>
    </td>
  </tr>
</table>

#### Private Systems · 自研系统

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Gankidea/gymlab">Gymlab练谱</a> &nbsp;<code>Private</code></h4>
      <p><strong>看懂每一组</strong> — 跨端本地优先的力量训练与营养记录闭环平台。</p>
      <ul>
        <li><strong>3D 交互人体</strong>：647,798 面自研 WebGL1 渲染器，覆盖 13 部位 / 53 精细靶点 / 136 肌肉网格，支持精细引线与深度遮挡</li>
        <li><strong>完整业务闭环</strong>：274 项动作库、周期日历、逐组实录、饮食扫码记食、个人实验室（配片/1RM/等量替换）与肌群账本诊断</li>
        <li><strong>跨端架构与验证</strong>：共享纯 TS 内核 <code>@gymlab/core</code> 同时驱动微信小程序与 Expo 移动客户端，覆盖 L1–L6 云同步与 658 项自动回归</li>
      </ul>
      <sub><code>TypeScript</code> · <code>WeChat MiniProgram</code> · <code>Expo</code> · <code>React Native</code> · <code>WebGL</code> · <code>Local-First</code></sub>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Gankidea/vps-control">VPS Control · 节点与远程控制台</a> &nbsp;<code>Private</code></h4>
      <p>零外部依赖的自托管节点管理、多端订阅分发与整站灾备平台（纯源码与文档，零凭据入库）。</p>
      <ul>
        <li><strong>双态安全隔离</strong>：公网监看态 / 本机回环控制态严格分离，单文件 SSH stdin 执行器与固定指纹校验</li>
        <li><strong>订阅与自动化切流</strong>：四格式固定订阅与分流规则定时同步、多机 2×2 用量趋势、本机 DNSPod API 3.0 自动切流与回滚</li>
        <li><strong>灾备与监控</strong>：主站认证加密整站灾备（源站失联可独立恢复）、四路外部探针与 Telegram 补货 Bark 推送</li>
      </ul>
      <sub><code>Python 3.10+ Stdlib</code> · <code>Xray REALITY</code> · <code>Nginx SNI</code> · <code>Debian 13</code> · <code>Disaster Recovery</code></sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4><a href="https://github.com/Gankidea/wx_crawler">wx_crawler · Linux 微信事件驱动采集器</a> &nbsp;<code>Private</code></h4>
      <p>面向 Linux 微信 4.x 的内核事件驱动群聊消息采集链路，无轮询、白名单群过滤、存储层解耦。</p>
      <ul>
        <li><strong>动态取钥与页级解密</strong>：ELF 静态分析定位断点取钥，SQLCipher 4 页级 AES-256-CBC 解密与 HMAC-SHA512 校验，自动处理数据库逻辑收缩与撕裂页</li>
        <li><strong>低延迟增量同步</strong>：<code>inotify</code> 300ms 静默去抖 + WAL 帧级增量同步，支持 zstd 解压还原与 SQLite / PostgreSQL 双形态落库</li>
      </ul>
      <sub><code>Python</code> · <code>Linux inotify</code> · <code>SQLCipher4</code> · <code>OpenSSL</code> · <code>SQLAlchemy</code> · <code>PostgreSQL</code></sub>
    </td>
  </tr>
</table>

---

### Stack &amp; Craft · 技术栈与能力矩阵

| 维度 | 核心工具与技术 |
| --- | --- |
| **Languages** | `Python 3.10+` · `TypeScript` · `JavaScript (ES6+)` · `SQL` · `Shell` |
| **Backend &amp; Systems** | `FastAPI` · `SQLAlchemy` · `PostgreSQL (pgvector)` · `SQLite` · `Docker` · `Nginx` · `Linux / systemd` |
| **Frontend &amp; Cross-Platform** | `WeChat MiniProgram` · `React Native / Expo` · `WebGL / Three.js` · `D3.js` · `Vanilla Web` |
| **AI &amp; Quality Engineering** | `LangChain` · `LangGraph` · `Agent Memory Systems` · `Architecture Guardrails` · `Headless Chrome E2E` |

---

<p align="center">
  <sub>Shanghai, China · Building thoughtful, verifiable software.</sub>
</p>
