+++
title = 'Python 基础容器与数据结构'
date = '2026-12-10T22:44:24+08:00'
draft = false
description = '整理前 13 课用到的 Python 容器和数据结构，附方法、复杂度、常见错误与力扣例题。'
tags = ['Python', 'list', 'set', 'dict', 'tuple', 'Counter', '栈', '最小堆', '链表', '力扣']
categories = ['学习笔记']
+++

# 基础容器的用法 Python 版

## 0. 简述

之前学了 C++，抱着天下语言都一家的心态去刷力扣用 Python，发现还是需要补很多基础知识，遂写此笔记。

文章从刷过的题出发。`list` 可以像 C++ 的 `vector` 一样按下标访问，`set` 和 `dict` 在刷题中常承担 `unordered_set` 和 `unordered_map` 的角色。遇到括号匹配、Top-K 这类题，再看列表怎样配合不同的操作实现栈和堆。

## 1. list 列表

### 1.0 简介

Python 的 `list` 是一个有顺序、可修改、允许重复元素的容器。你可以按下标取值、截取一段、添加或删除元素。用 `append()` 和 `pop()` 操作列表末尾时，它就能当栈用。

### 1.1 创建、取值和切片

```python
a = [10, 20, 30, 40]   # 直接创建
empty = []             # 空列表
list("abc")            # ['a', 'b', 'c']
list(range(3))         # [0, 1, 2]
```

下面以 `nums = [10, 20, 30, 40]` 为例。

| 写法 | 结果 | 含义 |
| --- | --- | --- |
| `nums[0]` | `10` | 第一个元素，下标从 0 开始 |
| `nums[-1]` | `40` | 最后一个元素 |
| `nums[1:3]` | `[20, 30]` | 从下标 1 取到下标 3 前面 |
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
| `a.remove(x)` | 按值删除第一个 `x`，找不到时报 `ValueError` | `None` |
| `a.pop()` 或 `a.pop(i)` | 删除末尾或指定下标的元素，空列表或越界时报 `IndexError` | 被删除的元素 |
| `a.clear()` | 清空列表 | `None` |
| `a.index(x)` | 查找 `x` 第一次出现的位置，找不到时报 `ValueError` | 下标 |
| `a.count(x)` | 统计 `x` 出现几次 | 次数 |
| `a.sort()` | 对原列表排序 | `None` |
| `a.reverse()` | 把原列表的现有顺序反过来 | `None` |
| `a.copy()` | 对列表做浅拷贝 | 新列表 |

`a.index(x, start, stop)` 还可以指定搜索范围，`stop` 对应的下标不包含在内，返回值仍是相对于整个列表的下标。

#### 1.2.1 append()、extend()、remove() 和 pop()

```python
a = [1, 2]
a.append([3, 4])   # a 是 [1, 2, [3, 4]]，添加了一整个列表

b = [1, 2]
b.extend([3, 4])   # b 是 [1, 2, 3, 4]，添加了两个数字

c = [10, 20, 10]
c.remove(10)       # c 是 [20, 10]，按值删掉第一个 10
value = c.pop(0)   # value 是 20，c 是 [10]
```

#### 1.2.2 sort()、sorted() 和 reverse()

```python
nums = [3, 1, 2]
ordered = sorted(nums)   # ordered 是 [1, 2, 3]，nums 仍是 [3, 1, 2]
nums.sort(reverse=True)  # nums 是 [3, 2, 1]
nums.reverse()           # nums 是 [1, 2, 3]，把现有顺序反过来

records = [("A", 3), ("B", 1)]
records.sort(key=lambda item: item[1])
print(records)           # [('B', 1), ('A', 3)]
```

`a.sort()` 的返回值是 `None`。想把排序结果存入变量，可以写 `b = sorted(a)`。`key` 指定用什么值参与比较。排序是稳定的，`key` 相同的元素会保留原来的相对顺序。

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

`for value in nums` 逐个给出元素，`enumerate(nums)` 同时给出下标和值。给循环变量重新赋值只会改变这个变量。要替换列表里的元素，可以写回 `nums[i]`。

