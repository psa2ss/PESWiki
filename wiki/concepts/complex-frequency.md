# Complex Frequency（复频率）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]], [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]], [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
Complex Frequency（复频率）是由 [[entities/federico-milano]] 提出的电力系统新概念，将传统的频率定义扩展为复数量 η̄ = ρ + jω。其中虚部 ω 为常规意义上的角频率偏差（相对于同步参考），实部 ρ 为电压幅值变化率与幅值之比（ρ = v̇/v = u̇），表征电压幅值的动态变化。该概念统一了频率和电压幅值变化的描述，使得功率注入与频率变化之间的耦合关系可以被严格且紧凑地表达。

## 详情

### 定义
复频率 η̄ 定义为：

$$\bar{\eta} = \rho + j\omega$$

其中：
- **ρ（实部）**: $\rho \equiv \dot{u}$，其中 $u \equiv \ln(v)$，因此 $\rho = \dot{v}/v$，单位为 s⁻¹（v 为标幺值，无量纲），反映电压幅值的变化速率
- **ω（虚部）**: $\omega = \dot{\theta} = \dot{\vartheta} - \omega_o$，即常规意义上的角频率偏差（rad/s）

### 核心方程
复频率与复功率之间的核心关系由方程 (32) 给出：

$$\dot{\bar{s}} - \bar{s} \circ \bar{\eta} = \bar{S}\bar{\eta}^*$$

其中 S̄ 是网络复功率矩阵，其元素为 S̄_hk。该方程描述了复功率变化率、复频率与网络拓扑之间的精确关系。

### 等价表达形式
1. **基于电流 (39)**: $\bar{v} \circ \dot{\bar{\iota}}^* = \bar{S}\bar{\eta}^*$ — 复频率在方程中只出现一次，计算效率更高
2. **基于导纳矩阵 (41)**: $\dot{\bar{\iota}} = \bar{I}\bar{\eta}$，其中 $\bar{I} = \bar{Y}\text{diag}(\bar{v})$ — 适用于电流作为状态变量的仿真工具

### 电压时间导数的关键关系
$$\dot{\bar{v}} = \bar{v} \circ \bar{\eta}$$

该式表明电压 Park's 向量的时间导数可以简洁地用复频率表示。

### 特殊情形

| 情形 | 条件 | 结果 |
|------|------|------|
| 常功率注入 | $\dot{\bar{s}}_h = 0$ | $\dot{\bar{s}}'_h = -\dot{\bar{s}}''_h$，即频率分量与幅值分量互补 |
| 常导纳负载 | $\bar{\iota}_h = -\bar{Y}_{h0}\bar{v}_h$ | ρ_h 和 ω_h 是相邻节点频率的线性组合，负载不改变本地频率 |
| 常电流注入（恒幅值恒相角） | $\dot{\bar{\iota}}_h = 0$ | 0 = Σ S̄_hk η̄*_k |
| 常电流注入（恒幅值恒功率因数） | 幅值和功率因数恒定 | Re{ξ̄_h} 由 ω 决定，ρ 各节点为零 |

### 近似表达
在 v ≈ 1 pu 且角度差较小的条件下：

- **近似 (58)**: $\bar{s}_{hk} \approx \bar{Y}_{hk}^*$（快解耦潮流近似）
- **近似 (61)**: $\dot{\bar{s}} - \bar{s}\circ\bar{\eta} \approx -jB\bar{\eta}^*$（高压输电系统近似）
- **近似 (63)**: $\dot{p}' \approx B'\omega$ — 退化为 [[concepts/frequency-divider-formula]] 的理论基础
- **近似 (64)**: $\dot{q}'' \approx B''\rho$ — 幅值变化与无功功率的关系
- **近似 (65)**: $\dot{p}'' \approx G''\rho$, $\dot{q}' \approx G'\omega$ — 在有损网络中，无功功率可用于频率调节

### 关键性质
- **统一性**: 传统频率定义是复频率在 ρ = 0 时的特例
- **精确性**: 仅忽略电磁暂态（QSS 近似），在机电暂态时间尺度上是精确的
- **一般性**: 提供框架研究任何设备对本地频率变化的动态效应
- **系统性**: 提供解析工具确定每个设备对母线频率的影响
- **可操作性**: 可作为控制参考（η_ref = 0 + jω_o），用于设计 IBR 控制器（参见 [[concepts/eta-control]]）
- **可量化**: 通过 [[concepts/performance-index-mu]] 可度量电压总变化量

### 应用拓展
CF 概念已从分析工具发展为控制设计工具：
- **控制设计**: [[concepts/eta-control]] 将 CF 作为 IBR 电流参考的动态参考 → [[topics/cf-based-control-for-ibrs]]
- **控制分类**: 用于功率变换器控制方案的系统分类 → [[concepts/converter-control-taxonomy]], [[topics/cf-converter-control-taxonomy]]
- **导数算子推广**: 从电压/电流推广为通用导数算子 η̄_u，适用于任意复信号 → [[concepts/cf-derivative-operator]]
- **内部频率定义**: 通过 CF 定义变换器内部频率，与同步机转子频率类比 → [[concepts/internal-frequency]]
- **动态建模**: 用于电力系统动态的通用双线性表述 [27]
- **同步推广**: 用于 converter-based 系统的复频率同步 [28]
- **性能量化**: 基于 CF 的 [[concepts/performance-index-mu]] 度量局部动态性能 [22]

## 关联
- 相关实体: [[entities/federico-milano]], [[entities/ucd]], [[entities/imdea-energy]]
- 相关概念: [[concepts/frequency-divider-formula]], [[concepts/parks-vector]], [[concepts/qss-model]], [[concepts/center-of-inertia]], [[concepts/eta-control]], [[concepts/performance-index-mu]], [[concepts/cf-derivative-operator]], [[concepts/internal-frequency]], [[concepts/converter-control-taxonomy]]
- 参见: [[topics/complex-frequency-theory]], [[topics/cf-based-control-for-ibrs]], [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — 论文全文，Sections II–III 及 Appendices A–B
- [2] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Appendix A CF 定义、应用拓展引用
- [3] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section II, CF 导数算子推广及变换器控制分类应用

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
- 2026-07-01: 新增控制应用、性能量化属性及交叉引用，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
- 2026-07-01: 新增导数算子推广、内部频率、变换器控制分类应用，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
