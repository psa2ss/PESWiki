# Converter Control Taxonomy（变换器控制方案分类框架）

> **类型**: concept
> **创建时间**: 2026-07-01
> **最后更新**: 2026-07-01
> **来源**: [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]

## 摘要
变换器控制方案分类框架是基于 [[concepts/complex-frequency]] 概念建立的系统性分类方法，用于解析各类变换器控制环节（内环电流/电压控制、PLL 同步、功率同步、外环 droop/VSM）对母线频率和变换器 [[concepts/internal-frequency|内部频率]] 的贡献。该框架还可将同步发电机与变换器在统一理论工具下进行对比。

## 详情

### 核心思想
通过 [[concepts/cf-derivative-operator]]，将复功率变化率 ṡ 与各控制环节的参数建立解析关系，从而：
1. **解耦**各子控制器对频率的贡献
2. **识别**关键控制参数
3. **分类**同步机制和控制方案
4. **统一**同步机与变换器的分析框架

### 分类结构

#### GFL（跟网型）控制配置

| 子配置 | 同步 | 外环 | CF 效应 |
|--------|------|------|---------|
| 恒电流参考 | PLL | 无 | κ_PI 平移 + PLL δ̇ |
| 恒功率参考 | PLL | 功率控制器 | η̄_v − κ_PI 影响功率偏差 |
| 虚拟导纳 | PLL | 电压参考 | 电压支撑 + 导纳效应 |
| 外环控制 | PLL | dc/ac 电压 PI | 仅影响 ρ，不影响 ω |

#### GFM（构网型）控制配置

| 子配置 | 同步 | 外环 | CF 效应 |
|--------|------|------|---------|
| P-f droop | 功率 droop | Q-V droop | η̄_v − jδ̇，m_p 主导 |
| VSM | 虚拟摇摆 | VSM 电压 | η̄_v − jδ̇，J_v/D_p 主导 |

### 关键控制环节及参数

#### 电流控制器（PI）
- 参数：κ_PI = K_i / K_p
- 效应：CF 实部的常数平移，不影响虚部
- VFF（Voltage Feed-Forward）效应与 K_p 成反比

#### 电压控制器（PI）
- 参数：K^v_p, K^v_i
- 效应：K^v_p 调制电压频率，类似于外环 K^o_p 调制 ρ

#### 外环控制器（GFL）
- dc 电压 PI：K^dc_p, K^dc_i
- ac 电压 PI：K^ac_p, K^ac_i
- 统一表示为 K^o_p, K^o_i
- 效果：仅影响 ρ（幅值变化），不影响 ω（频率变化）

### VFF（Voltage Feed-Forward）
- **启用 VFF**：K_p 变化不影响 CF
- **禁用 VFF**：K_p 调制 CF，影响与 K_p 成反比
- VFF 的动态效应与 1/K_p 成正比

### 虚拟导纳环
- 模拟导纳 Y_v = G_v + jB_v 以提供电压支撑
- 适用于阻性或弱电网场景
- 由 [[entities/javier-roldan-perez]] 等提出 [32]

### 仿真验证
基于改进 WSCC 9-bus 系统，在 bus 5 连接变换器：
- 扰动：t=1s 断开 bus 5 负载
- 工具：Dome（参见 [[entities/federico-milano]]）
- 验证内容：PLL 带宽、κ_PI、VFF、外环增益、droop 增益、VSM 阻尼对 CF 的影响
- 控制应用：PFR 输入信号选择、VSM vs 同步机对比

## 关联
- 相关概念: [[concepts/complex-frequency]], [[concepts/cf-derivative-operator]], [[concepts/internal-frequency]], [[concepts/pll]], [[concepts/vsm]], [[concepts/power-based-synchronization]], [[concepts/grid-forming-vs-grid-following]]
- 相关实体: [[entities/dionysios-moutevelis]], [[entities/federico-milano]], [[entities/imdea-energy]]
- 参见: [[topics/cf-converter-control-taxonomy]]

## 引用来源
- [1] [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]] — Sections III–VI, Table I

## 变更记录
- 2026-07-01: 初始创建，来源 [[raw/Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf]]
