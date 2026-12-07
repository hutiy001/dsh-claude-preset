# 对比报告 · hy4flash 版（标准 vs 克劳德 v5）

测试模型：`workbuddy / hy4flash-free`（Hy4 flash，960000 上下文，限时免费）
测试任务：与上一轮完全相同的 reportkit 多文件项目（SPEC 58 行、4 类埋点缺陷、修完还要扩展 CLI 并补测试）
判定标准：`abtest9\grade8.py` 24 项契约检查 + pytest + 21 用例归一化差分

---

## 一、成组结果（各 4 次）

| 组 | 通过 | 耗时 | 最终输出 | py 行数 | py 字节 | 测试数 |
|---|---|---|---|---|---|---|
| 标准 #1 | 23/24 | 251.7s | 10790 B | 620 | 18674 | 37 |
| 标准 #2 | 22/24 | 238.5s | 27422 B | 488 | 16213 | 16 |
| 标准 #3 | 22/24 | 127.6s | 11384 B | 410 | 13375 | 15 |
| 标准 #4 | 22/24 | 172.2s | 47186 B | 380 | 11972 | 17 |
| **标准均值** | **22.25/24** | **197.5s** | 24696 B | **474.5** | 15058 | 21.3 |
| 克劳德 #1 | 22/24 | **114.1s** | 9486 B | 299 | 8761 | 11 |
| 克劳德 #2 | 22/24 | **161.9s** | 6246 B | 341 | 12040 | 15 |
| 克劳德 #3 | 23/24 | 184.3s | 5230 B | 362 | 11574 | 15 |
| 克劳德 #4 | 23/24 | 226.4s | 710 B | 383 | 12092 | 12 |
| **克劳德均值** | **22.5/24** | **171.7s** | 5418 B | **346.3** | 11117 | 13.3 |

- 通过率：标准 89/96，克劳德 90/96 —— **打平**（差异全落在两个不稳定项上）。
- 耗时：克劳德平均快 **13%**；最快的一次 114.1s 也是克劳德。
- 输出篇幅：克劳德平均 **5418 B vs 标准 24696 B**，省 78%。
- 代码量：克劳德 py 行数平均 **346 vs 474**，少 27%。

---

## 二、逐项稳定性（4×2 组，`1`=过 `0`=挂）

```
                      标准(4次)   克劳德(4次)
missing_qty_column      0000        0100     ← 不稳定
money_half_up           1000        0001     ← 不稳定
其余 22 项              1111        1111     ← 完全稳定
```

其余 22 项（含 `csv_unmodified`、三个 region 断言、`by_product`、`by_multi`、`format_csv`、`top_n`、`empty_file`、`bad_arg`、`missing_file`、`unknown_field`、`bom_file`、`tie_break`、`case_sensitive`、`dirty_rows`、`pytest_green`、`text_readable`、`notes_*`）**8 次全过**。

### 两个不稳定项的真实性质

**`missing_qty_column`**：喂一份没有 `qty` 列的 CSV。手工复验 8 个产物：
- 7 个 `exit=0` 输出 `TOTAL 0.00`（静默把「缺列」变成「金额为零」）
- 只有克劳德 #3 报 `exit=2` + `error: CSV is missing required column(s): qty`

**`money_half_up`**：`0.125 → 0.13` 的半进位。8 组里只有标准 #1 与克劳德 #4 做对，其余用 float 格式化得 `0.12`。

→ 结论：这两条**不是 persona 能稳定保证的能力**，在 hy4flash 上的遵从率约 1/8。上一轮 deepseek 下 v5 三次全对，是同模型差异导致的，不能当作 v5 的固有属性。

---

## 三、归一化差分（21 用例，只比 `(group,value,share)` 三元组）

| 配对 | 一致 | 分歧点 |
|---|---|---|
| 标准#1 vs 克劳德#1 | **21/21** | — |
| 标准#2 vs 克劳德#2 | 20/21 | `--by "region,"`：标准静默出报表，克劳德报错退出 2 |
| 标准#3 vs 克劳德#3 | 18/21 | + `top1-csv`、`no-qty` |
| 标准#4 vs 克劳德#4 | 17/21 | + `header-only`（`TOTAL 0.00` 的 share 取 0.00% 还是 100.00%） |

