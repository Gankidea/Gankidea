# Hi, I'm Zahn (`@Gankidea`)

专注 **全栈工程、跨端交互应用、AI Agent 基础设施与零依赖自托管工具**，偏好清晰的架构边界、可验证的自动化回归与本地优先设计。

---

## Featured Projects · 精选项目

### 公开项目（Open Source）

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Gankidea/AgentMemoryManager">AgentMemoryManager</a> &nbsp;<code>Public</code></h3>
      <p>面向 <b>LangChain / LangGraph</b> 的 AI Agent 三层记忆管理微服务，将长短期记忆从业务逻辑中彻底解耦。</p>
      <ul>
        <li>会话记忆 + 用户跨会话画像 + Agent Skill/人设三层模型</li>
        <li>pgvector 余弦相似度与全文检索双模式，支持可选 LLM 自动摘要</li>
        <li>FastAPI + Docker Compose 一键部署，配套 3 行接入 Python SDK 与单页调试台</li>
      </ul>
      <p><code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>pgvector</code> <code>LangChain</code> <code>Docker</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Gankidea/OptLab">OptLab · 最优化实验室</a> &nbsp;<code>Public</code></h3>
      <p>面向《最优化理论与方法》课程的 <b>Web 交互式教学实验平台</b>，提供动态算法演示与前端感知 AI 助教。</p>
      <ul>
        <li>涵盖一维搜索、线性规划单纯形法/两阶段法、SVM 与 SMO 核技巧三维可视化</li>
        <li>页面控件/SVG 感知 AI 助教：自然语言高亮引导 + 实验笔记自动总结</li>
        <li>JWT 用户系统、实验记录持久化、CSV 导出与统一自动评测集框架</li>
      </ul>
      <p><code>FastAPI</code> <code>D3.js</code> <code>Three.js</code> <code>MathJax</code> <code>LangChain</code> <code>PostgreSQL</code></p>
    </td>
  </tr>
</table>

### 自研私有项目（Private / In-House）

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Gankidea/gymlab">Gymlab练谱</a> &nbsp;<code>Private</code></h3>
      <p><b>看懂每一组</b> — 跨端本地优先的力量训练与营养记录闭环平台。</p>
      <ul>
        <li>647K 面原生 WebGL1 3D 交互人体（13 部位 / 53 精细靶点 / 136 肌肉网格）</li>
        <li>覆盖动作库、周期日历、逐组实录、饮食补剂、个人实验室与肌群账本诊断</li>
        <li>四层解耦共享内核 <code>@gymlab/core</code>，同时驱动微信小程序与 Expo 移动客户端，配套 L1–L6 跨端云同步</li>
      </ul>
      <p><code>TypeScript</code> <code>WeChat MiniProgram</code> <code>Expo</code> <code>React Native</code> <code>WebGL</code> <code>Local-First</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Gankidea/vps-control">VPS Control · 节点与远程控制台</a> &nbsp;<code>Private</code></h3>
      <p>零外部依赖的自托管节点管理与整站灾备平台（纯源码与文档，零凭据入库）。</p>
      <ul>
        <li>公网监看态 / 本机回环控制态严格隔离，单文件 SSH stdin 执行器</li>
        <li>四格式固定订阅与分流规则自动同步、多机 2×2 历史用量趋势、本机 DNSPod 自动切流</li>
        <li>主站认证加密整站灾备（源站失联可独立恢复）与 Telegram 补货 Bark 推送</li>
      </ul>
      <p><code>Python 3.10+ Stdlib</code> <code>Xray REALITY</code> <code>Nginx SNI</code> <code>Debian 13</code> <code>Disaster Recovery</code></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3><a href="https://github.com/Gankidea/wx_crawler">wx_crawler · Linux 微信事件驱动采集器</a> &nbsp;<code>Private</code></h3>
      <p>面向 Linux 微信 4.x 的内核事件驱动群聊消息采集链路，无轮询、白名单过滤、存储解耦。</p>
      <ul>
        <li>ELF 静态分析动态定位断点取钥，SQLCipher 4 页级 AES-256-CBC 解密与 HMAC-SHA512 校验</li>
        <li>基于 <code>inotify</code> 300ms 去抖与 WAL 帧级增量同步，支持 SQLite / PostgreSQL 双形态落库</li>
      </ul>
      <p><code>Python</code> <code>Linux inotify</code> <code>SQLCipher4</code> <code>OpenSSL</code> <code>SQLAlchemy</code> <code>PostgreSQL</code></p>
    </td>
  </tr>
</table>

---

## Tech Focus · 常用技术栈

- **Languages**：Python · TypeScript / JavaScript · SQL · Shell
- **Backend & Infra**：FastAPI · SQLAlchemy · PostgreSQL (`pgvector`) · SQLite · Docker · Nginx · Linux / systemd
- **Frontend & Mobile**：WeChat MiniProgram · React Native / Expo · WebGL / Three.js · D3.js · Vanilla Web
- **AI Engineering**：LangChain · LangGraph · Agent Memory Systems · Automated Evaluation
