# Complex Frequency-Based Control for IBRs（基于复频率的 IBR 控制）

> **类型**: topic
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]

## 摘要
本文综述了 Rodrigo Bernal 和 Federico Milano 发表于 Journal of Modern Power Systems and Clean Energy (2024) 的论文，该论文提出了基于 [[concepts/complex-frequency]] 概念的 [[concepts/eta-control]] 方案，用于 [[concepts/inverter-based-resources]] 的统一频率-电压控制。该方案通过维持逆变器端电压的复频率恒定，显式利用频率与电压幅值之间的固有耦合，在 WSCC 9-bus 系统和爱尔兰 1479-bus 传输电网中均显著优于传统 droop/PI 控制和虚拟惯性方案。

## 详情

### 论文基本信息
- **标题**: A Complex Frequency-Based Control for Inverter-Based Resources
- **作者**: [[entities/rodrigo-bernal]] (IEEE Member), [[entities/federico-milano]] (IEEE Fellow)
- **期刊**: Journal of Modern Power Systems and Clean Energy (arXiv:2501.00448v1, 31 Dec 2024)
- **资助**: Sustainable Energy Authority of Ireland (SEAI), 项目 FRESLIPS, Grant No. RDD/00681

### 理论框架概览

```
传统 IBR 控制 ───── 独立控制 d 轴(电压) 和 q 轴(频率) ───── 忽略耦合，暂态低效
                          │
                  引入 Complex Frequency 概念
                          │
              ┌───────────┼───────────┐
              │           │           │
         η_ref 设定    电流动态方程   圆形限制器
         (ρ=0,jω_o)   (Park 导数算子)  (保持角度)
              │           │           │
              └─────→ η-Control ←─────┘
                          │
              ┌───────────┼───────────┐
              │           │           │
         频率调节      电压调节     耦合利用
         (ω→nominal)  (ρ→0)      (有功↔无功)
```

### 核心贡献

1. **提出 η-control**: 以 CF 为动态参考，通过电流参考方程 (7) 实现统一控制
2. **统一频率-电压调节**: 将电压相位和幅值作为单一复变量控制，区别于传统解耦方案
3. **完整实现**: 含 wash-out 滤波器、外环接口、圆形电流限制器和反计算 anti-windup
4. **多场景验证**: 负载阶跃、三相短路、电流限制、延迟、噪声、R/X 比、EMT 动态

### 仿真验证总结

#### WSCC 9-bus 系统（Bus 2 的 SM 替换为 IBR）

| 场景 | Standard µ@5s | REGFM A1 µ@5s | η-Control µ@5s |
|------|---------------|---------------|-----------------|
| 负载阶跃 (+16%) | 1.0 | 0.806 | **0.022** |
| 三相短路 (Bus 7) | 1.0 | 0.441 | **0.178** |

**关键发现**:
- η-control 几乎与同步机惯性响应同时补偿功率缺额
- 故障期间 η-control 减小 d 轴电流而传统方案增大它
- 电流限制器在 ı_max = 1.9–2.4 pu 范围内均有效（对应 ~14%–32% 功率备用）
- 50 ms 远程测量延迟可通过调低 K_η 缓解
- R/X 比增大时 η-control 电压控制效果更优
- 动态相量（EMT 级）仿真验证了 η-control 不与快动态耦合

#### 爱尔兰 1479-bus 传输电网

| 指标 | Standard | η-Control |
|------|----------|-----------|
| CoI 频率变化 | ≈ 600 mHz | **< 50 mHz** |
| 频率 nadir 到达时间 | ~3 s | **~0.4 s** |
| 振荡模式 | ~0.11 Hz | ~0.7 Hz |

- 场景：东西互联线 (EWIC) 断开，500 MW 功率损失
- 两个控制器均满足爱尔兰电网技术规范（[48, 52] Hz, [200, 245] kV）
- η-control 在全系统电压和 CoI 频率响应上均有显著改善

### CF 的应用拓展
本文展示了 [[concepts/complex-frequency]] 从理论分析工具到控制设计工具的转变：
- Milano 2022 原始论文：定义 CF 概念，建立分析方程 → [[topics/complex-frequency-theory]]
- 本文：将 CF 作为控制参考，设计实际控制器 → [[concepts/eta-control]]
- 相关工作：CF 还用于Converter控制分类 [26]、电力系统动态建模 [27]、同步与droop推广 [28]、局部动态性能量化 [20][22]

### 未来研究方向
- 将 η-control 扩展至 GFM 结构
- HIL（Hardware-in-the-Loop）仿真测试
- 与 AGC 的协调控制
- 有功功率外环与备用容量管理

## 关联
- 相关实体: [[entities/rodrigo-bernal]], [[entities/federico-milano]], [[entities/ucd]]
- 相关概念: [[concepts/eta-control]], [[concepts/complex-frequency]], [[concepts/inverter-based-resources]], [[concepts/grid-forming-vs-grid-following]], [[concepts/regfm-a1]], [[concepts/performance-index-mu]], [[concepts/parks-vector]], [[concepts/center-of-inertia]]
- 参见: [[topics/complex-frequency-theory]]

## 引用来源
- [1] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — 论文全文

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
