---
title: 行波 (Part 1)
aliases: [Traveling Waves, 波动, Waves]
tags: [physicsII, 波动学, 课件笔记]
source: BSC107 -11- Waves - Traveling waves.pdf
created: 2026-01-04
modified: 2026-01-04
status: completed
---

# 行波 Part 1: 基础概念与波函数 (Traveling Waves: Fundamentals)

## 目录

- [[#关键问题 (Key Questions)]]
- [[#机械波的定义 (Mechanical Waves)]]
- [[#波的类型 (Types of Waves)]]
- [[#波函数 (Wave Function)]]
- [[#简谐波 (Harmonic Waves)]]
- [[#波速 (Wave Speed)]]
- [[#例题 Example 17.3]]

---

## 关键问题 (Key Questions)

本章将回答以下核心问题：

1. 如何用数学方法描述行波的运动学（kinematics）？
2. 行波传递或携带什么？

---

## 机械波的定义 (Mechanical Waves)

### 什么是机械波？

**机械波**（mechanical wave）是在介质中传播的扰动（disturbance）。

> 💡 **理解要点**：
>
> - 波传递的是**能量和信息**，而不是介质本身
> - 介质的质点只在平衡位置附近振动
> - 波需要介质才能传播（与电磁波不同）

---

## 波的类型 (Types of Waves)

机械波可以分为两大类：

### 1. 纵波 (Longitudinal Wave)

![纵波示意图](images/Fig_01_纵波示意图.jpg)

> 📊 **图解**：纵波中，介质质点的振动方向**平行于**波的传播方向。

**特点**：

- 质点振动方向 ∥ 波传播方向
- 形成疏密相间的区域
- 典型例子：**声波**

### 2. 横波 (Transverse Wave)

![横波示意图](images/Fig_02_横波示意图.jpg)

> 📊 **图解**：横波中，介质质点的振动方向**垂直于**波的传播方向。

**特点**：

- 质点振动方向 ⊥ 波传播方向
- 形成波峰和波谷
- 典型例子：**绳波、水波**

---

## 波函数 (Wave Function)

### 波脉冲的数学描述

考虑一个沿 $x$ 方向传播的波脉冲：

![波脉冲 t=0](images/Fig_03_波脉冲t0.jpg)

**在 $t = 0$ 时**：
$$y(x) = \frac{1}{x^2 + 1}$$

![波脉冲 t=1s](images/Fig_04_波脉冲t1.jpg)

**在 $t = 1$ s 时**（假设波速 $v_x = 2$ m/s）：
$$y(x) = \frac{1}{(x - 2)^2 + 1}$$

### 一般波函数形式

对于向右传播的波：
$$\boxed{y(x, t) = f(x - v_x t)}$$

对于向左传播的波：
$$\boxed{y(x, t) = f(x + v_x t)}$$

> 💡 **理解要点**：
>
> - 波函数是 $x$ 和 $t$ 的二元函数
> - $(x - v_x t)$ 表示波形向右平移
> - $(x + v_x t)$ 表示波形向左平移

---

## 简谐波 (Harmonic Waves)

### 周期波与简谐波

![简谐波](images/Fig_05_简谐波.jpg)

**简谐波**（harmonic wave）：波形为正弦或余弦函数的周期波

### 简谐波的物理图像

![横波中的振子运动](images/Fig_06_横波振子运动.jpg)

> 📊 **图解**：横波由介质中的许多振子组成，每个振子做简谐运动（SHM）。

### 简谐波的波函数

![波函数图解](images/Fig_07_波函数图解.jpg)

$$\boxed{y(x, t) = y_{max} \sin(kx - \omega t)}$$

**参数含义**：

| 符号      | 名称   | 定义                               | 单位  |
| --------- | ------ | ---------------------------------- | ----- |
| $y_{max}$ | 振幅   | 最大位移                           | m     |
| $k$       | 波数   | $k = \frac{2\pi}{\lambda}$         | rad/m |
| $\omega$  | 角频率 | $\omega = \frac{2\pi}{T} = 2\pi f$ | rad/s |
| $\lambda$ | 波长   | 空间重复距离                       | m     |
| $T$       | 周期   | 时间重复间隔                       | s     |
| $f$       | 频率   | $f = \frac{1}{T}$                  | Hz    |

---

## 波速 (Wave Speed)

### 从波函数推导波速

$$v_x = \frac{dx}{dt} = \frac{\omega}{k}$$

**用波长和频率表示**：
$$\boxed{v_x = \frac{\omega}{k} = \lambda f}$$

> 💡 **重要公式**：$v = \lambda f$

### 绳波的波速

![波速推导](images/Fig_09_波速推导2.jpg)

**对于绳波**：
$$\boxed{v_x = \sqrt{\frac{F_T}{\mu}}}$$

其中：

- $F_T$：绳的张力（tension）
- $\mu$：线密度（linear mass density）

---

## 例题 Example 17.3

### Example 17.3: Piano String Factory（钢琴弦工厂）

![钢琴弦例题](images/Fig_10_钢琴弦例题.jpg)

> **题目**：某钢琴弦的参数如下：
>
> - 直径 $d = 4.8$ mm
> - 线密度 $\mu = 64.9$ g/m
> - 波速 $v_x = 129$ m/s
>
> 求：(a) 弦的张力；(b) 弦中的应力

---

**Solution / 解答**：

**(a) Find tension:** <!-- 求张力 -->

$$v_x = \sqrt{\frac{F_T}{\mu}}$$

$$F_T = v_x^2 \mu = (129 \text{ m/s})^2 (64.9 \times 10^{-3} \text{ kg/m})$$

$$\boxed{F_T = 1.08 \times 10^3 \text{ N}}$$

**(b) Calculate stress:** <!-- 计算应力 -->

$$\sigma = \frac{F_T}{\pi r^2} = \frac{1.08 \times 10^3 \text{ N}}{\pi (2.4 \times 10^{-3} \text{ m})^2}$$

$$\boxed{\sigma = 6.0 \times 10^7 \text{ N/m}^2}$$

Compare to tensile strength of steel ($3.8 \times 10^8$ N/m²): 应力小于抗拉强度，弦不会断。

---

## Part 1 总结

### 核心公式

| 公式                           | 含义                |
| ------------------------------ | ------------------- |
| $v = \lambda f$                | 波速 = 波长 × 频率  |
| $v_x = \frac{\omega}{k}$       | 波速（角频率/波数） |
| $v_x = \sqrt{\frac{F_T}{\mu}}$ | 绳波速度            |
| $k = \frac{2\pi}{\lambda}$     | 波数                |
| $\omega = 2\pi f$              | 角频率              |
