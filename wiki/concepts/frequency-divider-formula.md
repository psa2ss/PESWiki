# Frequency Divider Formula（频率分配公式）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]]

## 摘要
Frequency Divider Formula (FDF) 是由 [[entities/federico-milano]] 和 Á. Ortega 在 2017 年提出的频率估计公式，基于近似表达式 $\dot{p}' \approx B'\omega$，用于从发电机转速和网络拓扑估算各母线频率。它是 [[concepts/complex-frequency]] 方程 (32) 的近似特例。

## 详情

### 基本原理
FDF 的核心近似为：

$$\dot{p}' \approx B'\omega$$

其中 B' 的元素定义为 $B'_{hk} = -B_{hk}$, $B'_{hh} = \sum_{h\neq k} B_{hk}$。

该近似源自 [[concepts/complex-frequency]] 方程在 v ≈ 1 pu 和小角度差条件下的简化，即：

$$\bar{s}_{hk} \approx \bar{Y}_{hk}^* \Rightarrow \dot{\bar{s}}' \approx j\bar{Y}'^*\omega$$

### 局限性
- 仅考虑了频率的虚部 ω，忽略了电压幅值变化的影响（ρ 分量）
- 在发电机模型包含转子磁通动态或考虑 CIG（converter-interfaced generator）时存在误差
- 在有损网络中忽略了电阻对频率–无功功率耦合的影响

### 与复频率的关系
FDF 是 [[concepts/complex-frequency]] 方程 (32) 的近似简化版。完整的复频率方程不仅包含 ω–p' 的耦合，还包含 ρ–q'' 和 ρ–p'' 以及 ω–q' 的耦合关系。

## 关联
- 相关实体: [[entities/federico-milano]]
- 相关概念: [[concepts/complex-frequency]], [[concepts/qss-model]]
- 参见: [[topics/complex-frequency-theory]]

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — Section III-C, equation (63); Section IV-B 对比验证
- [2] [[raw/Complex_Frequency.pdf]] — Reference [5]: F. Milano and Á. Ortega, "Frequency divider," IEEE Trans. Power Syst., 2017

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
