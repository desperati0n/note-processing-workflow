---
title: Maxwell方程与电磁波
aliases: [Maxwell's Equations, 电磁波, EM waves]
tags: [physicsII, 电磁学, 课件笔记]
source: Magnetism - maxwell equations and EM waves.pdf
created: 2026-01-04
modified: 2026-01-04
status: completed
---

# Maxwell 方程与电磁波 (Maxwell's Equations and Electromagnetic Waves)

## 目录

- [[#关键问题 (Key Questions)]]
- [[#法拉第定律的一般形式 (Generalized Faraday's Law)]]
- [[#问题解决策略 (Problem-Solving Strategy)]]
- [[#例题 Example 34.1]]
- [[#Maxwell方程组 (Maxwell's Equations)]]
- [[#波动方程的推导 (Derivation of Wave Equation)]]
- [[#电磁波的性质 (Properties of EM Waves)]]
- [[#电磁波谱 (Electromagnetic Spectrum)]]
- [[#章节总结 (Chapter Summary)]]

---

## 关键问题 (Key Questions)

本章将回答以下核心问题：

1. 如何用更一般的形式表达[[Faraday定律|法拉第定律]]？
2. 法拉第定律告诉我们关于感应电场（induced electric field）的什么信息？
3. [[Maxwell方程组]]如何描述电磁波（electromagnetic waves）？

> 💡 **背景知识**：James Clerk Maxwell (1831-1879) 是第一个真正理解光的本质的人。爱因斯坦曾评价 Maxwell 的成就是"自牛顿以来物理学经历的最深刻、最富有成效的工作"。

---

## 法拉第定律的一般形式 (Generalized Faraday's Law)

### 从 EMF 到电场环路积分

![法拉第定律示意图](images/Fig_01_Faraday定律示意图.jpg)

> 📊 **图解**：变化的磁通量穿过闭合路径，产生感应电动势。图中展示了磁场 $\vec{B}$ 穿过面积 $A$ 的情况。

变化的磁通量（magnetic flux）产生感应电动势（emf）：

$$\mathcal{E} = -\frac{d\Phi_B}{dt}$$

> 💡 **理解要点**：这个公式说明磁通量变化越快，感应电动势越大。负号表示感应电动势的方向遵循楞次定律（Lenz's law）。

**电动势的本质是什么？**

![环路积分示意图](images/Fig_02_环路积分示意图.jpg)

> 📊 **图解**：电场对带电粒子做功。沿闭合路径积分电场，得到环路积分。

电动势等于电场对单位电荷做的环路功：

$$W = \oint \vec{F} \cdot d\vec{\ell}$$

由于 $\vec{F} = q\vec{E}$，所以：

$$\mathcal{E} = \frac{W}{q} = \frac{1}{q}\oint \vec{F} \cdot d\vec{\ell} = \oint \frac{\vec{F}}{q} \cdot d\vec{\ell}$$

### 法拉第定律的一般形式

$$\boxed{\oint \vec{E} \cdot d\vec{\ell} = -\frac{d\Phi_B}{dt}}$$

这就是[[Faraday定律]]的**一般形式**，也称为**法拉第电磁感应定律的积分形式**。

![基本原理图](images/Fig_03_基本原理图.jpg)

> 📊 **图解**：法拉第定律与安培定律的对比——变化的磁场产生涡旋电场，变化的电场产生涡旋磁场。

**公式解读**：

- **物理意义**：变化的磁场会在空间中产生**涡旋电场**（非保守场）
- **各项含义**：
  - $\oint \vec{E} \cdot d\vec{\ell}$：电场沿闭合路径的环路积分（circulation integral）
  - $\Phi_B = \int \vec{B} \cdot d\vec{A}$：穿过闭合路径所围面积的磁通量
  - 负号：楞次定律，感应电场反抗磁通量变化
- **单位检验**：$[E \cdot \ell] = \frac{N}{C} \cdot m = \frac{J}{C} = V$（电压单位 ✓）

> 📝 **与 Ampère 定律的对比**：
> | 法拉第定律 | Ampère-Maxwell 定律 |
> |-----------|-------------------|
> | $\oint \vec{E} \cdot d\vec{\ell} = -\frac{d\Phi_B}{dt}$ | $\oint \vec{B} \cdot d\vec{\ell} = \mu_0 I + \mu_0\varepsilon_0\frac{d\Phi_E}{dt}$ |
> | 变化的 B 场 → 涡旋 E 场 | 电流或变化的 E 场 → 涡旋 B 场 |

---

## 问题解决策略 (Problem-Solving Strategy)

### 用法拉第定律求感应电场

**步骤总结**：

**INTERPRET and ANTICIPATE（理解与预判）**：

1. **画出场线草图** - 确定磁场方向和分布
2. **选择积分路径** - 利用对称性，选择使 $\vec{E} \cdot d\vec{\ell}$ 便于积分的路径

**SOLVE（求解）**：

3. **计算环路积分** - $\oint \vec{E} \cdot d\vec{\ell}$
4. **计算磁通量变化率** - $-\frac{d}{dt}\int \vec{B} \cdot d\vec{A}$
5. **联立求解** - 将两边相等，解出 $E$

> 💡 **技巧**：这个策略与用 Ampère 定律求磁场的方法完全类似！

---

## 例题 Example 34.1

### Example 34.1: 圆形磁场区域中的感应电场 (A Circular Region)

> **题目**：一个圆形区域内存在均匀磁场 $\vec{B}$（垂直纸面向内），磁场随时间变化，变化率为 $\frac{dB}{dt}$。求该区域内外的感应电场分布。

#### Part A: 区域内部 ($r < R$)

![Example 34.1 圆形区域示意图](images/Fig_04_Example34-1圆形区域.jpg)

> 📊 **图解**：圆形区域内均匀磁场 $\vec{B}$（垂直纸面向内）。虚线圆表示积分路径，红色箭头表示感应电场 $\vec{E}$ 沿切线方向。

**Given / 已知**：

- 均匀磁场 $\vec{B}$，垂直纸面向内
- 磁场变化率 $\frac{dB}{dt}$
- 磁场区域半径 $R$

**Find / 求解**：

- 距圆心 $r$ 处的感应电场 $E(r)$（$r < R$）

---

**Solution / 解答**：

**Step 1**: Apply Faraday's Law <!-- 应用法拉第定律 -->
$$\oint \vec{E} \cdot d\vec{\ell} = -\frac{d}{dt}\int \vec{B} \cdot d\vec{A}$$

**Step 2**: Choose circular path of radius $r$ <!-- 选择半径为r的圆形路径，利用对称性 -->
$$\int E\, d\ell = -\frac{d}{dt}\int B\, dA \cos 180°$$

<!-- 注意：磁场B垂直纸面向内，面积元dA垂直纸面向外，夹角180° -->

**Step 3**: Evaluate integrals <!-- 由对称性，E沿圆周恒定；B在积分区域内均匀 -->
$$E \oint d\ell = +\frac{d}{dt}B \int dA$$

**Step 4**: Substitute path length and area <!-- 代入周长2πr和面积πr² -->
$$E(2\pi r) = \pi r^2 \frac{dB}{dt}$$

**Step 5**: Solve for E <!-- 解出E -->
$$\boxed{E = \frac{r}{2}\frac{dB}{dt}}$$

**Answer / 答案**：
$$E = \frac{r}{2}\frac{dB}{dt} \quad (r < R)$$

---

> 💡 **解题要点**：
>
> - 电场 $E$ 与半径 $r$ 成正比——离圆心越远，感应电场越强
> - 电场方向沿圆周切线方向（形成涡旋）
> - 这个结论在匀强磁场区域内部成立

---

#### Part B: 区域外部 ($r > R$)

![螺线管外部感应电场](images/Fig_05_螺线管外部场.jpg)

> 📊 **图解**：当积分路径在磁场区域外部（$r > R$）时，磁通量只穿过内部圆形区域。

**Solution / 解答**：

**Step 1**: Apply Faraday's Law (same as before) <!-- 同样应用法拉第定律 -->
$$\oint \vec{E} \cdot d\vec{\ell} = -\frac{d}{dt}\int \vec{B} \cdot d\vec{A}$$

**Step 2**: Choose circular path of radius $r > R$ <!-- 选择半径r>R的圆，但磁场只在R范围内 -->
$$\oint E\, d\ell = -\frac{d}{dt}\int B\, dA \cos 180°$$

**Step 3**: Key difference: flux only through inner circle <!-- 关键：磁通量只穿过半径R的圆 -->
$$E \oint d\ell = \frac{d}{dt}B \int dA$$

**Step 4**: Substitute: path = $2\pi r$, but area = $\pi R^2$ <!-- 周长是2πr，但面积只有πR² -->
$$E(2\pi r) = (\pi R^2)\frac{dB}{dt}$$

**Step 5**: Solve for E <!-- 解出E -->
$$\boxed{E = \frac{R^2}{2r}\frac{dB}{dt}}$$

**Answer / 答案**：
$$E = \frac{R^2}{2r}\frac{dB}{dt} \quad (r > R)$$

---

> 💡 **解题要点**：
>
> - 电场 $E$ 与半径 $r$ 成反比——离磁场区域越远，感应电场越弱
> - 在边界 $r = R$ 处，两个公式给出相同结果：$E = \frac{R}{2}\frac{dB}{dt}$
>
> ⚠️ **常见错误**：
>
> - 计算外部电场时，误用 $\pi r^2$ 作为磁通量面积——实际上磁场只在半径 $R$ 内！

---

### 螺线管例题 (Solenoid Problem)

> **题目**：一个单位长度匝数为 $n$、半径为 $a$ 的螺线管，通过电流 $I(t) = Ct$（$C$ 为常数）。求：
> (a) 螺线管内磁场表达式及紧靠内壁处的感应电场
> (b) 若 $n = 1000 \text{ m}^{-1}$，$a = 1.5 \text{ cm}$，$\frac{dI}{dt} = 0.50 \text{ A/s}$，求感应电场数值

---

**Solution / 解答**：

**(a) Derive expressions: <!-- 推导表达式 -->**

**Step 1**: Find magnetic field inside solenoid <!-- 螺线管内部磁场公式 -->
$$B = \mu_0 n I = \boxed{\mu_0 n C t}$$

**Step 2**: Apply Faraday's Law at radius $a$ <!-- 在半径a处应用法拉第定律 -->
$$\oint \vec{E} \cdot d\vec{\ell} = -\frac{d\Phi_B}{dt}$$

**Step 3**: Evaluate both sides <!-- 分别计算两边 -->
$$E \cdot (2\pi a) = -\frac{d}{dt}(BA) = -\frac{d}{dt}(\mu_0 n C t \cdot \pi a^2)$$

**Step 4**: Differentiate and solve <!-- 求导并解出E -->
$$E \cdot (2\pi a) = -\mu_0 n C \pi a^2$$

$$\boxed{|E| = \frac{1}{2}\mu_0 n C a}$$

---

**(b) Calculate numerical value: <!-- 代入数值计算 -->**

$$E = \frac{1}{2}(4\pi \times 10^{-7} \frac{\text{N}}{\text{A}^2})(1000 \text{ m}^{-1})(0.50 \frac{\text{A}}{\text{s}})(0.015 \text{ m})$$

$$\boxed{E = 4.7 \times 10^{-6} \text{ N/C}}$$

---

> 💡 **物理意义**：感应电场量级很小（约 $5 \mu\text{N/C}$），这说明电磁感应效应通常需要快速变化的磁场才能产生明显的感应电场。

---

## Maxwell 方程组 (Maxwell's Equations)

### 电磁学的五个基本方程

[[Maxwell方程组]]是描述电磁现象的完整理论基础，包含四个场方程和一个力方程：

#### 1. Gauss 电定律 (Gauss's Law for Electricity)

$$\boxed{\Phi_E = \oint \vec{E} \cdot d\vec{A} = \frac{q_{in}}{\varepsilon_0}}$$

> 💡 **物理意义**：电荷是电场的源头（电场线从正电荷发出，终止于负电荷）
>
> - 描述**发散型**场
> - 电通量正比于包围的电荷量

#### 2. Gauss 磁定律 (Gauss's Law for Magnetism)

$$\boxed{\Phi_B = \oint \vec{B} \cdot d\vec{A} = 0}$$

> 💡 **物理意义**：不存在磁单极子（磁场线总是闭合的）
>
> - 描述**发散型**场
> - 磁通量对任何闭合面总为零

#### 3. Faraday 定律 (Faraday's Law)

$$\boxed{\oint \vec{E} \cdot d\vec{\ell} = -\frac{d\Phi_B}{dt}}$$

> 💡 **物理意义**：变化的磁场产生涡旋电场
>
> - 描述**旋转型**场
> - 电磁感应的数学表达

#### 4. Ampère-Maxwell 定律 (Ampère-Maxwell Law)

$$\boxed{\oint \vec{B} \cdot d\vec{\ell} = \mu_0 I_{thru} + \mu_0\varepsilon_0\frac{d\Phi_E}{dt}}$$

> 💡 **物理意义**：电流和变化的电场都能产生涡旋磁场
>
> - 描述**旋转型**场
> - $\mu_0\varepsilon_0\frac{d\Phi_E}{dt}$ 称为[[位移电流]]（displacement current）

#### 5. Lorentz 力公式 (Lorentz Force)

$$\boxed{\vec{F}_L = q(\vec{E} + \vec{v} \times \vec{B})}$$

> 💡 **物理意义**：电荷在电磁场中受到的力
>
> - 描述**场与电荷的相互作用**
> - 电场力 + 磁场力

---

### 📝 Maxwell 方程组的对称美

| 特征             | 电场方程                                                        | 磁场方程                                                                                       |
| ---------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **发散**（源）   | $\nabla \cdot \vec{E} = \frac{\rho}{\varepsilon_0}$（有电荷源） | $\nabla \cdot \vec{B} = 0$（无磁单极）                                                         |
| **旋度**（涡旋） | $\nabla \times \vec{E} = -\frac{\partial \vec{B}}{\partial t}$  | $\nabla \times \vec{B} = \mu_0\vec{J} + \mu_0\varepsilon_0\frac{\partial \vec{E}}{\partial t}$ |

---

## 波动方程的推导 (Derivation of Wave Equation)

### 从 Maxwell 方程到电磁波

这是物理学中最美妙的推导之一：Maxwell 方程组预言了[[电磁波]]的存在！

#### Part 1: 从 Faraday 定律

![波动方程推导 Part 1](images/Fig_06_波动方程推导1.jpg)

> 📊 **图解**：对一个微小矩形环路应用法拉第定律，电场沿 $y$ 方向，环路在 $xy$ 平面。

考虑沿 $x$ 方向传播、$E$ 场沿 $y$ 方向的平面波：

对一个微小矩形环路应用法拉第定律：

$$\frac{\partial E}{\partial x} = -\frac{\partial B}{\partial t} \quad \text{...(1)}$$

#### Part 2: 从 Ampère-Maxwell 定律

![波动方程推导 Part 2](images/Fig_07_波动方程推导2.jpg)

> 📊 **图解**：对另一个垂直的微小矩形环路应用 Ampère-Maxwell 定律，磁场沿 $z$ 方向。

对另一个垂直的微小矩形环路应用 Ampère-Maxwell 定律（无传导电流）：

$$\frac{\partial B}{\partial x} = -\mu_0\varepsilon_0\frac{\partial E}{\partial t} \quad \text{...(2)}$$

#### Part 3: 组合得到波动方程

将式(1)对 $x$ 求偏导：
$$\frac{\partial^2 E}{\partial x^2} = -\frac{\partial}{\partial x}\frac{\partial B}{\partial t}$$

将式(2)对 $t$ 求偏导：
$$-\frac{\partial}{\partial t}\frac{\partial B}{\partial x} = \mu_0\varepsilon_0\frac{\partial^2 E}{\partial t^2}$$

由于混合偏导可交换顺序，两式结合得：

$$\boxed{\frac{\partial^2 E}{\partial x^2} = \mu_0\varepsilon_0\frac{\partial^2 E}{\partial t^2}}$$

这就是**电场的波动方程**！

同理可得磁场的波动方程：
$$\frac{\partial^2 B}{\partial x^2} = \mu_0\varepsilon_0\frac{\partial^2 B}{\partial t^2}$$

> 💡 **重大意义**：
>
> - Maxwell 通过纯数学推导预言了电磁波的存在
> - 这是理论物理预言实验现象的经典范例
> - Hertz 后来通过实验证实了这一预言

---

## 电磁波的性质 (Properties of EM Waves)

### 电磁波的速度

将电磁波的波动方程：
$$\frac{\partial^2 E}{\partial x^2} = \mu_0\varepsilon_0\frac{\partial^2 E}{\partial t^2}$$

与标准波动方程对比：
$$\frac{\partial^2 y}{\partial x^2} = \frac{1}{v^2}\frac{\partial^2 y}{\partial t^2}$$

可得：$\frac{1}{v^2} = \mu_0\varepsilon_0$

因此电磁波速度：
$$\boxed{c = \frac{1}{\sqrt{\mu_0\varepsilon_0}}}$$

**数值计算**：
$$c = \frac{1}{\sqrt{(4\pi \times 10^{-7} \frac{\text{Tm}}{\text{A}})(8.854 \times 10^{-12} \frac{\text{C}^2}{\text{Nm}^2})}} = 2.998 \times 10^8 \text{ m/s}$$

> 💡 **这正是光速！** Maxwell 因此断言：**光是一种电磁波**。这是物理学史上最伟大的统一之一。

---

### E 和 B 的关系

![E和B场关系图](images/Fig_08_EB关系图.jpg)

> 📊 **图解**：电磁波中电场 $\vec{E}$ 和磁场 $\vec{B}$ 相互垂直，且都垂直于传播方向。两者同相位振动。

电磁波中电场和磁场的表达式：
$$E(x,t) = E_{max}\sin(kx - \omega t)$$
$$B(x,t) = B_{max}\sin(kx - \omega t)$$

由法拉第定律推导可得：
$$\frac{E_{max}}{B_{max}} = \frac{\omega}{k} = c$$

即：
$$\boxed{\frac{E}{B} = c}$$

> 💡 **理解要点**：
>
> - E 场和 B 场**同相位**（同时为零，同时最大）
> - E 场和 B 场**相互垂直**，且都垂直于传播方向
> - 振幅比为光速

---

### 为什么 E 和 B 必须垂直？

![平面波示意图](images/Fig_09_平面波示意图.jpg)

> 📊 **图解**：平面电磁波中，$\vec{E}$、$\vec{B}$ 和传播方向 $\vec{k}$ 三者相互垂直，形成右手系。

这是 Maxwell 方程的必然结果：

- $\vec{E}$ 的变化产生 $\vec{B}$（通过 Ampère-Maxwell 定律）
- $\vec{B}$ 的变化产生 $\vec{E}$（通过 Faraday 定律）
- 数学上，两个旋度方程要求 $\vec{E}$、$\vec{B}$ 和传播方向 $\vec{k}$ 三者相互垂直

**概念题**：纯电场能否在真空中以波的形式传播？

**Answer / 答案**：No. The changing electric field according to the modified version of Ampère's law would necessarily induce a changing magnetic field.

<!-- 不能。根据Ampère-Maxwell定律，变化的电场必然会感应出变化的磁场，所以不可能只有电场的波。 -->

---

### Poynting 矢量

![位移电流与Poynting矢量](images/Fig_10_位移电流示意图.jpg)

> 📊 **图解**：变化的电场产生位移电流，进而产生磁场。

![线偏振波](images/Fig_11_线偏振波.jpg)

> 📊 **图解**：线偏振电磁波，电场沿 $y$ 方向振动，磁场沿 $z$ 方向振动。

[[Poynting矢量]]描述电磁波携带的能量流密度：

$$\boxed{\vec{S} = \frac{1}{\mu_0}\vec{E} \times \vec{B}}$$

![Poynting矢量](images/Fig_12_Poynting矢量.jpg)

> 📊 **图解**：Poynting 矢量 $\vec{S}$ 的方向是能量传播方向（波的传播方向），大小是功率密度。

对于平面波：
$$\vec{S} = \frac{1}{\mu_0}E_{max}B_{max}\sin^2(kx - \omega t)\hat{i}$$

**公式解读**：

- **物理意义**：单位时间通过单位面积的电磁能量
- **单位**：W/m²
- **方向**：$\vec{E} \times \vec{B}$ 方向，即波的传播方向

**实例**：距离灯泡 1 m 处，电场强度约 $E_{rms} \approx 100 \text{ N/C}$

---

### Hertz 的实验验证

![Hertz实验装置](images/Fig_14_Hertz实验.jpg)

> 📊 **图解**：Hertz 用 LC 振荡电路产生电磁波，通过驻波测量波长，验证了电磁波速度等于光速。

Heinrich Hertz (1857-1894) 通过实验证实了 Maxwell 的预言：

1. 用 LC 振荡电路产生电磁波
2. 频率由 $\omega = \frac{1}{\sqrt{LC}}$ 决定
3. 用驻波测量波长 $\lambda$
4. 由 $c = \lambda f$ 计算波速

实验结果与光速完美吻合，证实了电磁波的存在！

---

## 电磁波谱 (Electromagnetic Spectrum)

[[电磁波谱]]按频率/波长划分为不同波段：

$$c = \lambda f$$

![电磁波谱](images/Fig_13_电磁波谱.jpg)

> 📊 **图解**：完整的电磁波谱，从长波长的射电波到短波长的 γ 射线。可见光只占很小一部分。

### 各波段特征

| 波段                     | 波长范围               | 频率范围               | 应用              |
| ------------------------ | ---------------------- | ---------------------- | ----------------- |
| **Radio waves** 射电波   | $\lambda > 1$ cm       | $f < 10^{11}$ Hz       | 广播、通信        |
| **Microwaves** 微波      | 0.1 mm - 1 m           | $10^9 - 10^{13}$ Hz    | 微波炉、雷达、CMB |
| **Infrared** 红外线      | 1 μm - 0.1 mm          | $10^{12} - 10^{14}$ Hz | 热成像、遥控器    |
| **Visible light** 可见光 | 400 - 700 nm           | $10^{14} - 10^{15}$ Hz | 人眼可见          |
| **Ultraviolet** 紫外线   | 10 - 400 nm            | $10^{15} - 10^{18}$ Hz | 杀菌、荧光        |
| **X-rays** X 射线        | $10^{-12} - 10^{-9}$ m | $10^{17} - 10^{20}$ Hz | 医学成像          |
| **Gamma rays** γ 射线    | $< 10^{-10}$ m         | $> 10^{19}$ Hz         | 核物理、宇宙射线  |

> 💡 **记忆技巧**：按波长从长到短 —— R-M-I-V-U-X-G（Radio, Microwave, Infrared, Visible, UV, X-ray, Gamma）

---

## 章节总结 (Chapter Summary)

### 1. 法拉第定律的一般形式

$$\oint \vec{E} \cdot d\vec{\ell} = -\frac{d\Phi_B}{dt} = -\frac{d}{dt}\int \vec{B} \cdot d\vec{A}$$

感应电场是**非保守场**，因此 $\mathcal{E} = \oint \vec{E} \cdot d\vec{\ell} \neq 0$

### 2. Maxwell 方程组

| 方程                | 公式                                                                               |
| ------------------- | ---------------------------------------------------------------------------------- |
| Gauss 电定律        | $\oint \vec{E} \cdot d\vec{A} = \frac{q_{in}}{\varepsilon_0}$                      |
| Gauss 磁定律        | $\oint \vec{B} \cdot d\vec{A} = 0$                                                 |
| Faraday 定律        | $\oint \vec{E} \cdot d\vec{\ell} = -\frac{d\Phi_B}{dt}$                            |
| Ampère-Maxwell 定律 | $\oint \vec{B} \cdot d\vec{\ell} = \mu_0 I + \mu_0\varepsilon_0\frac{d\Phi_E}{dt}$ |

### 3. Lorentz 力

$$\vec{F}_L = q(\vec{E} + \vec{v} \times \vec{B})$$

### 4. 电磁波

波动方程：
$$\frac{\partial^2 E}{\partial x^2} = \mu_0\varepsilon_0\frac{\partial^2 E}{\partial t^2}$$
$$\frac{\partial^2 B}{\partial x^2} = \mu_0\varepsilon_0\frac{\partial^2 B}{\partial t^2}$$

波速：$c = \frac{1}{\sqrt{\mu_0\varepsilon_0}} = 3 \times 10^8$ m/s

---

> 📝 **学习建议**：
>
> 1. 熟练掌握 Maxwell 方程组的四个公式及其物理意义
> 2. 理解波动方程推导的逻辑链条
> 3. 牢记电磁波速度公式 $c = \frac{1}{\sqrt{\mu_0\varepsilon_0}}$
> 4. 会用法拉第定律求解感应电场问题
