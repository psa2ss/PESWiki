# Internal Frequency（变换器内部频率）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
变换器内部频率是指变换器控制器在其局部参考系中感知到的频率，它不同于母线频率，因为变换器的同步机制（PLL 或功率同步）和内环控制器（电流环、电压环）会对频率产生平移和调制效应。内部频率的概念使同步电机转子频率与变换器控制器频率可以在统一框架下比较。

## 详情

### 定义
变换器内部频率由 [[concepts/cf-derivative-operator]] 中的局部参考系公式定义：

$$\bar{\eta}'_v = \bar{\eta}_v - j\dot{\delta}$$

其中 δ 是局部参考系与电网参考系之间的角度差，由同步机制决定。

### 与同步机的类比
- **同步机**：δ̇ = ω_r − ω_CoI（转子转速相对于 CoI 频率的偏差），参见 [[concepts/center-of-inertia]]
- **GFL 变换器**：δ̇ 由 PLL 动态决定（参见 [[concepts/pll]]）
- **GFM 变换器**：δ̇ 由功率同步策略决定（P-f droop 或 VSM，参见 [[concepts/power-based-synchronization]]）

### 各控制配置的内部频率表达式

| 控制配置 | 内部频率表达式 | 影响因素 |
|----------|---------------|---------|
| 电流控制 + PLL | η̄_v − jδ̇ − κ_PI | PLL 动态 + PI 电流环 |
| VFF 效应 | −(1/K_p)(η̄*_v + jδ̇) | 比例增益 K_p |
| 虚拟导纳 | −v²_h Ȳ*_v((η̄'_v)* + κ_PI) | 虚拟导纳参数 |
| GFL 外环 | K^o_p ρ + K^o_i | 外环 PI 增益 |
| GFM 电压控制 | −(K^v_p(η̄'_v)* + K^v_i) | 电压环 PI 增益 |
| P-f droop | η̄_v − jδ̇ | droop 增益 m_p |
| VSM 角度控制 | η̄_v − jδ̇ | 虚拟惯性 J_v、阻尼 D_p |

### 关键发现
1. **电流控制器**：表现为 CF 实部的常数平移（κ_PI），不影响虚部
2. **同步控制**：无论何种类型，均影响虚部 ω
3. **PLL 参数**：在 GFL 中对内部频率影响最大
4. **droop 增益 m_p 和 VSM 阻尼 D_p**：在 GFM 中对频率响应影响显著
5. **外环 PI**：仅影响 ρ（幅值），不影响 ω（频率）

### 控制应用
内部频率可用于 PFR（Primary Frequency Regulator）的输入信号：
- **GFL 场景**：快速 PLL 下的内部频率可达到与母线精确频率相同的控制效果
- **GFM 场景**：内部频率在某些情况下优于母线频率作为控制输入
- 适用于精确频率信号不可得的场景

### VSM 与同步机的直接比较
通过 CF 指标可以直接对比 VSM 和传统同步发电机的暂态行为：
- ρ_v：同步机振荡更小
- ω_v：VSM 振荡更小
- 不同控制器配置间的交互对 CF 影响不显著

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/cf-derivative-operator]], [[concepts/pll]], [[concepts/power-based-synchronization]], [[concepts/converter-control-taxonomy]]
- 相关概念: [[concepts/center-of-inertia]]
- 参见: [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section II, Equations (7)–(8); Table I; Section VI-G,H

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
