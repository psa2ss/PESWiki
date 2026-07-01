# Center of Inertia（惯性中心）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]], [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]], [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
Center of Inertia (CoI) 频率是电力系统中所有同步发电机转速的加权平均（按惯性常数加权），常作为系统整体频率的参考基准。在 [[concepts/complex-frequency]] 的仿真验证中，CoI 频率被用作 dq 参考系的旋转频率 ω_o。

## 详情

### 定义
CoI 频率定义为：

$$\omega_{CoI} = \frac{\sum_{i} H_i \omega_i}{\sum_{i} H_i}$$

其中 H_i 为第 i 台同步机的惯性常数，ω_i 为其角速度偏差。

### 在复频率理论中的角色
- 在 Dome 仿真工具中，ω_o 被设置为 CoI 频率
- CoI 频率提供了一个全局参考，使得各母线的 ω 和 ρ 都有明确的物理含义
- 复频率方法在 CoI 参考下可以精确地计算各母线的频率偏差

### 在 η-Control 中的角色
- CoI 频率作为系统级频率响应的评价指标
- 爱尔兰电网仿真中，[[concepts/eta-control]] 将 EWIC 互联线断开后的 CoI 频率变化从 ≈600 mHz 降至 <50 mHz
- η-control 下 CoI 频率 nadir 到达更快（0.4 s vs 3 s），振荡频率更高（0.7 Hz vs 0.11 Hz）

### 在 CF 分类框架中的角色
- CoI 频率用于与同步机做类比：变换器内部频率 δ̇ = ω_r − ω_CoI 的对应
- WSCC 9-bus 仿真中，通过改变机械启动时间 M = 2H 验证同步机内部频率（相对于 CoI）的行为
- CoI 频率为同步机与 VSM 的统一比较提供了参考基准

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/qss-model]], [[concepts/eta-control]], [[concepts/internal-frequency]], [[concepts/converter-control-taxonomy]]
- 参见: [[topics/complex-frequency-theory]], [[topics/cf-based-control-for-ibrs]], [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — Section IV, Dome 仿真工具中 ω_o 的设置说明
- [2] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Section III-B, CoI 频率在爱尔兰电网仿真中的应用
- [3] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section VI-A, CoI 频率在同步机/VSM 类比中的应用

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
- 2026-07-01: 新增 η-Control 中 CoI 频率的应用，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
- 2026-07-01: 新增 CF 分类框架中 CoI 频率在同步机/VSM 类比中的角色，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
