# Performance Index µ（动态性能指标）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]

## 摘要
Performance Index µ 是由 Zhong, Tzounas 和 Milano (2022) 提出的电力系统动态性能量化指标，基于 [[concepts/complex-frequency]] 概念。µ 通过积分母线电压复频率的模值来度量电压在时间区间内的总变化量，µ 值越小表示控制器越有效。该指标可计算单母线（µ_r）和全系统（µ）两个层级。

## 详情

### 定义

单母线性能指标：

$$\mu_r(t) = \int_0^t |\bar{\eta}_r(\tau)| \, d\tau = \int_0^t \sqrt{\rho_r^2(\tau) + (\omega_r(\tau) - \omega_o)^2} \, d\tau$$

全系统性能指标：

$$\mu = \sum_{r \in R} \mu_r$$

其中 R 为系统中所有母线的集合。

### 物理含义
- µ_r 表示母线 r 电压在 [0, t] 时间段内的归一化总变化量
- 综合了电压幅值变化（ρ）和频率偏差（ω − ω_o）的效应
- ω_r − ω_o 项用于扣除稳态频率参考
- µ 为累积指标，值越小说明电压和频率波动越小

### 应用场景
在 [[concepts/eta-control]] 论文中，µ 用于量化对比不同控制方案的效果：

| 场景 | Standard | REGFM A1 | η-Control |
|------|----------|----------|-----------|
| WSCC 负载阶跃 (µ@5s) | 1.0 | 0.806 | **0.022** |
| WSCC 三相短路 (µ@5s) | 1.0 | 0.441 | **0.178** |

指标均归一化至 Standard 控制下的值。η-control 将 µ 降至标准控制的 2%–18%。

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/eta-control]]
- 参见: [[topics/cf-based-control-for-ibrs]]

## 引用来源
- [1] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Appendix D, equation (19)
- [2] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Reference [22]: W. Zhong, G. Tzounas, and F. Milano, "Improving the power system dynamic response through a combined voltage-frequency control of distributed energy resources," IEEE Trans. Power Syst., 2022

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
