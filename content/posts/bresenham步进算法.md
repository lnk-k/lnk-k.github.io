+++
title = 'Bresenham步进算法'
date = '2026-12-08T19:57:50+08:00'
draft = false
description = '从零推导 Bresenham 全八象限直线光栅化算法，拆解消除除法、小数与乘法的四步原理，并结合 SenseGPU-FPGA 项目的 Verilog 硬件实现（line_draw.v）讲解无乘法地址换算与 valid/ready 流控。'
tags = ['FPGA', 'Verilog', 'Bresenham', '计算机图形学', '数字系统设计']
categories = ['学习笔记']
+++

# Bresenham 步进算法

## 0. 源代码

```verilog

wire [8:0] abs_dx = (x1 >= x0) ? (x1 - x0) : (x0 - x1);
wire [7:0] abs_dy = (y1 >= y0) ? (y1 - y0) : (y0 - y1);

wire signed [10:0] dx_init  = {2'b00, abs_dx};
wire signed [10:0] dy_init  = -$signed({3'b000, abs_dy});
wire signed [1:0]  sx_init  = (x0 <= x1) ? 2'sd1 : -2'sd1;
wire signed [1:0]  sy_init  = (y0 <= y1) ? 2'sd1 : -2'sd1;
wire signed [11:0] err_init = dx_init + dy_init;

// Combinational step calculation for Bresenham iteration
wire signed [12:0] e2     = {err, 1'b0}; // 2 * err
wire               step_x = (e2 >= dy);
wire               step_y = (e2 <= dx);

wire signed [11:0] err_after_x = step_x ? (err + dy) : err;
wire signed [11:0] err_next    = step_y ? (err_after_x + dx) : err_after_x;

wire [8:0] next_x = step_x ? (sx[1] ? (pix_x - 9'd1) : (pix_x + 9'd1)) : pix_x;
wire [7:0] next_y = step_y ? (sy[1] ? (pix_y - 8'd1) : (pix_y + 8'd1)) : pix_y;

wire is_last_pixel = (pix_x == end_x) && (pix_y == end_y);

```

## 1. 代码含义

### 1.1 先记下横竖各要走几步

- dx = +|x1 - x0| (正数，代表横向总路程)
- dy = -|y1 - y0| (取负数，代表纵向总路程，方便和正的 dx 互相抵消)
- sx / sy = +1 或 -1 (决定往右/左走、往下/上走。所以正着画、反着画都行)

### 1.2 误差天平 err:

