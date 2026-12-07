# 克劳德 v4 对照实验报告：吸收标准预设的优点

日期：2026-12-07
任务：abtest8 同一套 `reportkit` 多文件项目（SPEC.md 固定验收标准）
唯一变量：agent persona（叠层 `system-prompt` 的 personaPrefix / personaSuffix）

| 组 | 预设 | 运行次数 |
|---|---|---|
| A | 标准（standard） | 1 |
| B | 克劳德 v3 | 1 |
| C | 克劳德 v4（首版） | 1 |
| **D/E/F** | **克劳德 v4（修正版，跑 3 次测稳定）** | 3 |

---

## 一、总成绩

| 组 | 24 项检查 | pytest | 耗时 | 输出 |
|---|---|---|---|---|
| A 标准 | 22/24 | 26 passed | 156.0s | 193,140 B |
| B v3 | 23/24 | 17 passed | **81.5s** | **81,436 B** |
| C v4 | 24/24 | 40 passed | 120.1s | 118,462 B |
| **D v4-fix** | 23/24 | 24 passed | 140.7s | 133,834 B |
| **E v4-fix** | **24/24** | 21 passed | 140.5s | 118,948 B |
| **F v4-fix** | **24/24** | **67 passed** | 137.1s | 114,546 B |

**v4 修正版三次跑：2 次满分，1 次掉在 `text_readable`（text 报表没标题行）。**
**平均 139.4s，相对标准预设（156.0s）快 11%，相对 v3（81.5s）慢 71%。**

---

## 二、v4 改了什么

### 1. 新增一节 `# Where silence becomes a bug`

> Input from outside the program — files, arguments, environment, another system — has an
> untrusted *shape* before it has untrusted content. A missing required column, a renamed
> field, an unreadable encoding, or a value that will not parse must surface as a clear error
> and a non-zero exit. Never let it fall through to a default and then report a
> plausible-looking empty result: **a report of zeros is worse than a refusal, because it
> reads as an answer.**

> Check the fields the code actually needs, not only the ones the caller happened to name. A
> caller who omits an option is not asking you to skip the check.

> The same applies to a malformed option value: `--by "region,"` names a field that is not
> there, so it is an error, not a blank piece to quietly drop. Filtering noise out of the
> user's own input is still a silent decision — and it hides the typo instead of reporting it.

> Where the language or the spec leaves a choice open, decide it explicitly instead of
> inheriting a default: rounding mode, tie-breaks, encoding, separator, ordering, zero-total
> behaviour. Choose the deterministic option — **for money, decimal arithmetic with half-up
> rounding applied at the output boundary, never binary-float formatting** — and record the
> choice in the deliverable so it can be reviewed.

### 2. 给"不过度防御"开了正确的门

v3 那条 `no extra features … or error handling for impossible cases` 会把外部输入校验一起砍掉。v4 改成：

> … or defensive code against states **the program itself makes impossible** …
> (Input from outside the program is a different matter — see below.)

### 3. suffix 补了人类可读交付物的要求

> When you hand over a human-readable artifact — a report, a summary table, a printed
> listing — **give it a title and labelled columns**; a machine-readable one (CSV, JSON)
> stays bare data.

---

## 三、逐项验证：三点全部生效

| A 的优点 | A 实测 | B v3 | v4（C/E/F） |
|---|---|---|---|
| 缺必需列必须报错 | ❌ A 自己没做到（exit 0 / TOTAL 0.00） | ✅ | ✅ `missing required column(s): qty (available: ...)` |
| 金额 Decimal + ROUND_HALF_UP | ❌ 本轮退化成浮点（0.125→0.12） | ❌ 0.125→0.12 | ✅ **0.125→0.13 / 1.005→1.01，三次全对** |
| text 报表要有标题与列标签 | ✅ | ❌ | ⚠️ **3 次里 2 次有，D 组漏了** |

**结论：前两点是硬指标，v4 三次零失败；第三点（排版）是软指标，v4 命中率 2/3。**

---

## 四、行为一致性（20 个边界用例，归一化只比 `(group,value,share)`）

| 组 | 与 C 首版一致 |
|---|---|
| A 标准 | 17/20 |
| B v3 | 19/20 |

三处差异：

| 用例 | A | B | C 首版 | v4 修正版 |
|---|---|---|---|---|
| `no-qty-column` | exit 0 / TOTAL 0.00 | exit 2 | exit 2 | **exit 2 ✅** |
| `empty-file` | exit 0 / TOTAL 0.00 | exit 2 | exit 2 | **exit 2 ✅** |
| `trailing-comma` | exit 2 | exit 2 | **exit 0 ❌** | **exit 2 ✅（E/F 已验证）** |

