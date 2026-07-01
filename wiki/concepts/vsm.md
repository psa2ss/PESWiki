# Virtual Synchronous Machine (VSM)（虚拟同步机）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
Virtual Synchronous Machine (VSM) 是一种 [[concepts/grid-forming-vs-grid-following|构网型 (GFM)]] 功率同步策略，通过在控制结构中完整模拟摇摆方程来实现与电网的同步。VSM 使变换器表现出类似同步发电机的动态特性，包括虚拟惯性和阻尼。

## 详情

### 控制方程
VSM 的核心方程为：

$$\dot{\delta} = \omega_{VSM} - \omega_v$$
$$\dot{\omega}_{VSM} = \frac{1}{J_v}\left(\frac{p_{ref}}{\omega_n} - \frac{p_h}{\omega_{VSM}} + D_p(\omega_n - \omega_{VSM})\right)$$

其中：
- J_v：虚拟惯性系数
- D_p：虚拟阻尼系数
- ω_VSM：VSM 内部频率

### 关键参数

| 参数 | 含义 | 对频率的影响 |
|------|------|-------------|
| J_v | 虚拟惯性 | 影响暂态响应速度 |
| D_p | 虚拟阻尼 | 影响振荡衰减 |
| K_Q | 电压积分增益 | 影响电压外环 |
| D_Q | 电压 droop 增益 | 影响电压支撑 |

### VSM 与 P-f Droop 的对比
两者均为 GFM 功率同步策略（参见 [[concepts/power-based-synchronization]]），但：
- **P-f droop**：一阶代数关系，结构简单
- **VSM**：二阶动态方程，含虚拟惯性和阻尼，更接近同步机行为

### 虚拟磁链电压控制
VSM 配套的电压外环使用虚拟磁通 ψ̃：

$$\dot{\tilde{\psi}} = K_Q(q_{ref} - q_h + D_Q(v_n - v_h))$$
$$v_{ref} = j\tilde{v}_{q,ref} = j\tilde{\psi}\omega_{VSM}$$

### 与同步发电机的 CF 对比
通过 CF 指标可以直接比较 VSM 和同步发电机：
- **ρ_v（实部）**：同步机振荡幅度更小
- **ω_v（虚部）**：VSM 振荡幅度更小
- VSM 可在特定方面优于同步机，但也存在不同方面的劣势

### 注意事项
- 虚拟惯性 J 与机械启动时间 M = 2H 是不同物理量，仅在标幺值下才可能重合
- 实际应用中需配以级联的电流和电压控制器以保障安全运行

## 关联
- 相关概念: [[concepts/grid-forming-vs-grid-following]], [[concepts/power-based-synchronization]], [[concepts/internal-frequency]], [[concepts/converter-control-taxonomy]]
- 相关实体: [[entities/javier-roldan-perez]]
- 参见: [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section V-B, Equations (48); Section V-C, Equations (52)–(53); Section VI-F,H

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