```python
nums = [1, 2, 3, 4]
for i, value in enumerate(nums):
    nums[i] = value * 2
print(nums)  # [2, 4, 6, 8]

doubled_evens = [x * 2 for x in [1, 2, 3, 4] if x % 2 == 0]
print(doubled_evens)  # [4, 8]，只把偶数翻倍并放进新列表
```

### 1.4 复制和二维列表

`b = a` 让两个变量指向同一个列表。`b = a.copy()`、`b = a[:]` 和 `b = list(a)` 会创建新的外层列表。新列表里保存的是原列表中各个元素的引用。这叫**浅拷贝**。

```python
a = [[1, 2], [3, 4]]
b = a.copy()

print(b is a)        # False，外层是两个列表
print(b[0] is a[0])  # True，第一行由两个列表共同引用

b.append([5, 6])
print(a)            # [[1, 2], [3, 4]]，给 b 加一行只影响 b

b[0][0] = 99
print(a)            # [[99, 2], [3, 4]]，修改的是共享的第一行
```

对于二维整数列表，用 `[row.copy() for row in a]` 可以把每一行也复制一份。创建矩阵时，列表乘法也会重复已有的对象引用。

```python
grid = [[0] * 3] * 2
grid[0][0] = 9
print(grid)  # [[9, 0, 0], [9, 0, 0]]，两行引用同一个列表

grid = [[0] * 3 for _ in range(2)]
grid[0][0] = 9
print(grid)  # [[9, 0, 0], [0, 0, 0]]，每轮各创建一行
```

力扣 **74「搜索二维矩阵」** 把矩阵视为一段按行排列的有序序列。假设有 `cols` 列，一维下标 `mid` 对应的行是 `mid // cols`，列是 `mid % cols`。例如 `2 × 3` 的矩阵里，下标 `3` 对应 `matrix[1][0]`。

### 1.5 用列表实现栈和最小堆

**栈按后进先出取元素。** `append()` 入栈，`pop()` 出栈，`stack[-1]` 查看栈顶。访问之前可以用 `if stack:` 检查栈里有没有元素。

```python
stack = []
stack.append("A")
stack.append("B")
print(stack[-1])   # B，只看栈顶
print(stack.pop()) # B，取出最后放入的元素
print(stack)       # ['A']
```

力扣 **20「有效的括号」**用栈保存还没配对的左括号。读到右括号时，最近放进去的左括号必须和它匹配。读到右括号却发现栈为空，或者字符串读完后栈里还有左括号，都应该返回 `False`。

最小堆也用列表存元素，通过 `heapq` 维护堆的顺序。`heap[0]` 是堆顶，`heappop()` 取出当前最小值，第 6 节会用它做 Top-K。

### 1.6 常用操作的复杂度

| 操作 | 时间复杂度 |
| --- | --- |
| `a[i]`、`a[i] = x`、`len(a)` | `O(1)` |
| `a.append(x)` | 均摊 `O(1)`，扩容时偶尔需要搬运已有元素 |
| `a.pop()` | `O(1)` |
| `a.insert(0, x)`、`a.pop(0)` | `O(n)`，其余元素要移动 |
| `x in a`、`a.remove(x)`、`a.count(x)` | 最坏 `O(n)` |
| 切片取出 `k` 个元素 | `O(k)`，额外空间也是 `O(k)` |

力扣 **1480「一维数组的动态和」**用 `append()` 收集每一步的结果。**704「二分查找」**依赖下标访问，时间是 `O(log n)`。**283「移动零」**用下标写回原列表，靠一个写入下标保持非零元素原来的相对顺序。

## 2. set 集合

### 2.1 创建、去重和成员判断

`set` 保存一组互不重复的元素。集合元素需要可哈希，常见例子有整数、字符串和由整数构成的坐标元组。集合按成员关系使用，需要有确定的输出顺序时，可以用 `sorted(s)` 拿到一个有序列表。

```python
seen = set()            # 空集合，{} 会创建空字典
seen.add(3)
seen.add(3)
seen.add(7)

print(len(seen))        # 2
print(3 in seen)        # True
print(set([1, 1, 2]))   # 有两个元素，1 和 2
```

`x in s`、`s.add(x)` 和 `s.discard(x)` 的平均时间通常是 `O(1)`。这就是查重时建一个集合的理由。集合额外占用 `O(n)` 空间，换来遍历时快速查询。

### 2.2 添加、删除和集合运算

