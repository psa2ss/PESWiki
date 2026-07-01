# CF 变换器控制方案分类（综述）

> **类型**: topic
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
本论文将 [[concepts/complex-frequency]] 概念从分析工具发展为变换器控制方案的系统分类框架。通过将 CF 推广为通用导数算子（[[concepts/cf-derivative-operator]]），推导出各类控制环节对母线频率和变换器 [[concepts/internal-frequency|内部频率]] 的解析表达式，建立了涵盖 GFL 和 GFM 的完整分类体系，并在改进 WSCC 9-bus 系统上进行了仿真验证。

## 详情

### 论文信息
- **标题**: Taxonomy of Power Converter Control Schemes based on the Complex Frequency Concept
- **作者**: [[entities/dionysios-moutevelis]], [[entities/javier-roldan-perez]], [[entities/milan-prodanovic]], [[entities/federico-milano]]
- **arXiv**: 2209.11107v2, 2023-04-15
- **机构**: [[entities/imdea-energy]] + [[entities/ucd]]
- **资助**: Community of Madrid (PROMINT-CM), Juan de la Cierva (IJC2019-042342-I), SEAI (FRESLIPS)

### 理论框架

#### 1. CF 导数算子一般化（Section II）
将原始 CF 定义从电压/电流推广到任意复信号。关键公式：
- ů = η̄_u · ū（通用导数关系）
- η̄'_u = η̄_u − jδ̇（局部参考系变换）

#### 2. 复功率与频率关系（Section III）
- 通用方程 (10): ṡ = (η̄_v + η̄*_ι) s
- 局部参考系方程 (11): ṡ = (η̄'_v + (η̄'_ι)*) s
- 六种理想设备的频率效应分析
- 电流控制器解析（含 VFF 效应）

#### 3. GFL 控制方案分析（Section IV）
- PLL 同步机制 → [[concepts/pll]]
- 四种 GFL 配置：恒电流参考、恒功率参考、虚拟导纳、外环控制
- 关键结论：外环仅影响 ρ，不影响 ω

#### 4. GFM 控制方案分析（Section V）
- 电压控制器
- 功率同步：P-f droop 和 VSM → [[concepts/power-based-synchronization]], [[concepts/vsm]]
- 外环电压控制：Q-V droop 和 VSM 电压控制
- 关键结论：外环参考设零时仅修改幅值，不修改频率

#### 5. 内部频率汇总（Table I）
所有控制配置的内部频率表达式汇总，参见 [[concepts/internal-frequency]]。

### 仿真验证（Section VI）

#### 测试系统
- 改进 WSCC 9-bus 系统（bus 5 接储能变换器）
- 同步机：4 阶模型
- 变换器：LC 滤波器，Dome 仿真

#### 验证内容

| 实验 | 验证结论 |
|------|---------|
| PLL 带宽效应 | 母线频率不变，内部频率受 PLL 动态主导；与同步机 M 参数类比 |
| 电流控制器非理想性 | κ_PI 越大偏离理想越大 |
| VFF 效应 | VFF 开启时 K_p 不影响 CF；关闭时 K_p 调制 CF |
| 外环增益效应 | K^o_p 仅影响 ρ_v 和 ρ_dc，不影响 ω_v |
| P-f droop 效应 | m_p 对频率影响比内环大一个数量级 |
| VSM 阻尼效应 | D_p 影响振荡衰减 |
| PFR 控制应用 | GFL：快速 PLL 内部频率≈母线频率；GFM：内部频率可优于母线频率 |
| VSM vs 同步机 | CF 可直接比较两者暂态行为 |

### 核心贡献
1. **CF 一般化**：从电压/电流扩展为通用导数算子
2. **控制环节解耦**：解析分离各子控制器对频率的贡献
3. **内部频率定义**：首次为变换器定义类似同步机转子频率的内部频率
4. **统一比较框架**：同步机与变换器可在同一 CF 工具下比较
5. **控制应用验证**：内部频率可用于 PFR 输入信号

### 与已有知识的关系
- **扩展** [[concepts/complex-frequency]] 的应用范围：从分析工具→分类框架
- **深化** [[concepts/grid-forming-vs-grid-following]] 的理论区分：从定性→定量
- **补充** [[concepts/eta-control]] 的控制思路：从 η̄ 参考→内部频率信号

> ⚠️ **与 η-control 的关系标注**: 本文聚焦于"分类与分析"（描述性），η-control 聚焦于"控制设计"（规范性）。两者互补：分类框架为 η-control 的设计提供了理论基础，η-control 的提出也验证了 CF 用于控制设计的可行性。

### 未来方向
- 扩展内部频率在控制中的应用
- 探索基于 CF 的非常规控制器（如使用 ρ_v 或 |η̄| 作为输入信号）
- 研究多变换器交互对 CF 的影响

## 关联
- 相关概念: [[concepts/converter-control-taxonomy]], [[concepts/cf-derivative-operator]], [[concepts/internal-frequency]], [[concepts/complex-frequency]], [[concepts/pll]], [[concepts/vsm]], [[concepts/power-based-synchronization]]
- 相关实体: [[entities/dionysios-moutevelis]], [[entities/javier-roldan-perez]], [[entities/milan-prodanovic]], [[entities/federico-milano]], [[entities/imdea-energy]], [[entities/ucd]]
- 参见: [[topics/complex-frequency-theory]], [[topics/cf-based-control-for-ibrs]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — 论文全文（13 页）

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
