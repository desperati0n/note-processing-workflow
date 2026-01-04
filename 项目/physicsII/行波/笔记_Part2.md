---
title: 行波 (Part 2)
aliases: [Traveling Waves Part 2, 波动能量, 多普勒效应]
tags: [physicsII, 波动学, 课件笔记]
source: BSC107 -11- Waves - Traveling waves.pdf
created: 2026-01-04
modified: 2026-01-04
status: completed
---

# 行波 Part 2: 能量、强度与波动现象 (Traveling Waves: Energy and Phenomena)

## 目录

- [[#波的功率 (Power in Waves)]]
- [[#声波强度 (Sound Intensity)]]
- [[#例题 Example 17.6]]
- [[#折射 (Refraction)]]
- [[#衍射 (Diffraction)]]
- [[#多普勒效应 (Doppler Effect)]]
- [[#激波 (Shock Waves)]]

---

## 波的功率 (Power in Waves)

![波的能量](images/Fig_11_波的能量.jpg)

**平均功率**：
$$\boxed{P_{av} = \frac{1}{2}\mu y_{max}^2 \omega^2 v_x}$$

> 💡 **理解要点**：
>
> - 功率 ∝ 振幅平方 ($y_{max}^2$)
> - 功率 ∝ 频率平方 ($\omega^2$)
> - 功率 ∝ 波速 ($v_x$)

---

## 声波强度 (Sound Intensity)

**强度**定义为单位面积的功率：
$$\boxed{I \equiv \frac{P_{av}}{A} = \frac{1}{2}\rho S_{max}^2 \omega^2 v_s}$$

### 球面波的强度

![球面波强度](images/Fig_12_球面波强度.jpg)

$$\boxed{I = \frac{P_{av}}{4\pi r^2}}$$

**强度与距离的关系**：$I \propto \frac{1}{r^2}$

### 声级（分贝）

$$\boxed{\beta = 10\log_{10}\left(\frac{I}{I_0}\right) \text{ dB}}$$

其中 $I_0 = 10^{-12}$ W/m²

![声级分贝表](images/Fig_13_声级分贝表.jpg)

---

## 例题 Example 17.6

### Ultrasound to the Rescue（超声碎石）

![超声碎石机](images/Fig_14_超声碎石机.jpg)

> **题目**：超声碎石机参数：发射面积 $1.9 \times 10^{-4}$ m²，强度 $6.5 \times 10^8$ W/m²，2000 个脉冲，每个 $5.2 \times 10^{-6}$ s。目标结石直径 15.5 mm，距离 10 cm。

**Solution**：

**(a) Emitted power:**
$$P_{av,total} = I \cdot A = (6.5 \times 10^8)(1.9 \times 10^{-4}) = \boxed{1.2 \times 10^5 \text{ W}}$$

**(b) Intensity at stone:**
$$I = \frac{P_{av}}{4\pi r^2} = \frac{1.2 \times 10^5}{4\pi (0.10)^2} = \boxed{9.5 \times 10^5 \text{ W/m}^2}$$

**(c) Power to stone:**
$$P_{av} = I \cdot \frac{\pi d^2}{4} = \boxed{1.8 \times 10^2 \text{ W}}$$

**(d) Total energy:**
$$E_{total} = 2000 \times P_{av} \times \Delta t = \boxed{1.9 \text{ J}}$$

---

## 折射 (Refraction)

![折射现象](images/Fig_15_折射现象.jpg)

![折射推导](images/Fig_16_折射推导.jpg)

**Snell 定律**：
$$\boxed{\frac{\sin\theta_1}{\sin\theta_2} = \frac{v_1}{v_2}}$$

---

## 衍射 (Diffraction)

![衍射现象](images/Fig_17_衍射现象.jpg)

**衍射**：波绕过障碍物或通过孔洞后发生弯曲的现象。

---

## 多普勒效应 (Doppler Effect)

### 观察者运动

![多普勒效应-观察者](images/Fig_18_多普勒效应观察者.jpg)

### 波源运动

![多普勒效应-波源](images/Fig_19_多普勒效应波源.jpg)

### 多普勒频移公式

$$\boxed{f_{obs} = \left(\frac{v_s \pm v_{obs}}{v_s \mp v_{source}}\right)f}$$

**符号规则**：

- 分子：观察者向波源 → **+**，远离 → **-**
- 分母：波源向观察者 → **-**，远离 → **+**

> 💡 相互接近 → 频率升高；相互远离 → 频率降低

---

## 激波 (Shock Waves)

![激波马赫锥](images/Fig_20_激波马赫锥.jpg)

当 $v_{source} > v_s$ 时形成激波。

**马赫数**：
$$\boxed{M \equiv \frac{v_{source}}{v_s} = \frac{1}{\sin\varphi}}$$

- $M < 1$：亚音速
- $M = 1$：音速
- $M > 1$：超音速

---

## Part 2 总结

### 核心公式

| 公式                                                    | 含义         |
| ------------------------------------------------------- | ------------ |
| $P_{av} = \frac{1}{2}\mu \omega^2 y_{max}^2 v_x$        | 波的功率     |
| $I = \frac{P_{av}}{4\pi r^2}$                           | 球面波强度   |
| $\beta = 10\log_{10}(I/I_0)$                            | 声级（分贝） |
| $\sin\theta_2 = \frac{v_2}{v_1}\sin\theta_1$            | Snell 定律   |
| $f_{obs} = \frac{v_s \pm v_{obs}}{v_s \mp v_{source}}f$ | 多普勒频移   |
| $M = \frac{v_{source}}{v_s}$                            | 马赫数       |
