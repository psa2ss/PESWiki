# η-Control（复频率控制方案）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]

## 摘要
η-Control 是由 [[entities/rodrigo-bernal]] 和 [[entities/federico-milano]] 提出的一种面向 [[concepts/inverter-based-resources]] 的新型控制方案。该方案以 [[concepts/complex-frequency]] 为动态参考，通过调节逆变器电流参考值来维持端电压的复频率恒定（η_ref = 0 + jω_o），从而实现电压相位（频率）和幅值的统一控制。与传统分别控制有功-频率和无功-电压的方案不同，η-control 显式利用了频率与电压幅值之间的固有耦合。

## 详情

### 控制目标
维持逆变器端电压的复频率恒定：

$$\eta_{\text{ref}} = \rho_{\text{ref}} + j\omega_{\text{ref}} = 0 + j\omega_o$$

- 设 ρ_ref = 0 意味着期望电压幅值保持恒定
- 设 ω_ref = ω_o 意味着期望频率为稳态频率

### 核心推导

#### 1. Park 导数算子
由电压 Park 向量定义，复频率等价为 Park 导数算子 p：

$$\eta_h v_h = \left(\frac{d}{dt} + j\omega_{dq}\right) v_h = p\, v_h$$

#### 2. 电流动态方程（单线路）
利用支路电流方程对时间求导，得到电流参考动态：

$$\frac{d}{dt}\bar{\iota}_h = Y_{hk}(v_h \eta_h - v_k \eta_k) - j\omega_{dq}\bar{\iota}_{hk}$$

该方程与设备模型无关（model-agnostic），只需各节点电压及其 CF 即可。

#### 3. 多邻接节点推广
$$\frac{d}{dt}\bar{\iota}_h = \sum_{k \in K} Y_{hk}(v_h \eta_h - v_k \eta_k) - j\omega_{dq}\bar{\iota}_{hk}$$

#### 4. η-Control 最终表达式
施加恒定 CF 参考后，电流参考动态为：

$$T_\eta \frac{d}{dt}\bar{\iota}_\eta^{\text{ref}} = \sum_{k \in K} Y_{hk}(v_h \eta_{\text{ref}} - v_k \eta_k) - j\omega_{\text{ref}}\bar{\iota}_{hk}$$

其中 T_η 为调节电流动态速度的时间常数。

#### 5. 基于测量的等价形式（无需已知导纳）
$$T_\eta \frac{d}{dt}\bar{\iota}_\eta^{\text{ref}} = \sum_{k \in K} \frac{v_h \eta_{\text{ref}} - v_k \eta_k}{v_h - v_k - j\omega_{\text{ref}}} \bar{\iota}_{hk}$$

### 实现细节

#### 关键改进
1. **增益 K_η**: 附加在积分器上的增益，代表 T_η 的倒数，调节控制速度
2. **Wash-out 滤波器**: 确保仅在暂态条件下提供支持，使能并行多实例运行
3. **外环输入 ı_ref₀**: 可接入有功/无功功率、电压/频率、功率因数等慢速控制器输出

#### 电流限制器（Circle Limiter）
- 采用圆形电流限制器，在限制幅值的同时保持电流角度不变
- σ_lim = min(1, ı_max / ||ı_ref||)，当超出限制时按比例缩减幅值
- 反计算（back-calculation）增益 K_wu 防止积分器 wind-up

### 与传统控制的对比

| 特性 | 传统控制 | η-Control |
|------|----------|-----------|
| 控制变量 | d 轴控电压、q 轴控频率（或反之），独立调节 | 复电流统一控制电压幅值和相位 |
| 耦合处理 | 忽略或试图解耦频率-电压耦合 | 显式利用固有耦合 |
| 暂态表现 | 不完整或低效 | 快速抑制电压和频率波动 |
| 参考量 | 独立的 v_ref 和 ω_ref | 统一的 η_ref = 0 + jω_o |
| 电流限制 | 各轴独立限制 | 圆形限制器保持角度 |

### 仿真验证结果

#### WSCC 9-bus 系统
| 场景 | Standard | REGFM A1 | η-Control |
|------|----------|----------|-----------|
| 负载阶跃 (µ@5s) | 1.0 | 0.806 | **0.022** |
| 三相短路 (µ@5s) | 1.0 | 0.441 | **0.178** |

- η-control 的性能指标降至标准控制的 2%–18%
- 在负载阶跃场景中几乎同时与同步机惯性响应补偿功率缺额

#### 爱尔兰 1479-bus 传输电网
- 场景：东西互联线断开（500 MW 功率损失）
- CoI 频率变化：η-control < 50 mHz，传统控制 ≈ 600 mHz
- η-control 下系统动态更快（振荡频率 0.7 Hz vs 0.11 Hz）

### 鲁棒性分析
- **电流限制器**: 自适应调整，在不同 ı_max（1.9–2.4 pu）下均有效
- **远程测量延迟**: 50 ms 延迟时有影响，但可通过调低 K_η 缓解；变压器两侧测量延迟通常可忽略
- **CF 估计噪声**: 使用 PLL 估计 ρ 和 ω，在随机负载噪声下 η-control 仍优于传统控制
- **R/X 比**: R/X 比增大时 η-control 电压控制效果更佳（X=R 时最优）
- **EMT 动态**: 动态相量模型验证表明 η-control 不与快动态耦合，能更有效阻尼高频振荡

## 关联
- 相关实体: [[entities/rodrigo-bernal]], [[entities/federico-milano]]
- 相关概念: [[concepts/complex-frequency]], [[concepts/inverter-based-resources]], [[concepts/grid-forming-vs-grid-following]], [[concepts/regfm-a1]], [[concepts/performance-index-mu]], [[concepts/parks-vector]], [[concepts/center-of-inertia]]
- 参见: [[topics/cf-based-control-for-ibrs]], [[topics/complex-frequency-theory]]

## 引用来源
- [1] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — 论文全文，Section II–III 及 Appendices A–D

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
