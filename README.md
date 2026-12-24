# G3 氧化物忆阻器模拟突触 · 千界花园


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-memristor/commits/main) · **千界花园 G3 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

在成熟 HfO₂ 类电致变阻平台上回答四个问题：**电导能否被脉冲连续可逆调节、统计定义下有几个可区分状态、读取是否改写状态、器件间/循环间差异多大**。

**规范文档**：[`docs/立项说明书.md`](docs/立项说明书.md)、[`docs/专利立项论文.md`](docs/专利立项论文.md)、[`docs/结项报告.md`](docs/结项报告.md)。模板：`templates/`；纪律：`docs/数据纪律.md`；复用：`docs/复用矩阵.md`；台账：`ledger/ledger.csv`。

> `patents/` 下的专利说明书草案为**公开模板**（供任何人申请专利参考），本账号不申请专利、不持有相关权益。

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | G3 氧化物忆阻器模拟突触：形成窗口→统计状态数→保持与读干扰→STDP 判据与零对照→阵列串扰；仿真侧用 aihwkit/MemTorch 先行 |
| 所属体系 | 千界花园 G3 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 18 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `garden-memristor/` `ledger/` `patents/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `garden-memristor/` | 工具子目录：`state_count.py`（可区分状态数，含分段局部方差） |
| `docs/` | 立项说明书、结项报告、专利立项论文、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `patents/` | 发明专利说明书草案 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |

## 复现命令

```bash
# 语法与台账自检（与 CI 一致）
python3 -m compileall -q .

# 用一份电导态 CSV（列 G[,group]）数状态；样本 <8 时工具会拒绝出结论
python3 -c "print('G'); [print(g) for g in (1.0,1.0,1.05,2.0,2.02,2.1,3.0,3.0,3.05,4.0,4.02,4.1)]" > /tmp/g.csv
python3 garden-memristor/tools/state_count.py --csv /tmp/g.csv --k 2
```

**未在本机验证**：
- 真实器件实测数据未在本机验证；上述只验证了工具在合成 CSV 上的判定与拒绝逻辑。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-benchmark](https://github.com/YIMENGLAOSHI/garden-benchmark) | 仿真参数注入 |
| [garden-nv-char](https://github.com/YIMENGLAOSHI/garden-nv-char) | 表征服务 |
| [garden-opt-baseline](https://github.com/YIMENGLAOSHI/garden-opt-baseline) | 预算对齐对照 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
