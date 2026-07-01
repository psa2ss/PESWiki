# Center of Inertia（惯性中心）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]]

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

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/qss-model]]
- 参见: [[topics/complex-frequency-theory]]

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — Section IV, Dome 仿真工具中 ω_o 的设置说明

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
