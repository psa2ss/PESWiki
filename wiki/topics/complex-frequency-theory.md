# Complex Frequency Theory（复频率理论综述）

> **类型**: topic
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Complex_Frequency.pdf]]

## 摘要
本文综述了由 [[entities/federico-milano]] 在 2022 年发表于 IEEE Transactions on Power Systems 的论文 "Complex Frequency" 所提出的理论框架。该理论将传统频率概念扩展为复数量 η̄ = ρ + jω，统一了频率偏差与电压幅值变化的描述，并在 [[concepts/qss-model]] 框架下建立了复功率与复频率之间的精确微分关系。论文还通过 WSCC 9-bus 系统的仿真验证了理论的有效性，展示了复频率在仿真、状态估计和控制器设计中的应用潜力。

## 详情

### 论文基本信息
- **标题**: Complex Frequency
- **作者**: [[entities/federico-milano]]
- **期刊**: IEEE Transactions on Power Systems, Vol. 37, No. 2, March 2022
- **DOI**: 10.1109/TPWRS.2021.3107501
- **页码**: 1230–1240

### 理论框架概览

```
传统频率 f(t) ───── 仅描述相位变化 ω ───── 无法分离幅值与相位效应
                          │
                     扩展为复频率 η̄ = ρ + jω
                          │
          ┌───────────────┼───────────────┐
          │               │               │
    ρ（幅值变化率）  ω（频率偏差）  η̄（统一描述）
    ρ = v̇/v         ω = θ̇          d̄s = S̄ d̄ζ*
          │               │               │
    与 q'' 耦合     与 p' 耦合     完整功率-频率映射
```

### 核心贡献

1. **定义复频率**: η̄ = ρ + jω，其中 ρ = u̇ = v̇/v，将幅值变化纳入频率概念
2. **建立核心方程 (32)**: $\dot{\bar{s}} - \bar{s} \circ \bar{\eta} = \bar{S}\bar{\eta}^*$，精确描述复功率变化与复频率的关系
3. **揭示 ρ-ω 交叉耦合**: 在有损网络中，ρ 不仅影响无功功率，也通过电阻影响有功功率；ω 不仅影响有功功率，也通过电阻影响无功功率
4. **推广 FDF**: [[concepts/frequency-divider-formula]] 是复频率方程的近似特例

### 仿真验证

#### 实验 1: ω 与 ρ 的量级关系
- WSCC 9-bus 系统，负载断开场景
- 结论: |ω_h| >> |ρ_h|（频率偏差远大于幅值变化率）
- 但 |ω_h| >> |ρ_h| 不意味着 $\dot{\bar{s}}'$ >> $\dot{\bar{s}}''$

#### 实验 2: 复频率与 PLL/FDF 的对比
- PLL 方法：存在故障时的频率尖峰和延迟
- FDF：与简化模型匹配好，但 4阶模型和 CIG 情况下有误差
- 复频率方法：结果平滑、精确、对噪声鲁棒

#### 实验 3: VDL 参数估计
- 利用复频率方程估计电压依赖负载的 γ_p 和 γ_q 参数
- 精确表达式 (82) 比近似估计更准确，尤其在分布系统高 R/X 比条件下更鲁棒

#### 实验 4: CIG 频率控制
- Control 1（常规 p-ω 控制）与 Control 2（p-ω + q-v 联合控制）对比
- Control 2 更有效抑制频率波动，验证了 ω 与 q 之间的强耦合关系

### 未来研究方向
- 进一步发展方程 (32) 的控制与状态估计应用
- 考虑传输线路快动态（电磁暂态）对复频率的影响
- 与 Hilbert 变换等 "beyond-phasor" 方法结合

## 关联
- 相关实体: [[entities/federico-milano]], [[entities/ucd]]
- 相关概念: [[concepts/complex-frequency]], [[concepts/frequency-divider-formula]], [[concepts/parks-vector]], [[concepts/qss-model]], [[concepts/center-of-inertia]]
- 参见: —

## 引用来源
- [1] [[raw/Complex_Frequency.pdf]] — 论文全文

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Complex_Frequency.pdf]]
