# Park's Vector（Park 向量）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]]

## 摘要
Park's Vector（Park 向量）是通过 dqo 变换从三相 abc 量得到的复数量，如 $\bar{v} = v_d + jv_q$。与传统相量不同，Park 向量的实部和虚部是时变的，可以在暂态条件下描述电压和电流。它是 [[concepts/complex-frequency]] 理论的基础数据表示方式。

## 详情

### 定义
对于电压，Park 向量定义为：

$$\bar{v}(t) = v_d(t) + jv_q(t)$$

其中 $v_d$ 和 $v_q$ 由 dqo 变换从三相 abc 量获得：

$$\begin{bmatrix} v_{d,k} \\ v_{q,k} \\ v_{o,k} \end{bmatrix} = P(t) \begin{bmatrix} v_{a,k} \\ v_{b,k} \\ v_{c,k} \end{bmatrix}$$

P(t) 为变换矩阵，θ_o 为 a 相与 q 轴之间的角度，$\dot{\theta}_o = \omega_o$。

### 极坐标表示
$$\bar{v}(t) = v(t) \circ \angle\theta(t)$$

其中 v = |\bar{v}|, θ = ϑ − θ_o（相对于旋转 dq 参考系的母线电压相角）。

### 与相量的区别
- **相量**: 稳态正弦量的复数表示，幅值和相角恒定
- **Park 向量**: 动态复数量，幅值和相角随时间变化，可描述暂态行为

### 在复频率理论中的作用
Park 向量使得功率方程 $\bar{s} = \bar{v} \circ \bar{\iota}^*$ 在暂态条件下依然成立，从而允许对功率方程进行时间微分，导出 [[concepts/complex-frequency]] 的核心关系。

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/qss-model]]
- 参见: [[topics/complex-frequency-theory]]

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — Section II, equations (3)–(7)
- [2] [[raw/Complex_Frequency.pdf]] — References [8], [9]: Saccomanno (2003), Milano & Ortega (2020)

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
