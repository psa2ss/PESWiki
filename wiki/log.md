# 变更日志

## 2026-07-01
- 🏗️ 初始化: Wiki 目录结构创建完成
- 📝 配置: SCHEMA.md 规则文件编写完成，含页面模板和字段说明
- 📋 索引: wiki/index.md 空索引创建
- 📋 日志: wiki/log.md 变更日志创建

## 2026-07-01 — Ingest: Complex_Frequency.pdf
- ✨ 新增: [[entities/federico-milano]] — 论文作者，IEEE Fellow，UCD 教授
- ✨ 新增: [[entities/ucd]] — 作者所属机构
- ✨ 新增: [[concepts/complex-frequency]] — 复频率 η̄ = ρ + jω 核心概念页
- ✨ 新增: [[concepts/frequency-divider-formula]] — FDF 频率分配公式
- ✨ 新增: [[concepts/parks-vector]] — Park 向量定义与极坐标表示
- ✨ 新增: [[concepts/qss-model]] — QSS 准稳态模型框架
- ✨ 新增: [[concepts/center-of-inertia]] — CoI 惯性中心频率概念
- ✨ 新增: [[topics/complex-frequency-theory]] — 理论综述页，含框架概览和仿真验证
- 🔗 链接: [[entities/federico-milano]] ↔ [[concepts/complex-frequency]] ↔ [[concepts/frequency-divider-formula]]
- 🔗 链接: [[concepts/complex-frequency]] ↔ [[concepts/parks-vector]] ↔ [[concepts/qss-model]]
- 🔗 链接: [[topics/complex-frequency-theory]] ↔ 所有概念和实体页
- 📝 更新: [[wiki/index.md]] — 从 0 页更新为 7 页（2实体 + 4概念 + 1主题）

## 2026-07-01 — Ingest: A Complex Frequency-Based Control for Inverter-Based Resources.pdf
- ✨ 新增: [[entities/rodrigo-bernal]] — 共同作者，UCD 博士生
- ✨ 新增: [[concepts/eta-control]] — η-control 核心控制方案
- ✨ 新增: [[concepts/inverter-based-resources]] — IBR 逆变器接口资源概念
- ✨ 新增: [[concepts/grid-forming-vs-grid-following]] — GFM vs GFL 分类
- ✨ 新增: [[concepts/regfm-a1]] — REGFM A1 droop 控制 GFM 模型
- ✨ 新增: [[concepts/performance-index-mu]] — 基于 CF 的动态性能指标 µ
- ✨ 新增: [[topics/cf-based-control-for-ibrs]] — 论文综述页，含控制框架和多场景验证
- 📝 更新: [[entities/federico-milano]] — 新增学术职务、FRESLIPS 项目、η-control 贡献
- 📝 更新: [[entities/ucd]] — 新增 FRESLIPS 项目资助、Bernal 信息
- 📝 更新: [[concepts/complex-frequency]] — 新增控制应用和性能量化属性、交叉引用
- 📝 更新: [[concepts/center-of-inertia]] — 新增 η-Control 中 CoI 频率的应用
- 🔗 链接: [[entities/rodrigo-bernal]] ↔ [[entities/federico-milano]] ↔ [[concepts/eta-control]]
- 🔗 链接: [[concepts/eta-control]] ↔ [[concepts/complex-frequency]] ↔ [[concepts/inverter-based-resources]]
- 🔗 链接: [[concepts/eta-control]] ↔ [[concepts/grid-forming-vs-grid-following]] ↔ [[concepts/regfm-a1]]
- 🔗 链接: [[concepts/eta-control]] ↔ [[concepts/performance-index-mu]] ↔ [[concepts/center-of-inertia]]
- 🔗 链接: [[topics/cf-based-control-for-ibrs]] ↔ [[topics/complex-frequency-theory]]（理论→应用）
- 📝 更新: [[wiki/index.md]] — 从 7 页更新为 13 页（3实体 + 9概念 + 2主题）

## 2026-07-01 — Ingest: Taxonomy of Power Converter Control Schemes Based on the Complex Frequency Concept.pdf
- ✨ 新增: [[entities/dionysios-moutevelis]] — 第一作者，IMDEA Energy 博士研究员
- ✨ 新增: [[entities/javier-roldan-perez]] — 共同作者，IMDEA Energy 研究员
- ✨ 新增: [[entities/milan-prodanovic]] — 共同作者，IMDEA Energy 电气系统部主管
- ✨ 新增: [[entities/imdea-energy]] — 西班牙马德里能源研究所
- ✨ 新增: [[concepts/cf-derivative-operator]] — CF 导数算子一般化扩展
- ✨ 新增: [[concepts/internal-frequency]] — 变换器内部频率概念
- ✨ 新增: [[concepts/pll]] — 锁相环同步机制
- ✨ 新增: [[concepts/vsm]] — 虚拟同步机控制策略
- ✨ 新增: [[concepts/power-based-synchronization]] — 功率同步策略（P-f droop + VSM）
- ✨ 新增: [[concepts/converter-control-taxonomy]] — 变换器控制方案分类框架
- ✨ 新增: [[topics/cf-converter-control-taxonomy]] — 论文综述页，含理论框架和仿真验证
- 📝 更新: [[entities/federico-milano]] — 新增分类框架贡献、Subcommittee 主席职务
- 📝 更新: [[entities/ucd]] — 新增 Moutevelis 访问研究者信息
- 📝 更新: [[concepts/complex-frequency]] — 新增导数算子推广、内部频率、分类框架应用
- 📝 更新: [[concepts/grid-forming-vs-grid-following]] — 新增 GFL/GFM 子分类及 CF 分析结论
- 📝 更新: [[concepts/center-of-inertia]] — 新增 CoI 频率在 VSM/同步机类比中的角色
- 🔗 链接: [[entities/dionysios-moutevelis]] ↔ [[entities/imdea-energy]] ↔ [[entities/federico-milano]]
- 🔗 链接: [[concepts/cf-derivative-operator]] ↔ [[concepts/internal-frequency]] ↔ [[concepts/converter-control-taxonomy]]
- 🔗 链接: [[concepts/pll]] ↔ [[concepts/grid-forming-vs-grid-following]] ↔ [[concepts/vsm]] ↔ [[concepts/power-based-synchronization]]
- 🔗 链接: [[topics/cf-converter-control-taxonomy]] ↔ [[topics/complex-frequency-theory]] ↔ [[topics/cf-based-control-for-ibrs]]（三篇论文形成完整知识链）
- ⚠️ 矛盾标注: [[topics/cf-converter-control-taxonomy]] — 与 η-control 的关系：本文为描述性（分类分析），η-control 为规范性（控制设计），两者互补
- 📝 更新: [[wiki/index.md]] — 从 15 页更新为 26 页（7实体 + 16概念 + 3主题）
