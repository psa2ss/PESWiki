# Power-Based Synchronization（功率同步策略）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
功率同步策略是 [[concepts/grid-forming-vs-grid-following|构网型 (GFM)]] 变换器的核心同步机制，通过改变有功功率注入来实现与电网的同步。最常见的两种策略是 P-f droop 控制和虚拟同步机 (VSM) 控制。

## 详情

### P-f Droop 控制
通过有功功率-频率 droop 规则实现同步：

$$\dot{\delta} = \omega_n - \omega_v - m_p(P - p_{ref})$$
$$T_f \dot{P} = p_h - P$$

其中：
- m_p：droop 增益
- T_f：低通滤波器时间常数（可选）
- P：滤波后有功功率，p_h：瞬时功率

### VSM 角度控制
参见 [[concepts/vsm]]，通过模拟摇摆方程实现同步。

### 对内部频率的影响
两种策略的内部频率表达式均为 η̄_v − jδ̇，但 δ̇ 的动态不同：
- **P-f droop**：δ̇ 由一阶 droop 方程决定，m_p 直接影响频率响应幅度
- **VSM**：δ̇ 由二阶摇摆方程决定，J_v 和 D_p 影响频率响应的惯性和阻尼

### 关键发现
- 功率同步参数对频率的影响比内环（电流/电压控制）大一个数量级
- P-f droop 中 m_p 越大，内部频率响应越剧烈
- VSM 中 D_p 越大，振荡衰减越快
- 内部频率响应时间尺度比母线频率慢一个数量级

## 关联
- 相关概念: [[concepts/grid-forming-vs-grid-following]], [[concepts/vsm]], [[concepts/internal-frequency]], [[concepts/converter-control-taxonomy]]
- 参见: [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section V-B, Equations (47)–(48); Section VI-E,F

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
