# PCB数字本体 · 约束推理演示

一个完全自包含的PCB本体驱动约束推理演示，无需构建工具，直接浏览器打开。

## 快速启动

```bash
# 方法1: 直接打开（最简单）
open index.html

# 方法2: 本地HTTP服务器
npx serve .
# 访问 http://localhost:3000

# 方法3: Python
python3 -m http.server 8080
# 访问 http://localhost:8080
```

## 演示流程（约2分钟）

1. **观察初始违规** — 打开后C1、C2和TP1/TP2均显示为红色（3项约束违规）
2. **拖动C1靠近U1** — 进入1.5mm范围后约束自动变绿，OWL个体状态实时更新
3. **拖动C2靠近U1** — 进入6.0mm范围后大容量电容约束满足
4. **调整TP1/TP2** — 使两者与U1等距，差分对skew降至0.5mm以下
5. **AI Agent查询** — 点击快捷按钮或输入自定义问题，查看SPARQL推理结果

## 约束定义（OWL公理）

| 元件 | 公理 | 阈值 | 工程含义 |
|------|------|------|---------|
| C1 (旁路电容) | `BypassCapacitor ⊑ ∃proximityTo.PowerPin` | ≤ 1.5mm | 高频去耦有效距离 |
| C2 (大容量电容) | `BulkCapacitor ⊑ ∃proximityTo.PowerNet` | ≤ 6.0mm | 低频纹波抑制范围 |
| TP1/TP2 (差分对) | `DifferentialPair ⊑ ∀trace.length_matched` | skew ≤ 0.5mm | USB HS信号完整性 |

## 技术架构

```
本体层 (OWL2-DL)
  ├── pcb:Component → IC, BypassCap, BulkCap, DiffPair
  ├── pcb:Net       → PowerNet, SignalNet, DifferentialPair
  ├── pcb:Layer     → SignalLayer, PlaneLayer
  └── pcb:DesignRule → ProximityRule, ImpedanceRule

推理层 (CONSTRAINTS array)
  ├── measure()   → 实时计算几何量
  ├── evaluate()  → 公理满足性检查
  └── buildResponse() → 自然语言推理结果

展示层 (Canvas + SVG + HTML)
  ├── drawBoard() → PCB基板、网格、铜皮走线
  ├── updateOverlay() → 约束关系可视化（距离线）
  └── refresh()  → 实时更新所有UI状态
```

## 扩展方向

- **接入真实OWL推理器**: 用 `owlready2` 或 `py-horned-owl` 替换 JS 约束计算
- **导入KiCad/Altium数据**: 解析 `.kicad_pcb` 文件填充本体个体
- **增加约束类型**: 差分阻抗（100Ω±10%）、热规则、EMI规则
- **MCP接口**: 将推理接口包装为 AI Agent 工具调用
