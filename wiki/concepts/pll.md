# Phase-Locked Loop (PLL)（锁相环）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
Phase-Locked Loop (PLL) 是 [[concepts/grid-forming-vs-grid-following|跟网型 (GFL)]] 变换器的核心同步机制，通过 PI 控制器将电压 q 轴分量归零来实现与电网的相位同步。PLL 的动态特性直接影响变换器的 [[concepts/internal-frequency|内部频率]]，是 GFL 变换器中对频率影响最大的控制环节。

## 详情

### 工作原理
PLL 的同步策略通过以下方程实现：

$$\dot{x}_{PLL} = \Im\{v'_h\}$$
$$\dot{\delta} = K^{PLL}_p \Im\{v'_h\} + K^{PLL}_i x_{PLL} - \omega_v$$

其中：
- K^PLL_p, K^PLL_i：PI 控制器的比例和积分增益
- v'_h：变换器局部参考系下的电压
- ω_v：连接母线频率

### PLL 对复频率的影响
PLL 参数通过方程 (7) 和 (8) 直接影响 CF：
- PLL 带宽决定了 δ̇ 的动态，从而影响内部频率 η̄'_v = η̄_v − jδ̇
- 不同带宽下，母线频率不受影响，但变换器内部频率差异显著
- 慢速 PLL 引入持续数秒的振荡

### PLL 与同步机的类比

| 特征 | 同步机 | GFL 变换器（PLL） |
|------|--------|-------------------|
| 内部频率 | ω_r − ω_CoI（转子转速偏差） | η̄_v − jδ̇（PLL 动态决定） |
| 参数影响 | 惯性常数 M = 2H | PLL 带宽（K^PLL_p） |
| 可调性 | 有限（物理参数） | 高（软件参数） |

### 稳定性问题
- 弱电网下 PLL 稳定性是关键挑战 [7], [8]
- PLL 频率限制器对同步稳定性有显著影响
- 需要仔细调谐以平衡带宽与弱电网耦合问题

## 关联
- 相关概念: [[concepts/grid-forming-vs-grid-following]], [[concepts/internal-frequency]], [[concepts/cf-derivative-operator]], [[concepts/converter-control-taxonomy]]
- 参见: [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Section IV, Equations (33); Section VI-A; Fig. 2, 10, 11

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