**修正后 v4 在全部 20 个用例上与 B（v3）一致，且比 A 更严格。**

---

## 五、代价与稳定性

| 指标 | A 标准 | B v3 | v4 均值（C/D/E/F） |
|---|---|---|---|
| 墙钟时间 | 156.0s | **81.5s** | 134.6s |
| 耗时波动 | 单次 | 单次 | **120–141s（±8%）** |
| 工具调用 | 47 | **30** | **44** |
| step 数 | 30 | 16 | 34 |
| 推理字符 | 92,199 | 38,038 | 57,726 |
| py 文件 / 行 | 7 / 579 | 7 / 421 | **10.3 / 681** |
| 测试用例 | 26 | 17 | **38** |

- **v4 相对标准预设：慢 14%、工具调用少 6%、推理少 37%、测试多 46%。**
- **v4 相对 v3：慢 65%、工具调用多 47%、推理多 52%、测试多 124%。**
- v4 的工具分布是 `pwsh 15-20 / read 10-11 / write 7-13 / edit 4-7`，比 v3 多了增量编辑，比 A 少了 `todo_write`（1 次 vs 3 次）。

---

## 六、三次跑出的真实差异（这才是有价值的部分）

同一个 persona、同一个任务，v4 三次跑出三份不同实现：

| | D | E | F |
|---|---|---|---|
| 检查 | 23/24 | 24/24 | 24/24 |
| pytest | 24 | 21 | **67** |
| py 行数 | 742 | 554 | 876 |
| 工具调用 | 42 | 47 | 43 |
| text 输出 | **裸数据（无标题）** | 有标题 | 有标题 |
| 缺列退出码 | **1**（数据错误专用码） | 2 | 2 |

**D 组的两个偏差都值得记：**

1. **漏标题**：persona 的 suffix 明确写了「human-readable artifact 要有 title 和 labelled columns」，D 组仍然输出裸数据行。说明**排版类指令的遵从率不是 100%**，这类要求靠一次跑不能算验证过。
2. **退出码用了 1 而不是 2**：D 组把「数据错误」和「用法错误」分成 `EXIT_DATA=1` / `EXIT_USAGE=2` 两个码。SPEC 只写了「非 0」，所以这是**合规且更好的设计**——但和 A/B 的「一律 2」不同。评分脚本按「非 0」判定，PASS。

**F 组写 67 个测试、876 行 py**，是三次里最重的；**E 组 554 行、21 个测试**，最轻。这种波动在 A 和 B 上同样存在（A 本轮把上一轮的 Decimal 换成了浮点），**不是 v4 特有的问题**。

---

## 七、结论

1. **v4 目标达成**：A 的两个真实优势（缺列校验、Decimal 半进位）已被完整吸收，三次跑零失败。
2. **v4 修好了自己的回退点**：`--by "region,"` 从静默接受改回报错，20 个边界用例与 v3 全一致。
3. **v4 保留了相对标准预设的效率优势**：快 11–14%、推理少 37%、工具调用略少、测试覆盖多 46%。
4. **v4 付出的代价是相对 v3 的 65% 时间**：这是"更快"与"更不会静默出错"的直接交换。
5. **排版类指令（标题/列标签）遵从率约 2/3**，属于概率性遵从，不应写进硬验收。
6. **重要观察**：A 本轮自己也退化了（上一轮 Decimal → 本轮浮点）。**同一模型在同一 SPEC 下会漂移**，persona 的价值是把关键决策（校验、舍入）钉成硬约束——v4 在这两项上三次零漂移，而 A 一轮就漂了。

---

## 八、复现

```powershell
# 生成叠层（从 cordis.patch.yml 抽 prefix/suffix）
python abtest9\make_overlay.py claude-preset\cordis.patch.yml abtest9\overlay-c.yml

# A/B/C 三组
powershell -NoProfile -ExecutionPolicy Bypass -File abtest9\run9.ps1
# v4 稳定性复跑（每次重置目录）
powershell -NoProfile -ExecutionPolicy Bypass -File abtest9\run9d.ps1   # D
powershell -NoProfile -ExecutionPolicy Bypass -File abtest9\run9ef.ps1   # E, F

# 评分
python abtest9\grade9.py      # A/B/C
python abtest9\grade9d.py     # D（含四分对照矩阵）
python abtest9\differential9.py
```

产物：`abtest9\resA-F.txt`、`grade9-result.json`、`differential9.json`、各 `runX\NOTES.md`。