| 写法 | 作用 |
| --- | --- |
| `s.add(x)`、`s.update(items)` | 添加一个元素，或者逐个添加一批元素 |
| `s.remove(x)` | 删除 `x`，元素不存在时报 `KeyError` |
| `s.discard(x)` | 删除 `x`，元素不存在时直接结束 |
| `s.pop()` | 删除并返回任意一个元素，空集合时报 `KeyError` |
| `s.clear()`、`s.copy()` | 清空集合，或者返回一个浅拷贝 |
| `a \| b`、`a.union(b)` | 并集，两边至少出现一次 |
| `a & b`、`a.intersection(b)` | 交集，两边都出现 |
| `a - b`、`a.difference(b)` | 差集，只在 `a` 出现 |
| `a ^ b`、`a.symmetric_difference(b)` | 对称差集，只在其中一边出现 |
| `a <= b`、`a.issubset(b)` | 检查 `a` 是否是 `b` 的子集 |
| `a >= b`、`a.issuperset(b)` | 检查 `a` 是否是 `b` 的超集 |
| `a.isdisjoint(b)` | 检查两边是否没有共同元素 |

`intersection_update()`、`difference_update()` 和 `symmetric_difference_update()` 会把相应的运算结果写回原集合。`update()` 对应原地取并集。

```python
old = {"A01", "A02", "A04"}
new = {"A02", "A03", "A04"}

print(sorted(old & new))  # ['A02', 'A04']，共同检出
print(sorted(new - old))  # ['A03']，新增检出
print(sorted(old - new))  # ['A01']，原来检出、后来漏掉
```

### 2.3 力扣 217「存在重复元素」

遍历时先查当前数字是否已经出现，再把它加入集合。平均时间是 `O(n)`，额外空间是 `O(n)`。

```python
def contains_duplicate(nums):
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False

assert contains_duplicate([1, 2, 1])
assert not contains_duplicate([1, 2, 3])
```

## 3. dict 字典

### 3.1 创建、查找和修改

`dict` 保存「键 → 值」的映射。键需要可哈希，每个键对应一个值。给已有键再次赋值会更新它对应的值。`key in d` 检查键，查找、插入和删除通常是平均 `O(1)`。

```python
seen = {"a": 0, "b": 1}
seen["c"] = 2
seen["b"] = 3

print(seen["a"])      # 0
print("a" in seen)    # True
print(seen.get("z"))  # None，缺少这个键
print(seen.get("z", -1))  # -1，使用自己给的默认值
```

访问缺少的键时，`d[key]` 会报 `KeyError`。存在性和对应值是两件事。两数之和中，下标 `0` 是有效答案，而 `bool(0)` 是 `False`，所以判断一个数字是否记录过时用 `if num in seen:`。

### 3.2 常用方法

| 方法 | 作用 |
| --- | --- |
| `d.get(key, default)` | 取值，缺键时返回默认值，字典保持原样 |
| `d.setdefault(key, default)` | 取值，缺键时先插入默认值，再返回它 |
| `d.keys()`、`d.values()`、`d.items()` | 返回键、值、键值对的视图 |
| `d.update(other)` | 合并键值对，同名键用新值覆盖 |
| `d.pop(key)` | 删除并返回指定键的值，可以给缺键时的默认值 |
| `d.popitem()` | 删除并返回最后插入的一对 `(key, value)` |
| `d.clear()`、`d.copy()` | 清空字典，或者返回一个浅拷贝 |
| `dict.fromkeys(keys, value)` | 用一批键和一个共同的值创建字典 |

`keys()`、`values()` 和 `items()` 的视图能看到字典后续的变化。`for key in d` 默认遍历键。遍历时要增删键，可以先用 `list(d)` 拿到键的快照。

```python
counts = {}
for ch in "banana":
    counts[ch] = counts.get(ch, 0) + 1
print(counts)  # {'b': 1, 'a': 3, 'n': 2}

groups = {}
groups.setdefault("train", []).append("A01")
groups.setdefault("train", []).append("A02")
print(groups)  # {'train': ['A01', 'A02']}
```

用 `dict.fromkeys(["train", "dev"], [])` 创建字典时，两个键共享同一个列表。如果需要独立的列表，可以写 `{key: [] for key in ["train", "dev"]}`。

