# REGFM A1 模型

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]

## 摘要
REGFM A1 是一种 Droop 控制的 Grid-Forming 逆变器模型，由 W. Du 在 2023 年提出（OSTI 报告）。该模型将 GFM 逆变器表示为可控电压源串联耦合电抗，通过 P-f 控制和电压控制两个环路调节内部电压幅值和角频率。在 [[concepts/eta-control]] 论文中作为虚拟惯性基准方案用于对比验证。

## 详情

### 模型结构
GFM 逆变器表示为：可控电压源 E_GFM ∠δ_GFM 经耦合电抗 X_L 连接至电网 V_Grid ∠δ_Grid

### 控制环路

#### P-f 控制
- 输入：P_ref − P_meas（功率偏差）
- 通过 droop 增益 m_p 和一阶惯性 T_ω
- 输出：ω_GFM（角频率参考）
- 当 T_ω = 0 时退化为纯 droop 控制
- 当 T_ω > 0 时类似同步机行为：惯性 M = T_ω/m_p，阻尼 D = 1/m_p

#### 电压控制
- 输入：v_ref − v（电压偏差）
- PI 控制（K_GFM_p, K_GFM_i）
- 输出：E_GFM（内部电压幅值）

### 参数（论文中使用）

| 参数 | 值 |
|------|-----|
| T_ω | 20 s |
| m_p | 0.001 pu |
| K_GFM_i | 1 |
| K_GFM_p | 5 |
| X_L | 0.15 pu |

### 在 η-Control 对比中的表现
- 负载阶跃场景：µ@5s = 0.806（优于 Standard 的 1.0，但远逊于 η-control 的 0.022）
- 三相短路场景：µ@5s = 0.441（优于 Standard 的 1.0，但远逊于 η-control 的 0.178）
- 虚拟惯性方案改善了初始 RoCoF 和频率 nadir，但不如 η-control 有效

## 关联
- 相关概念: [[concepts/grid-forming-vs-grid-following]], [[concepts/eta-control]], [[concepts/inverter-based-resources]]
- 参见: [[topics/cf-based-control-for-ibrs]]

## 引用来源
- [1] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Section III, GFM 模型描述及参数
- [2] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Reference [34]: W. Du, "Model specification of droop-controlled, grid-forming inverters (regfm_a1)," 2023

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
