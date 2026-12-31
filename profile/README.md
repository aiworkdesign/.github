<div align="center">

# AI WorkDesign

### 给概率大模型套上一层确定性外壳 · Enterprise AI Engineering & Controlled AgentOS

<p>
  <a href="https://aiworkdesign.github.io/enterprise-fde-book/"><img src="https://img.shields.io/badge/在线试读-《企业级_FDE_实战》核心样章-orange?style=for-the-badge" alt="在线试读"></a>
  <a href="https://github.com/aiworkdesign/fde-platform"><img src="https://img.shields.io/badge/Open--Core_底座-fde--platform_v2.2.0-3776AB?style=for-the-badge" alt="开源工程底座"></a>
</p>

> **决定企业 AI 落地成败的，从来不是模型上限，而是工程下限。**  
> 秉持 **“AI 生成与执行，人类判断与授权，门禁认证据”** 的严肃工程底线，打造 **80% 跨行业确定性治理底座 + 20% 行业场景定制** 的企业级前线部署工程（FDE）Open-Core 体系。

</div>

---

## 核心开源项目（Open-Core Community Edition）

| 项目 | 定位与开源范围 | 开源协议 | 快速直达 |
| :--- | :--- | :---: | :--- |
| **[`fde-platform`](https://github.com/aiworkdesign/fde-platform)** | **80/20 企业级 FDE Open-Core 底座**：完整 `fde_kernel` 六大插件槽位、零依赖 `fde_cli.py`、7 套 JSON Schema、6 条工程底线规则、3 个入门 AI Skills、Lite 模板、**案例 A（电商受控售后）离线可运行参考工程** + `runtime-lite/` 轻量生产模板（案例 B/C/D 提供架构预览） | `Apache-2.0` | [查看代码仓](https://github.com/aiworkdesign/fde-platform) |
| **[`enterprise-fde-book`](https://github.com/aiworkdesign/enterprise-fde-book)** | **《企业级 FDE 实战》开源试读与导览站**：全书 5 篇 17 章 + 4 附录（23.8 万字，筹备纸质出版），公开免费开放 **约 26% 核心全文试读**（书前辅文、第 1 篇全 3 章、第 5 章硬核样章、附录 A & D + 12 张矢量架构图）与全书节级导览 | `CC BY-NC-SA 4.0` | [在线免费试读](https://aiworkdesign.github.io/enterprise-fde-book/) · [查看书稿仓](https://github.com/aiworkdesign/enterprise-fde-book) |

---

## 80/20 可控智能工程范式

```mermaid
flowchart LR
    A["业务发现与确定性取证<br/>FAU 分层 · 场景控盘"] --> B["领域建模与硬规则蒸馏<br/>OPLA · FSM · 整数分/秒级差"]
    B --> C["三链路隔离与受控执行<br/>版本预过滤 RAG · 403 IDOR · DG-001 审批"]
    C --> D["4D 红队压测与安全投产<br/>5秒熔断 · SHA-256 审计链 · 实测净 ROI"]
    D -->|"Bad Case 48h 反哺"| E["fde-platform 80% 跨行业底座<br/>内核 + Schema + Skills + 模板"]
```

---

## 3 分钟体验我们的工程方法

1. **先读方法与全景**：打开 [《企业级 FDE 实战》在线试读站](https://aiworkdesign.github.io/enterprise-fde-book/)，免费通读第 1 篇全 3 章 + 第 5 章取证控盘硬核样章；
2. **零 API Key 跑通代码**：克隆 [`aiworkdesign/fde-platform`](https://github.com/aiworkdesign/fde-platform)，在离线 `LLM_MODE=mock` 模式下 3 分钟跑通 `fde_kernel` 平台测试与案例 A 电商受控售后工程；
3. **启动你自己的项目**：直接复制 `fde-platform` 中的 `project-template/`（`runtime-lite/` 轻量单容器生产骨架），快速落地你的第一个受控 AI 场景。

---

## 交流与社区

- 📱 **微信公众号**：搜索或微信扫码关注 **AI工作重构**（微信号：`aiworkdesign`），后台回复 **`FDE`** 获取读者技术交流群入口、出版进度、企业级 AI 落地复盘与商业版/内训咨询通道；
- 💬 **技术讨论与实践交流**：欢迎在 [`fde-platform` Discussions](https://github.com/aiworkdesign/fde-platform/discussions) 或 [`enterprise-fde-book` Discussions](https://github.com/aiworkdesign/enterprise-fde-book/discussions) 发起话题；
- 📝 **书籍勘误与代码贡献**：欢迎提交 Issue 或 Pull Request 一起打磨企业级 AI 工程标准；
- 🌟 如果这套底座与方法论对你的团队有帮助，欢迎点亮仓库右上角的 **Star**！

<p align="center">
  <img src="https://raw.githubusercontent.com/aiworkdesign/.github/main/profile/wechat_oa_aiworkdesign_qr.png" alt="微信公众号 AI工作重构 二维码" width="200" />
  <br />
  <sub>微信扫码关注个人公众号 <strong>AI工作重构</strong>（ID：<code>aiworkdesign</code>），后台回复 <code>FDE</code> 交流与联系</sub>
</p>
