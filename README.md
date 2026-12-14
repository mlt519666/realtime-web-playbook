# 实时 Web 项目经验与模板库

> **维护入口迁移（2026-12-14）**：详细架构文档和新模板统一维护于 [engineering-playbook](https://github.com/mlt519666/engineering-playbook)，本仓库下列参考/模板保留为历史快照以免断链；不再双写详细正文。`skills/`入口同步为精简路由，与主经验库的`agent-skills/`一致。新项目默认按需求参考，验证结论按主库增量协议回填。

从《猪猪 ONG！》的真实迭代中提炼技术选型、前后端设计、实时同步、并发正确性和发布经验。目的不是让以后所有项目都采用同一套技术，而是让新需求能找到**适用方案、选择理由、可复制骨架和验收证据**。

来源：[游戏源码](https://github.com/mlt519666/pig-ong)；本次源码基线 `fc658d2`，复盘日期 2026-12-14。这是独立经验库，不包含玩家数据库、部署密钥、会话、短信或平台凭据。默认私有，与原项目一致。

## 如何用于下一个项目

1. 在 Codex 中使用 `$realtime-web-experience`，提供新需求、设备、预算、预计同时在线与延迟目标。
2. 先按[需求触发词与技术选择](skills/realtime-web-experience/references/selection.md)筛选，再填写[立项模板](skills/realtime-web-experience/assets/project-brief.md)。词语只触发调查，不直接决定技术栈。
3. 按需要复制 UI、房间流程、容量与验收模板。列清保留功能，再实施；先测瓶颈再改协议或架构。
4. 把实测、失败和适用边界按[维护方法](MAINTENANCE.md)汇入。新项目证据可以修正旧经验。

例如：`使用 $realtime-web-experience，评估一个手机和电脑共同使用的多人协作白板，预计 200 人同时在线。区分画笔事件与光标位置，给出候选技术、容量计划和验证方案。`

## 内容入口

| 主题 | 可直接使用的内容 |
| --- | --- |
| [Skill 入口](skills/realtime-web-experience/SKILL.md) | 路由、决策顺序、使用边界 |
| [选型矩阵](skills/realtime-web-experience/references/selection.md) | 精确/模糊匹配、为什么选、替代方案、何时升级 |
| [前端设计](skills/realtime-web-experience/references/frontend.md) | 信息层级、3D 与 DOM 分工、触控、横屏、动画与防穿模 |
| [后端与并发](skills/realtime-web-experience/references/backend.md) | 控制面/实时面、权威房间、幂等结算、账号互通与恢复 |
| [网络和性能](skills/realtime-web-experience/references/performance.md) | 指标分段、同步、背压、扩容与压测，而非凭感觉改参数 |
| [案例与证据](skills/realtime-web-experience/references/case-evidence.md) | 实际参数、收益边界、旧文档冲突和未验证事项 |
| [选型推演](skills/realtime-web-experience/references/usage-replay.md) | 白板、预约、小型3D与原生重型3D的不同决策 |
| [部署与平台](skills/realtime-web-experience/references/delivery.md) | Nginx、HTTPS、静态发布、H5 隔离、回滚与平台审核 |
| [可复用模板](skills/realtime-web-experience/assets/) | 立项、ADR、验收、容量、房间状态流和 CSS 令牌 |
| [网络机制示例](skills/realtime-web-experience/scripts/realtime-primitives.mjs) | 有界输入合并、分轮序号门控；附 Node 测试 |

## 核心结构

```mermaid
flowchart LR
  UI[DOM 界面与输入] --> Render[3D 展示与插值]
  UI --> Room[附近区域的权威房间进程]
  Room -->|有界快照和事件| Render
  Room -->|幂等结算| Account[账号与业务服务]
  Account --> DB[(唯一业务数据库)]
  Room --> CP[(检查点与待确认结算)]
```

适合可分享的轻量 3D 互动、多端房间、小游戏和实时协作。普通表单系统通常不需要房间模拟或 WebGL；重型 3D、原生平台要求或高精度物理需要重新评估引擎。已有 [engineering-playbook](https://github.com/mlt519666/engineering-playbook) 关注业务 Web/预约事务，本库补充实时互动，不替换其内容。

## 安装与自检

本仓库的 `skills/realtime-web-experience` 可复制到 `~/.codex/skills/realtime-web-experience`。本次已在当前电脑安装同名个人 skill；新会话可发现它。其他电脑需自行安装，不依赖项目绝对路径。

运行 `node --test skills/realtime-web-experience/scripts/realtime-primitives.test.mjs` 验证机制示例。示例没有鉴权、数据库或完整网络传输，不能直接冒充生产服务器。项目交付的验证范围见[案例证据](skills/realtime-web-experience/references/case-evidence.md)。
