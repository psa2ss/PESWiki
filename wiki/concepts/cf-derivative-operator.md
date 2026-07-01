# CF as Derivative Operator（复频率导数算子）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
复频率导数算子是 [[concepts/complex-frequency]] 概念的一般化扩展。原始 CF 定义仅适用于电压和电流的 Park 向量，本文献将其推广为适用于任意时间依赖复数量的导数算子 η̄_u，可用于描述控制器状态变量、参考电流等信号的动态行为。

## 详情

### 基本定义
对于任意复数量 ū = u_d + ju_q = u·exp(jφ)，其时间导数为：

$$\dot{\bar{u}} = (\dot{u}/u + j\dot{\varphi})\bar{u} = \bar{\eta}_u \bar{u}$$

其中 η̄_u = ρ_u + jω_u 即为该信号的复频率，满足：
- **ρ_u = u̇/u**：幅值变化率（实部，对称分量）
- **ω_u = φ̇**：相位变化率（虚部，反对称分量）

### 局部参考系变换
当设备具有同步机制（如 PLL 或功率同步）时，信号需从局部参考系变换到电网参考系。设 δ 为两参考系间的角度差，则：

$$\bar{\eta}'_u = \bar{\eta}_u - j\dot{\delta}$$

该关系对电压和电流均成立：
- η̄'_v = η̄_v − jδ̇（局部电压频率）
- η̄'_ι = η̄_ι − jδ̇（局部电流频率）

### 与原始 CF 定义的关系
原始定义（参见 [[concepts/complex-frequency]]）中 η̄_v 和 η̄_ι 分别描述母线电压和注入电流的 CF。导数算子扩展将这一概念推广到：
- 控制器内部状态变量（如 PI 积分器状态 x）
- 参考信号（如电流参考 ι_ref、电压参考 v_ref）
- 功率信号（如复功率 ṡ）

### 关键应用
1. **电流控制器分析**：η̄_ref 用于解析 PI 控制器对频率的影响（参见 [[concepts/converter-control-taxonomy]]）
2. **同步机制分离**：复数量 κ_PI + jδ̇ 嵌入了电流控制和同步机制的双重效应，可以清晰分离各子控制器对频率的贡献
3. **理想设备分析**：为理想电压源、电流源、常功率源、常导纳负载、PV 发电机等提供了统一的频率效应表达式

### 理想设备频率效应汇总

| 设备类型 | 条件 | 对频率的影响 |
|----------|------|-------------|
| 理想电压源（Slack Bus） | η̄_v = 0 | 仅影响电流频率：ṡ = η̄*_ι s |
| 理想电流源 | η̄_ι = 0 | 仅影响电压频率：ṡ = η̄_v s |
| 恒功率因数电流源 | ρ_ι = 0, ω_v = ω_ι | ṡ = ρ_v s |
| 常功率源/负载 | ṡ = 0 | η̄_v = −η̄*_ι（电压和电流频率耦合但非独立） |
| 常导纳 | ρ_v = ρ_ι, ω_v = ω_ι | ṡ = 2ρ_v s（不改变母线频率） |
| PV 发电机 | ρ_v = 0, ṗ = 0 | q̇_p = ρ_ι(ω_v − ω_ι) |

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/parks-vector]], [[concepts/internal-frequency]], [[concepts/converter-control-taxonomy]]
- 相关实体: [[entities/dionysios-moutevelis]], [[entities/federico-milano]]
- 参见: [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section II, Equations (1)–(8), Section III-A

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