### 3.3 刷题时怎么选键和值

| 题目 | 键 | 值 |
| --- | --- | --- |
| **1「两数之和」** | 遍历过的数字 | 它的下标 |
| **3「无重复字符的最长子串」** | 见过的字符 | 它上次出现的下标 |
| **560「和为 K 的子数组」**（选做） | 已经出现过的前缀和 | 它出现的次数 |

两数之和先查 `target - num`，再记录当前数字。这样 `[3, 3]`、目标 `6` 会用到两个位置。滑动窗口里，只有字符上次出现在当前窗口内时，才用它的位置更新左边界。

```python
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        need = target - num
        if need in seen:
            return [seen[need], i]
        seen[num] = i

assert two_sum([3, 3], 6) == [0, 1]
```

## 4. tuple 元组

### 4.1 创建、取值和解包

元组是有顺序、允许重复元素的固定结构。创建后，元组中每个位置所引用的对象固定下来。它适合把需要一起处理的值装在一条记录里，例如 `(row, col)` 或 `(count, num)`。

```python
point = (2, 5)
print(point[0])  # 2

row, col = point
print(row, col)  # 2 5

one = (7,)       # 单元素元组需要逗号
print(type(one).__name__)  # tuple
```

元组的两个常用方法是 `t.count(x)` 和 `t.index(x)`。整数坐标元组可以当字典键或集合元素。元组里如果放了列表，那个列表本身仍然可以修改，而且这个元组无法用作字典键。

### 4.2 堆里为什么放 (count, num)

元组按位置依次比较。`(2, 9) < (3, 1)` 是 `True`，因为先比较频率 `2` 和 `3`。第一项相同时就比较第二项，所以 `(2, 1) < (2, 9)` 也是 `True`。

```python
visited = {(0, 0), (0, 1)}
print((0, 1) in visited)  # True

count, num = (3, 7)
print(count, num)         # 3 7
```

力扣 **347「前 K 个高频元素」**用 `(count, num)` 入堆，可以让堆先比较频率。用 `(num, count)` 入堆则会优先按数字大小比较，选出来的元素可能就变了。

## 5. Counter 计数器

### 5.1 创建和查询

`Counter` 是专门用于计数的字典子类。键是元素，值是次数。可以直接传入一个可迭代对象，例如列表或字符串。

```python
from collections import Counter

counts = Counter([1, 1, 1, 2, 2, 3])
print(counts[1])               # 3
print(counts[99])              # 0
print(list(counts.items()))    # [(1, 3), (2, 2), (3, 1)]
print(counts.most_common(2))    # [(1, 3), (2, 2)]
```

普通字典缺键时，用 `d[key]` 会报错。`Counter` 用下标访问缺少的元素时返回 `0`，这次查询本身不会创建这个键。

### 5.2 常用方法

| 写法 | 作用 |
| --- | --- |
| `Counter(items)` | 统计每个元素的出现次数 |
| `counts.items()` | 遍历 `(元素, 次数)` |
| `counts.most_common(k)` | 返回出现次数最多的 `k` 个 `(元素, 次数)` |
| `counts.update(items)` | 把新的一批次数累加进去 |
| `counts.subtract(items)` | 减去另一批计数，结果可以是零或负数 |
| `counts.elements()` | 按正次数重复产生元素 |
| `counts.total()` | 求计数总和 |

```python
from collections import Counter

counts = Counter("abb")
counts.update("bc")
print(dict(counts))           # {'a': 1, 'b': 3, 'c': 1}

counts.subtract("bbbcc")
print(dict(counts))           # {'a': 1, 'b': 0, 'c': -1}
print(list(counts.elements()))  # ['a']
```

力扣 **242「有效的字母异位词」**（选做）可以比较两个字符串的 `Counter` 是否相等。力扣 **347** 可以先用 `Counter(nums)` 完成频数统计。这里 `items()` 给出的是 `(num, count)`，入堆时手动换成 `(count, num)`。

## 6. heapq 最小堆

### 6.1 堆的规则和常用操作

`heapq` 的最小堆用列表表示。每个父节点都小于或等于它的子节点，所以当前最小值总在 `heap[0]`。例如 `[1, 4, 3]` 就是一个合法的堆，列表里第 2、3 项的次序也符合堆规则。

