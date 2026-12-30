# l2-verifier · 分级独立验收 Agent 技能

一个面向 Agent Skills 生态的通用工程验收工作流：在改动通过本地第一层确定性硬门禁后，按风险分级引入独立第三方 Verifier（前端浏览器探索式 Fuzz / 高危后端异构只读审查），内置**先机验后对抗、仅 P0/P1 阻断、硬 2 轮熔断**与**同坑沉淀 CI 门禁**护栏。

## 核心设计

| 机制 | 解决什么问题 |
| --- | --- |
| **L1 / L2 / L3 分级触发** | 避免日常改文案、小修也拉起昂贵的独立验收；高风险跨模块、交互流、权限/资金/写回与发版前才启 L2 |
| **先机验、后对抗** | 能靠类型、Lint、单测、属性测试或实跑探针证伪的逻辑直接机验，拒绝把 Token 耗在空对空纯文本挑刺 |
| **不选手兼裁判** | Verifier 使用独立干净上下文，只收改动摘要、目标与待测入口，不复制实现过程的历史偏见 |
| **双轨验收（轨道 A / 轨道 B）** | 前端交互走真实浏览器探索式 Fuzz（不止 happy path）；高危后端走跨提供方异构只读 Diff 审查 6 条红线 |
| **仅 P0/P1 阻断 + 硬 2 轮熔断** | 极端合成边界 P2 只记录不阻断；第 2 轮仍未全绿强制停下交人裁决，杜绝无限返工循环 |
| **纠偏反射闭环** | 同类根因反复出现 ≥2 次，直接沉淀成回放测试/ESLint/类型门禁，不往文档里堆口头规则 |

完整协议见 [skills/l2-verifier/SKILL.md](skills/l2-verifier/SKILL.md)。

## 安装与使用

### 本机安装（macOS / Linux · `.agents/skills` + Magpie）

```sh
git clone https://github.com/ethanguo312/l2-verifier.git
mkdir -p "$HOME/.agents/skills"
ln -s "$(pwd)/l2-verifier/skills/l2-verifier" "$HOME/.agents/skills/l2-verifier"
```

若使用 [Magpie](https://usemagpie.ai) 同步多客户端技能库，可执行：

```sh
magpie library skill take-over l2-verifier
```

*(其他遵循 `SKILL.md` 规范的客户端可直接将 `skills/l2-verifier` 目录放入其技能发现目录。)*

### 示例用法

- **前端交互改动验收（轨道 A）**：
  ```text
  $l2-verifier 本地快检已通过，请按轨道 A 对本次结算弹窗改动跑一轮浏览器探索式 Fuzz 验收，重点测连点提交、刷新恢复和空态。
  ```
- **高危后端/权限改动验收（轨道 B）**：
  ```text
  $l2-verifier 本次改动涉及多租户鉴权与外部写回，本地单测已全绿，请按轨道 B 派独立异构审查检查 6 条红线，仅 P0/P1 阻断。
  ```

## 许可

本项目按 [MIT 许可证](LICENSE) 分发。
