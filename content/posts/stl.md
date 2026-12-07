+++
title = 'Stl'
date = '2026-12-07T23:46:24+08:00'
draft = false
description = '整理 Python 列表的 11 个方法，讲解下标、切片、浅拷贝，以及如何用列表实现栈和最小堆。'
tags = ['Python', 'list', '栈', '最小堆']
categories = ['学习笔记']
+++

# 基础容器的用法 python 版 --- list

## 0.简述

之前学了 c++ ，抱着天下语言都一家的心态去刷力扣用 python ，发现还是需要补很多基础知识，遂写此笔记。

## 1. list

### 1.0 简介

Python 的 list 是一个有顺序、可修改、允许重复元素的容器。你可以按下标取值、截取一段、添加或删除元素。用 append() 和 pop() 操作列表末尾时，它就能当栈用。

### 1.1 创建、取值和切片

```python
a = [10, 20, 30, 40]  # 直接创建
empty = []            # 空列表
list("abc")           # ['a', 'b', 'c']
list(range(3))        # [0, 1, 2]
```

下面以 `nums = [10, 20, 30, 40]` 为例。

| 写法 | 结果 | 含义 |
| --- | --- | --- |
| `nums[0]` | `10` | 第一个元素，下标从 0 开始 |
| `nums[-1]` | `40` | 最后一个元素 |
| `nums[1:3]` | `[20, 30]` | 从下标 1 开始，取到下标 3 前面 |
| `nums[:2]` | `[10, 20]` | 从开头取前两个 |
| `nums[2:]` | `[30, 40]` | 从下标 2 取到末尾 |
| `nums[::2]` | `[10, 30]` | 每次向前跳两个下标 |
| `nums[::-1]` | `[40, 30, 20, 10]` | 倒序生成新列表 |
| `len(nums)` | `4` | 元素总数 |
| `20 in nums` | `True` | 检查列表里是否有这个值 |

`nums[100]` 会触发 `IndexError`，`nums[:100]` 会取到列表末尾。二维列表的 `matrix[row][col]` 做了两次下标访问，先取一行，再取这一行里的元素。

### 1.2 全部 11 个列表方法

| 方法 | 作用 | 返回值 |
| --- | --- | --- |
| `a.append(x)` | 在末尾添加一个元素 | `None` |
| `a.extend(items)` | 把 `items` 中的元素逐个加到末尾 | `None` |
| `a.insert(i, x)` | 在下标 `i` 处插入 `x` | `None` |
| `a.remove(x)` | 删除第一个值为 `x` 的元素，找不到会报 `ValueError` | `None` |
| `a.pop()` 或 `a.pop(i)` | 删除末尾或指定下标的元素。列表为空或下标越界会报 `IndexError` | 被删除的元素 |
| `a.clear()` | 清空列表 | `None` |
| `a.index(x)` | 查找 `x` 第一次出现的位置，找不到会报 `ValueError` | 下标 |
| `a.count(x)` | 统计 `x` 出现了几次 | 次数 |
| `a.sort()` | 直接对原列表排序 | `None` |
| `a.reverse()` | 直接把原列表的顺序反过来 | `None` |
| `a.copy()` | 复制外层列表 | 新列表 |

备注: .copy()是浅拷贝，相当于就是两个指针指向相同的内存，但这两个指针是独立的。就相当于 b = a.copy() ，但是 b is a 为false

#### 1.2.1 `append()`、`extend()`、`remove()` 和 `pop()`

```python
a = [1, 2]
a.append([3, 4])   # a 是 [1, 2, [3, 4]]，添加了一整个列表

b = [1, 2]
b.extend([3, 4])   # b 是 [1, 2, 3, 4]，添加了两个数字

c = [10, 20, 10]
c.remove(10)       # c 是 [20, 10]，按值删掉第一个 10
value = c.pop(0)   # value 是 20，c 是 [10]，按下标取出并删除
```

#### 1.2.2 `sort()`、`sorted()` 和 `reverse()`

```python
nums = [3, 1, 2]
ordered = sorted(nums)   # ordered 是 [1, 2, 3]，返回一个新列表
nums.sort(reverse=True) # nums 是 [3, 2, 1]，直接修改 nums
nums.reverse()          # nums 是 [1, 2, 3]，把现有顺序反过来

records = [("A", 3), ("B", 1)]
records.sort(key=lambda item: item[1])  # 按元组里的第二项排序
```

`a.sort()` 的返回值是 `None`。想把排序结果存入变量，可以写 `b = sorted(a)`。

### 1.3 修改、拼接和遍历

```python
a = [10, 20, 30, 40]
a[0] = 99            # [99, 20, 30, 40]
a[1:3] = [7]         # [99, 7, 40]，用一个元素替换一段
del a[1]             # [99, 40]，按下标删除
del a[:1]            # [40]，删除一段

joined = [1, 2] + [3, 4]  # [1, 2, 3, 4]，生成新列表
zeros = [0] * 3           # [0, 0, 0]
a += [1, 2]               # a 是 [40, 1, 2]，扩展原列表
```

遍历时，`for value in nums` 只取值，`enumerate(nums)` 同时给出下标和值。给循环变量重新赋值时，要写回 `nums[i]` 才能修改该位置。

```python
nums = [1, 2, 3, 4]
for i, value in enumerate(nums):
    nums[i] = value * 2
print(nums)  # [2, 4, 6, 8]

doubled_evens = [x * 2 for x in [1, 2, 3, 4] if x % 2 == 0]
print(doubled_evens)  # [4, 8]，只把偶数翻倍并放进新列表
```

### 1.4 复制和二维列表

`b = a` 让两个变量指向同一个列表。`b = a.copy()`、`b = a[:]` 和 `b = list(a)` 会创建新的外层列表，子列表仍然共享。这叫浅拷贝。对于二维列表，用 `[row.copy() for row in a]` 可以把每一行也复制一份。

```python
grid = [[0] * 3] * 2
grid[0][0] = 9
print(grid)  # [[9, 0, 0], [9, 0, 0]]，两行引用同一个列表

grid = [[0] * 3 for _ in range(2)]
grid[0][0] = 9
print(grid)  # [[9, 0, 0], [0, 0, 0]]，每轮各创建一行

```

### 1.5 用列表实现栈和最小堆

栈按后进先出取元素。`append()` 入栈，`pop()` 出栈，`stack[-1]` 查看栈顶。这就是「有效的括号」里用的操作。

```python
stack = []
stack.append("A")
stack.append("B")
print(stack[-1])   # B，只看栈顶
print(stack.pop()) # B，取出最后放入的元素
```

最小堆也用列表存元素，通过 `heapq` 维护堆的顺序。`heap[0]` 是堆顶，`heappop()` 取出当前最小值。

```python
import heapq

heap = [5, 2, 8]
heapq.heapify(heap)
heapq.heappush(heap, 1)
print(heapq.heappop(heap))  # 1
```