# Quasi-Steady-State Model（准稳态模型）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]]

## 摘要
Quasi-Steady-State (QSS) 模型是电力系统机电暂态稳定分析中广泛采用的基本框架，通过忽略传输线路和变压器中的电磁暂态，将电力系统描述为 DAE（微分-代数方程）形式：ẋ = f(x,y), 0 = g(x,y)。[[concepts/complex-frequency]] 的推导基于此框架。

## 详情

### 核心假设
QSS 模型的关键近似在于网络元件的电压-电流关系：

$$\bar{v} = L\dot{\bar{\iota}} = L\left(\frac{d}{dt} + j\omega_o\right)\bar{\iota} \approx j\omega_o L\bar{\iota} = jX\bar{\iota}$$

$$\bar{\iota} = C\dot{\bar{v}} = C\left(\frac{d}{dt} + j\omega_o\right)\bar{v} \approx j\omega_o C\bar{v} = jB\bar{v}$$

即假设电磁暂态远快于机电暂态，电感/电容的动态可用稳态阻抗/导纳近似。

### DAE 形式
$$\dot{x} = f(x,y), \quad 0 = g(x,y)$$

其中 x 为状态变量，y 为代数变量（如电压幅值和相角）。

### 代数方程的可微性
当 ∂g/∂y 非奇异时（index-1 DAE），代数变量 y 的时间导数可以通过隐函数定理获得，使得 $\dot{\bar{s}}$ 可以用链式法则计算，从而导出 [[concepts/complex-frequency]] 的核心方程。

### 适用范围
- 高压输电系统的机电暂态
- 频率和电压的初级控制暂态
- 不适用：电磁暂态、谐波分析、不平衡条件

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/parks-vector]], [[concepts/frequency-divider-formula]]
- 参见: [[topics/complex-frequency-theory]]

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — Section II, equations (9)–(10), (12)
- [2] [[raw/Complex_Frequency.pdf]] — References [11], [12]: Sauer & Pai (1998), Milano (2010)

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
