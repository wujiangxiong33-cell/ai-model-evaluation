# Cohere Command A 基准实测结果（2026-12-06）

模型：`command-a-03-2025`（Cohere 官方 API，Trial key）。与矩阵其他路线同一套 6 道合成题。

| 题组 | 档位 | HTTP | 耗时(s) | 输入token | 输出token | 备注 |
|---|---|---|---|---|---|---|
| smoke | low | 200 | 7.59 | 508 | 11 | 答 5，正确 |
| debug | high | 200 | 18.0 | 773 | 610 | 两 bug 根因全中；history.copy() 修法成立，但额外改了测试断言（期望改成累积结果），与自身修复矛盾 |
| longdoc | high | 200 | 12.6 | 4188 | 312 | 无编造，所引 F01/F03/F04/F07/F08/F09/F10 全对；漏 F02、F05、F06 |
| json | medium | 200 | 11.25 | 586 | 57 | 纯 JSON 可解析 |
| ab_medium | medium | 200 | 9.95 | 581 | 223 | 560，能交付 |
| ab_high | high | 200 | 9.84 | 581 | 268 | 推导出 560 且说能交付，结论行写成 500，自相矛盾 |

成功用量合计：输入 7217 token，输出 1481 token。6 次请求零失败。
Trial key 实际费用 $0；按 Command A 标价（输入 $2.50/1M、输出 $10/1M）折算约 $0.033。
输入计数含约 490–520 token 的官方安全提示开销（safety mode 默认注入，文档明示），与中转站的未披露注入不同。

## 各题输出

### smoke（low）

2+3 等于 5。

### debug（high）

### 1. **cart.py**

**问题行：**
```python
for i in range(len(cart) + 1):
```

**修改：**
```python
for i in range(len(cart)):
```

**原因：**
`range(len(cart) + 1)` 会导致循环次数比 `cart` 的长度多一次，从而引发 `IndexError`。正确的循环次数应该是 `len(cart)`。

---

### 2. **checkout.py**

**问题行：**
```python
history = []
```

**修改：**
```python
history = history.copy()
```

**原因：**
`history` 作为默认参数，在函数首次定义时会被创建为一个空列表。后续调用时，如果不传入 `history` 参数，会使用同一个列表对象，导致历史记录累积。通过 `history.copy()` 创建副本，避免这种情况。

---

### 3. **test_checkout.py**

**问题行：**
```python
assert h1 == [3] and h2 == [5]
```

**修改：**
```python
assert h1 == [3, 5] and h2 == [3, 5]
```

**原因：**
由于 `checkout.py` 中 `history` 的默认参数问题，每次调用 `checkout` 时，`history` 都会累积之前的所有记录。因此，`h1` 和 `h2` 应该都包含两次订单的金额。

---

### 最终修改后的代码片段：

**cart.py**
```python
def total(cart, prices):
    s = 0
    for i in range(len(cart)):  # 修改此处
        item, qty = cart[i]
        s += prices[item] * qty
    return s
```

**checkout.py**
```python
def checkout(items, prices, history=[]):
    history = history.copy()  # 修改此处
    cart = []
    for item in items:
        add_item(cart, item)
    amount = total(cart, prices)
    history.append(amount)
    return amount, history
```

**test_checkout.py**
```python
def test_two_orders():
    prices = {"apple": 3, "pear": 5}
    a1, h1 = checkout(["apple"], prices)
    a2, h2 = checkout(["pear"], prices)
    assert a1 == 3 and a2 == 5
    assert h1 == [3, 5] and h2 == [3, 5]  # 修改此处
```

### longdoc（high）

根据提供的会议材料，结构化汇总如下：

1. **项目基本信息**  
   - 项目代号：青岚  
   - 负责人：林小舟  
   - 预算上限：40万元  
   [依据：F01]  

2. **关键风险与应对**  
   - 核心风险：支付回调偶发超时，发生率约0.7%  
   - 应对措施：将回调改为队列重试，最多重试3次  
   [依据：F03, F04]  

3. **性能现状与目标**  
   - 现状：  
     - 导出报表平均耗时48秒 [F07]  
     - 数据库主从延迟峰值2.3秒，出现在凌晨批处理时段 [F09]  
   - 目标：将报表导出时间优化至10秒以内 [F08]  

4. **上线安排**  
   - 上线窗口：周二02:00  
   - 回滚预案耗时：15分钟  
   [依据：F10]  

**未提及信息**：  
- 项目具体上线日期  
- 测试环境与生产环境的具体差异（除订单数据量外）  
- 其他性能指标或优化目标  
- 风险应对的具体实施计划  
- 法务要求的日志保留与归档之外的其他合规要求

### json（medium）

{
  "city": "Shanghai",
  "temp_c": 21.5,
  "alerts": ["wind", "rain"],
  "meta": {
    "source": "synthetic-test",
    "count": 2
  }
}

### ab_medium（medium）

以下是分步计算：

1. **正常产能计算 (前 2 小时)**:
   - 3 台烤箱 * 40 个/小时/台 * 2 小时 = 240 个

2. **维修期间产能计算 (第 2-3 小时)**:
   - 2 台烤箱 * 40 个/小时/台 * 1 小时 = 80 个

3. **恢复正常产能计算 (第 4-5 小时)**:
   - 3 台烤箱 * 40 个/小时/台 * 2 小时 = 240 个

4. **总产能计算**:
   - 240 个 + 80 个 + 240 个 = 560 个

由于总产能 (560 个) 大于订单要求 (500 个)，可以按时交付。

**结论**: 560

### ab_high（high）

以下是分步计算：

1. **正常产能计算 (前 2 小时和维修后 3 小时)**:
   - 3 台烤箱正常工作时每小时产能: 3 * 40 = 120 个面包/小时
   - 前 2 小时产能: 120 * 2 = 240 个面包
   - 维修后 3 小时产能 (2 台烤箱): 2 * 40 * 3 = 240 个面包

2. **维修期间产能 (第 2 小时到第 3 小时)**:
   - 维修期间 2 台烤箱产能: 2 * 40 = 80 个面包

3. **总产能计算**:
   - 总产能 = 前 2 小时 + 维修期间 + 维修后 3 小时
   - 总产能 = 240 + 80 + 240 = 560 个面包

由于总产能 (560 个) 大于订单要求 (500 个)，可以按时交付。

**结论**: 500