| 写法 | 作用 | 时间复杂度 |
| --- | --- | --- |
| `heapq.heapify(a)` | 把已有列表原地建成最小堆 | `O(n)` |
| `heap[0]` | 查看堆顶 | `O(1)` |
| `heapq.heappush(heap, x)` | 放入元素并维护堆 | `O(log n)` |
| `heapq.heappop(heap)` | 取出当前最小元素并维护堆 | `O(log n)` |
| `heapq.heappushpop(heap, x)` | 放入 `x` 再取出最小值 | 最坏 `O(log n)` |
| `heapq.heapreplace(heap, x)` | 取出当前堆顶再放入 `x`，要求堆中已有元素 | `O(log n)` |

```python
import heapq

heap = [5, 2, 8]
heapq.heapify(heap)
heapq.heappush(heap, 1)
print(heap[0])              # 1，只查看
print(heapq.heappop(heap))  # 1，删除并返回
print(heapq.heappop(heap))  # 2
```

把 `[4, 1, 3, 2]` 里的数字依次放入同一个栈，再放入另一个最小堆。栈连续取出的顺序是 `2, 3, 1, 4`，最小堆连续取出的顺序是 `1, 2, 3, 4`。空堆的 `heap[0]` 和 `heappop()` 都会触发 `IndexError`。

### 6.2 力扣 347「前 K 个高频元素」

最小堆的堆顶是当前候选里频率最低的一项。每加入一个候选，如果堆的大小超过 `k`，就淘汰这个最低频的候选。遍历完之后，堆里就剩下前 `k` 个高频元素。

```python
import heapq
from collections import Counter

def top_k_frequent(nums, k):
    heap = []
    for num, count in Counter(nums).items():
        heapq.heappush(heap, (count, num))
        if len(heap) > k:
            heapq.heappop(heap)
    return [num for count, num in heap]

assert set(top_k_frequent([1, 1, 1, 2, 2, 3], 2)) == {1, 2}
assert top_k_frequent([-1, -1, 0], 1) == [-1]
```

设输入有 `n` 项，不同数字有 `m` 个。计数平均用时 `O(n)`，遍历 `m` 个计数结果时，堆最多暂存 `k + 1` 项，平均总时间是 `O(n + m log(k + 1))`，额外空间是 `O(m + k)`。

## 7. ListNode 链表节点

### 7.1 从头节点往下走

`ListNode` 是力扣提供的节点类型。`val` 保存节点的值，`next` 保存下一个节点的引用。链表的头节点通常叫 `head`。末尾节点的 `next` 是 `None`。

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

head = ListNode(1, ListNode(2, ListNode(3)))
current = head
while current is not None:
    print(current.val)  # 依次打印 1、2、3
    current = current.next
```

已知当前节点时，访问下一个节点只用 `O(1)`。想从头找到第 `i` 个节点，需要沿着 `next` 一步步走。两个节点的 `val` 可以相同，`slow is fast` 判断的是两个变量是否指向同一个节点对象。

### 7.2 力扣 206「反转链表」

`prev` 指向已经反转的部分，`current` 指向正在处理的节点。修改 `current.next` 前先保存原来的后继，用它进入下一轮。

```python
def reverse_list(head):
    prev = None
    current = head
    while current is not None:
        next_node = current.next
        current.next = prev
        prev = current
        current = next_node
    return prev
```

对于 `1 → 2 → 3 → None`，第一轮把 `1` 的 `next` 改成 `None`，第二轮让 `2` 指回 `1`，第三轮让 `3` 指回 `2`。结束时 `prev` 指向 `3`，它就是新的头节点。时间是 `O(n)`，额外空间是 `O(1)`。

### 7.3 力扣 141「环形链表」

快慢指针都从 `head` 出发。每轮慢指针走一步，快指针走两步，然后判断是否走到同一个节点。快指针能走到链尾，就说明这条链表无环。进入同一个环后，快指针每轮多走一步，因此会在有限轮内追上慢指针。

```python
def has_cycle(head):
    slow = head
    fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```

自测时试三种情况，空链表应返回 `False`，单节点指向自己应返回 `True`，两个值相同的节点连成一条无环链表应返回 `False`。时间是 `O(n)`，额外空间是 `O(1)`。
