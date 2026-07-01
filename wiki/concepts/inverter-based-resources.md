# Inverter-Based Resources (IBR)（逆变器接口资源）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]

## 摘要
Inverter-Based Resources (IBR) 是指通过电力电子逆变器接入电网的发电资源，包括风力发电、光伏发电、储能等。与传统的同步发电机（Synchronous Machines, SMs）不同，IBR 没有固有同步能力，需要通过控制器实现与电网的同步和功率调节。IBR 的大量接入正在改变电力系统的动态特性，带来新的控制挑战。

## 详情

### IBR vs 同步机

| 特性 | 同步机 (SM) | 逆变器接口资源 (IBR) |
|------|-------------|----------------------|
| 同步方式 | 内在物理同步（转子惯性） | 外部强制同步（PLL/控制器） |
| 惯性 | 大（物理转动惯量） | 无（或虚拟惯性） |
| 电流限制 | 可承受较大暂态过电流 | 受半导体器件限制，过流裕度小 |
| 控制时间尺度 | 电压控制远快于频率控制 | 频率和电压控制时间尺度相近 |
| 功率耦合 | X≫R 时有功-频率、无功-电压解耦 | 耦合更强，尤其在 X≈R 的配电系统 |

### 控制结构
IBR 控制通常包括：
1. **同步环**: PLL（Grid-Following）或功率同步（Grid-Forming）
2. **外环**: 频率支撑（droop / 虚拟惯性）和电压调节（PI）
3. **内环**: 电流控制（dq 轴分量）

### 在 η-Control 中的角色
- [[concepts/eta-control]] 以 IBR 为控制对象
- IBR 的电流参考由 η-control 方程生成，输入到内环电流控制
- 论文中考虑 Grid-Following (GFL) 方案（与爱尔兰电网现状一致）
- 未来工作将扩展至 Grid-Forming (GFM) 结构

### 建模假设
- 简化电流控制：d/q 轴均为一阶延迟（T_d = T_q = 0.001 s）
- 理想 PLL 同步
- 圆形电流限制器管理器件安全和稳定性

## 关联
- 相关实体: [[entities/rodrigo-bernal]], [[entities/federico-milano]]
- 相关概念: [[concepts/eta-control]], [[concepts/grid-forming-vs-grid-following]], [[concepts/complex-frequency]]
- 参见: [[topics/cf-based-control-for-ibrs]]

## 引用来源
- [1] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — Section I, IBR 概念与控制结构描述
- [2] [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]] — References [1]–[4], IBR 相关综述

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/A Complex Frequency-Based Control for Inverter-Based Resources.pdf]]