- 初始值: err = dx + dy
- 每一步先把误差乘2: e2 = 2 * err (代码里{err, 1'b0}就是左移一位)
- 问 X 该不该走: if(e2 >= dy) -> X 走一步，然后 err 加上 dy
- 问 Y 该不该走: if(e2 <= dx) -> Y 走一步，然后 err 加上 dx
- 如果两个条件同时成立 -> X 和 Y 一起走 (走对焦斜线)

---

## 2. 原理

假设我们从 (0, 0) 画到 (dx, H) (其中横向距离 $d_x > 0$,纵向距离 *H* > 0,代码里记作 $d_y = - H $):

### 2.1 消掉除法——构造纯整数偏离函数
理想数学直线方程为：
$$y = \frac{H}{dx} \cdot x$$
两边同乘 $dx$ 并移项，定义偏离度函数：
$$F(x, y) = dx \cdot y - H \cdot x$$
其几何意义：
- $F(x, y) = 0$：点 $(x, y)$ 恰好在理想直线上；
- $F(x, y) > 0$：点在理想直线的**下方**（$y$ 偏大）；
- $F(x, y) < 0$：点在理想直线的**上方**（$y$ 偏小）。
> 至此，**除法已经消除**。

### 2.2 半格中点判别——决定下一步走哪格
假设当前已画出像素 $(x, y)$，若横向走到 $x+1$，纵坐标在 $y$ 和 $y+1$ 之间二选一。  
检验两者正中间的**半格中点** $(x + 1,\ y + 0.5)$：
- 若 $F(x + 1,\ y + 0.5) \le 0$：中点在理想直线上方（或线上），说明理想直线更靠近下方的 $(x + 1,\ y + 1)$ → **Y 走一步**；
- 否则理想直线更靠近上方的 $(x + 1,\ y)$ → **Y 不动**。

### 2.3 消掉小数 `0.5`——整体乘以 2

将半格中点代入 $F$：
$$F(x + 1,\ y + 0.5) = F(x, y) + 0.5 \cdot dx - H$$
为消除 `0.5`，等式两边同乘 2：
$$2 \cdot F(x + 1,\ y + 0.5) = 2 \cdot \bigl(F(x, y) + dx - H\bigr) - dx$$
定义误差寄存器 `err`：
$$err = F(x, y) + dx + dy \quad (\text{其中 } dy = -H)$$
1. **初始值**：起点 $(0, 0)$ 处 $F(0, 0) = 0$，因此：
   $$err_0 = dx + dy$$
2. **Y 方向步进条件**：$2 \cdot F(x + 1,\ y + 0.5) \le 0$ 移项后等价于：
   $$2 \cdot err \le dx \quad \Longleftrightarrow \quad e2 \le dx$$
3. **X 方向步进条件**：对称地检验纵向半格中点 $(x + 0.5,\ y + 1)$，可得：
   $$2 \cdot err \ge dy \quad \Longleftrightarrow \quad e2 \ge dy$$
4. 若两个条件同时成立，则 X 和 Y 同时前进一步（**沿对角线步进**）。
> 至此，**小数 `0.5` 已经消除**，且 $2 \cdot err$ 在硬件中只需左移 1 位 `{err, 1'b0}`。

### 2.4 消掉乘法——递推增量更新
观察 $F(x, y) = dx \cdot y - H \cdot x$ 的线性性质：
- 当 $x$ 增加 1 时，$F$ 变化 $-H = +dy$，因此：
  $$err \leftarrow err + dy$$
- 当 $y$ 增加 1 时，$F$ 变化 $+dx$，因此：
  $$err \leftarrow err + dx$$
每拍只需在上一拍的 `err` 上加减常量 `dx` / `dy`，无需重新计算 $dx \cdot y - H \cdot x$。
> 至此，**乘法也彻底消除**。

---

## 3. 全 8 象限统一实现与 Verilog 代码对照
为使一套公式同时支持水平、垂直、任意斜率、反向端点及单点，引入方向步长 `sx / sy ∈ {+1, -1}`：
| 算法量 | 定义 | `rtl/graphics/line_draw.v` 对应代码 |
|---|---|---|
| 横向跨度 | $dx = \|x_1 - x_0\| \ge 0$ | `dx_init = {2'b00, abs_dx};` |
| 纵向负跨度 | $dy = -\|y_1 - y_0\| \le 0$ | `dy_init = -$signed({3'b000, abs_dy});` |
| 步进方向 | $sx = \text{sign}(x_1 - x_0),\ sy = \text{sign}(y_1 - y_0)$ | `sx_init = (x0 <= x1) ? 2'sd1 : -2'sd1;` |
| 初始误差 | $err_0 = dx + dy$ | `err_init = dx_init + dy_init;` |
| 2 倍误差 | $e2 = 2 \cdot err$ | `e2 = {err, 1'b0};` |
| X/Y 步进判定 | `step_x = (e2 >= dy)`, `step_y = (e2 <= dx)` | `wire step_x = (e2 >= dy); wire step_y = (e2 <= dx);` |
| 误差递推更新 | `err_next = err + (step_x ? dy : 0) + (step_y ? dx : 0)` | `err <= err_next;` |
| 结束条件 | `pix_x == end_x && pix_y == end_y` | `is_last_pixel` 成立时拉高 1 拍 `done` |
---