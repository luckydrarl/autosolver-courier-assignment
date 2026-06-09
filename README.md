# 外卖配送任务分配求解器

本仓库用于提交外卖配送任务分配赛题的源码。官方评测环境只需要上传
`solver.py`，并导入其中的：

```python
solve(input_text: str) -> list
```

返回格式：

```python
[(task_id_list_str, [courier_id, ...]), ...]
```

## 方法概述

求解器是一个轻量级 AutoSolver：

- 解析输入 TSV，去重任务-骑手候选；
- 使用位掩码检查任务组冲突；
- 自动生成多类候选策略，包括贪心、期望成本排序、合单收益排序、匹配分区、动态贪心和随机扰动；
- 对候选分区进行主骑手匹配，再分配备选骑手以降低拒单风险；
- 使用搬移、交换、三环交换和固定种子退火做局部重平衡；
- 在时间限制内返回当前最优可行方案。

## 官方约束

- 每个测试用例 10 秒；
- 输出方案必须覆盖尽量多的订单；
- 同一订单不能重复出现在多个任务组；
- 同一骑手不能重复分配到多个任务组；
- 输出的 `(task_id_list_str, courier_id)` 必须来自输入候选。

## 线上评测记录

近期稳定评测记录：

| 指标 | 结果 |
| --- | --- |
| 完成算例 | 10 / 10 |
| 平均惩罚分数 | 约 727.7 |
| large_seed301 | 约 672 |
| large_seed302 | 约 637 |
| scarce_couriers_seed401 | 约 1679 |
| tiny_seed42 | 约 152 |

## 本地检查

```powershell
python -m py_compile .\solver.py
```

如需用样例文件本地运行，可调用：

```python
from solver import solve

with open("large_seed301.txt", "r", encoding="utf-8") as f:
    result = solve(f.read())

print(result[:5])
```

## 文件说明

- `solver.py`：官方提交文件；
- `README.md`：项目说明；
- `demo.html`：作品展示页，可选。
