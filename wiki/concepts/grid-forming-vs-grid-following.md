# Grid-Forming vs Grid-Following（构网型 vs 跟网型）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]], [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
Grid-Forming (GFM) 和 Grid-Following (GFL) 是对逆变器接口资源 ([[concepts/inverter-based-resources]]) 同步机制和内环结构的两种分类。GFL 通过 PLL 估计电网频率实现同步，表现为电流源；GFM 通过功率同步机制自主建立电压和频率参考，表现为电压源。两种结构各有优劣，近期研究也提出了混合统一方案。

## 详情

### GFL（Grid-Following / 跟网型）
- **同步机制**: PLL 估计电网频率和相角
- **外特性**: 电流源（向已有电网注入电流）
- **优点**: 技术成熟，已在实际系统中广泛应用
- **缺点**: 弱电网下 PLL 稳定性问题；无法独立建网
- **应用**: 爱尔兰传输系统中的 IBR 目前均采用 GFL 方案

### GFM（Grid-Forming / 构网型）
- **同步机制**: 功率同步（P-f droop 或虚拟惯性）
- **外特性**: 电压源（建立电压和频率参考）
- **优点**: 可独立建网、提供虚拟惯性、弱电网鲁棒性好
- **缺点**: 控制复杂、故障电流管理困难
- **典型模型**: REGFM A1（参见 [[concepts/regfm-a1]]）

### 对偶性理论
Li, Gu 和 Green (2022) 提出了 GFM 和 GFL 的对偶理论（duality theory），为理解两者关系提供了理论框架。Geng 和 Hiskens (2022) 进一步提出了统一的 GFM/GFL 控制方案。

### 在 η-Control 论文中的角色
- η-control 原理上可适用于 GFM 和 GFL
- 论文案例研究中仅采用 GFL（与爱尔兰电网现状一致）
- 在对比实验中，GFM 方案（REGFM A1 模型提供虚拟惯性）作为基准之一
- 未来工作计划将 η-control 扩展至 GFM 结构

### CF 分类框架中的详细分析
在 [[topics/cf-converter-control-taxonomy|分类框架论文]] 中，GFL 和 GFM 被进一步细分：

#### GFL 子分类
- 恒电流参考 + [[concepts/pll]]
- 恒功率参考 + PLL
- 虚拟导纳环 + PLL（提供电压支撑）
- 外环控制（dc/ac 电压 PI）+ PLL

#### GFM 子分类
- [[concepts/power-based-synchronization|P-f droop]] + Q-V droop 电压控制
- [[concepts/vsm|VSM]] 角度控制 + VSM 电压控制

#### CF 分析结论
- 电流控制器：对 GFL 和 GFM 均表现为 CF 实部的常数平移（κ_PI）
- 同步控制：无论 GFL（PLL）还是 GFM（droop/VSM），均影响 CF 虚部
- PLL 参数在 GFL 中对内部频率影响最大
- droop 增益 m_p 和 VSM 阻尼 D_p 在 GFM 中对频率响应影响显著
- 外环控制仅影响 ρ（幅值），不影响 ω（频率）

## 关联
- 相关概念: [[concepts/inverter-based-resources]], [[concepts/eta-control]], [[concepts/regfm-a1]], [[concepts/pll]], [[concepts/vsm]], [[concepts/power-based-synchronization]], [[concepts/converter-control-taxonomy]], [[concepts/internal-frequency]]
- 参见: [[topics/cf-based-control-for-ibrs]], [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Section I-B, Literature review
- [2] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — References [5]–[7]: 对偶理论与统一方案
- [3] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Sections IV–V, GFL/GFM 子分类及 CF 分析

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
- 2026-07-01: 新增 CF 分类框架中 GFL/GFM 子分类及分析结论，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