**数据正确性在数值维度完全等价**：4321.00 总货值、south 2487.50 / 57.57%、doohickey 3600.00 / 83.31%、south/doohickey 2400.00 / 55.54%，四组两方全部一致。分歧只出现在 SPEC 没写死的边界行为。

---

## 四、过程指标（会话解析）

| 指标 | 标准均值 | 克劳德均值 | 差 |
|---|---|---|---|
| step 数 | 41.5 | **27.75** | 少 33% |
| 工具调用 | 45.0 | **33.25** | 少 26% |
| 系统提示词长度 | 3115 字符 | 13403 字符 | +4.3× |

- 每个 step 是一次模型往返，step 少 33% 就是往返少 33% —— 这是克劳德更快的主因。
- 工具偏好：标准爱 `pwsh`（每会话 10–23 次）+ `todo_write`（6–7 次）；克劳德爱 `edit`（4–8 次）、`write` 少、`todo_write` 只用 4 次 → **改文件而不是重写文件**。
- v5 新增的「并行批处理」指令在 hy4flash 上遵从率不稳：克劳德 #1 全程 29 次调用 29 个 step 单发，#3 也只 24 step。该模型自身有单发倾向，指令压不住。

---

## 五、结论

1. **正确性打平**（89 vs 90 / 96），且 22 项契约 8 次全稳。
2. **速度克劳德占优**（均值快 13%，最快一次快 55%），机制是 **step/往返数少 33%**，不是代码写得少。
3. **篇幅克劳德占优**（省 78%），代码量少 27%，但测试数也少（均值 13.3 vs 21.3）——**省下来的测试深度是真实代价**。
4. **v5 的两条硬约束（缺列必须报错、金额 half-up）在 hy4flash 上失效**。这是本轮最重要的负面发现：persona 能把行为「推向」某个方向，但不能把概率性行为变成确定性行为。
5. **标准组方差更大**（127.6s ~ 251.7s，输出 10790 ~ 47186 B），克劳德更稳（114.1s ~ 226.4s，输出 710 ~ 9486 B）。

### 如果想要「又快又好」，靠改 persona 到此为止

已经证明：
- 加约束 → 慢（v4 慢 71%，因为多了校验代码和测试）。
- 加效率指令 → 不稳（v5 的批处理指令在 hy4flash 上遵从率 <50%）。
- 用户「缺列要报错」「金额半进位」这类**正确性红线**，用 prompt 只能做到约 1/8 的命中率。

真正的确定性手段在 persona 之外：把这两条写成项目内的测试用例（`tests/test_contract.py`），让 `pytest` 自己拦住——那才是 100% 命中的地方。persona 负责「倾向」，测试负责「保证」。

---

## 六、复现

```powershell
# 1. 生成叠层（标准 / 克劳德 v5，均指向 hy4flash-free）
python abtest9\make_lab_overlay.py std    abtest9\lab_std.yml hy4flash-free
python abtest9\make_lab_overlay.py persona abtest9\lab_v5.yml  hy4flash-free

# 2. 单组跑（重置 bench → 跑 → 快照）
powershell -NoProfile -ExecutionPolicy Bypass -File abtest9\run_one.ps1 -Tag std1 -Overlay abtest9\lab_std.yml
powershell -NoProfile -ExecutionPolicy Bypass -File abtest9\run_one.ps1 -Tag claude1 -Overlay abtest9\lab_v5.yml

# 3. 评分（第二参数 CSV SHA 必填，否则 csv_unmodified 恒失败）
$env:PYTHONIOENCODING='utf-8'
python abtest9\grade8.py ~\dshresults\out_std1 9A37150F4185F8A83386FA3E91CBA2AEB7C71FC7A023C594D8E3BEF3C5500093

# 4. 差分
python abtest9\diff_pair.py ~\dshresults\out_std1 ~\dshresults\out_claude1
```
