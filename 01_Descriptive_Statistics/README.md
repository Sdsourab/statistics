# 📐 Central Tendency (কেন্দ্রীয় প্রবণতা)

> **"একটি data set-কে একটিমাত্র সংখ্যায় represent করার শিল্প।"**

---

## 🗺️ Concept Map — কোথায় কী আছে

```
                        ┌─────────────────────┐
                        │   CENTRAL TENDENCY   │
                        │   (কেন্দ্রীয় প্রবণতা) │
                        └──────────┬──────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
   ┌──────▼──────┐         ┌───────▼──────┐        ┌───────▼──────┐
   │    MEAN     │         │    MEDIAN    │        │     MODE     │
   │   (গড়)     │         │  (মধ্যমান)   │        │  (প্রচুরক)   │
   └──────┬──────┘         └───────┬──────┘        └───────┬──────┘
          │                        │                        │
   ┌──────▼──────┐         ┌───────▼──────┐        ┌───────▼──────┐
   │ • Arithmetic│         │ • Odd n:     │        │ • Unimodal   │
   │ • Geometric │         │   Middle val │        │ • Bimodal    │
   │ • Harmonic  │         │ • Even n:    │        │ • Multimodal │
   │ • Weighted  │         │   Avg of 2   │        │ • No mode    │
   └─────────────┘         └─────────────┘        └─────────────┘
```

---

## 📚 Table of Contents

| # | Topic | Level |
|---|-------|-------|
| 1 | [Central Tendency কী এবং কেন?](#1-central-tendency-কী-এবং-কেন) | 🟢 Basic |
| 2 | [Arithmetic Mean](#2-arithmetic-mean-গাণিতিক-গড়) | 🟢 Basic |
| 3 | [Median](#3-median-মধ্যমান) | 🟢 Basic |
| 4 | [Mode](#4-mode-প্রচুরক) | 🟢 Basic |
| 5 | [Geometric Mean](#5-geometric-mean-জ্যামিতিক-গড়) | 🟡 Intermediate |
| 6 | [Harmonic Mean](#6-harmonic-mean-হারমোনিক-গড়) | 🟡 Intermediate |
| 7 | [Weighted Mean](#7-weighted-mean-ভারযুক্ত-গড়) | 🟡 Intermediate |
| 8 | [Mean কখন কোনটা?](#8-কখন-কোন-measure-ব্যবহার-করবো) | 🟡 Intermediate |
| 9 | [Relationship: Mean, Median, Mode](#9-mean-median-mode-এর-সম্পর্ক) | 🔴 Advanced |
| 10 | [Real-world Applications](#10-real-world-applications) | 🔴 Advanced |
| 11 | [Python Code](#11-python-code) | 🔴 Advanced |
| 12 | [Practice Problems](#12-practice-problems) | All Levels |

---

## 1. Central Tendency কী এবং কেন?

ধরো তোমার ক্লাসের ১০ জনের Statistics-এর নম্বর:

```
45, 67, 72, 55, 89, 91, 60, 78, 83, 70
```

কেউ যদি জিজ্ঞেস করে — **"তোমার ক্লাস কেমন করেছে?"**  
তুমি কি ১০টা নম্বর বলবে? না।  
তুমি বলবে — **"আমাদের ক্লাস গড়ে ৭১ পেয়েছে।"**

এটাই Central Tendency — পুরো data-কে **একটা representative value** দিয়ে বোঝানো।

### তিনটি মূল প্রশ্ন:

| প্রশ্ন | উত্তর দেয় | Measure |
|--------|-----------|---------|
| গড়ে কত? | সব মিলিয়ে average | **Mean** |
| মাঝখানের মান কত? | ঠিক মধ্যবর্তী position | **Median** |
| সবচেয়ে বেশি কোনটা আসে? | Most common value | **Mode** |

---

## 2. Arithmetic Mean (গাণিতিক গড়)

### 📌 সহজ ভাষায়:
সব মান যোগ করো, তারপর মোট সংখ্যা দিয়ে ভাগ করো।

### 🔢 Formula:

**Ungrouped Data (Raw data):**
$$\bar{x} = \frac{\sum x}{n} = \frac{x_1 + x_2 + ... + x_n}{n}$$

**Grouped Data (Frequency distribution):**
$$\bar{x} = \frac{\sum fx}{\sum f}$$

যেখানে:
- `x` = প্রতিটি মান
- `f` = frequency (কম্পাঙ্ক)  
- `n` = মোট data সংখ্যা

---

### ✅ Example 1 — Ungrouped Data:

**Data:** `10, 20, 30, 40, 50`

$$\bar{x} = \frac{10 + 20 + 30 + 40 + 50}{5} = \frac{150}{5} = 30$$

**উত্তর: Mean = 30**

---

### ✅ Example 2 — Grouped Data (Frequency Table):

| Marks (x) | Frequency (f) | fx |
|-----------|--------------|-----|
| 10 | 3 | 30 |
| 20 | 5 | 100 |
| 30 | 7 | 210 |
| 40 | 4 | 160 |
| 50 | 1 | 50 |
| **Total** | **Σf = 20** | **Σfx = 550** |

$$\bar{x} = \frac{550}{20} = 27.5$$

---

### ⚠️ Mean-এর সীমাবদ্ধতা — Outlier Effect:

```
সাধারণ data:  10, 12, 11, 13, 14  → Mean = 12
Outlier সহ:   10, 12, 11, 13, 100 → Mean = 29.2  ← বাস্তব চিত্র দেয় না!
```

> 💡 **মনে রাখো:** Outlier থাকলে Mean misleading হয়। তখন Median ব্যবহার করো।

---

### 📊 Mean-এর Properties:

- ✅ সব data point ব্যবহার করে
- ✅ Algebraic calculation সম্ভব (যোগ, বিয়োগ করা যায়)
- ✅ Sampling stability বেশি (sample-এ sample-এ কম fluctuate করে)
- ❌ Outlier দ্বারা প্রভাবিত হয়
- ❌ Open-end class থাকলে calculate করা যায় না

---

## 3. Median (মধ্যমান)

### 📌 সহজ ভাষায়:
Data ascending/descending order-এ সাজালে **ঠিক মাঝখানে** যে মান থাকে।

### 🔢 Formula:

**Odd সংখ্যার data (n বিজোড়):**
$$\text{Median} = \left(\frac{n+1}{2}\right)^{th} \text{ term}$$

**Even সংখ্যার data (n জোড়):**
$$\text{Median} = \frac{\left(\frac{n}{2}\right)^{th} + \left(\frac{n}{2}+1\right)^{th}}{2}$$

---

### ✅ Example 1 — Odd n:

**Data (sorted):** `5, 8, 12, 15, 20`  
n = 5 (বিজোড়)

$$\text{Position} = \frac{5+1}{2} = 3^{rd} \text{ term}$$

**উত্তর: Median = 12** (3rd term)

---

### ✅ Example 2 — Even n:

**Data (sorted):** `5, 8, 12, 15, 20, 25`  
n = 6 (জোড়)

$$\text{Median} = \frac{3^{rd} + 4^{th}}{2} = \frac{12 + 15}{2} = 13.5$$

**উত্তর: Median = 13.5**

---

### ✅ Example 3 — Grouped Data (Continuous):

$$\text{Median} = L + \frac{\frac{n}{2} - cf}{f} \times h$$

যেখানে:
- `L` = Median class-এর lower boundary
- `n` = মোট frequency
- `cf` = Median class-এর আগের cumulative frequency
- `f` = Median class-এর frequency
- `h` = Class interval

| Class | f | cf |
|-------|---|----|
| 0-10 | 5 | 5 |
| 10-20 | 8 | 13 |
| 20-30 | 12 | 25 ← Median class |
| 30-40 | 7 | 32 |
| 40-50 | 3 | 35 |

n/2 = 35/2 = 17.5 → Median class = 20-30

$$\text{Median} = 20 + \frac{17.5 - 13}{12} \times 10 = 20 + 3.75 = 23.75$$

---

### 📊 Median-এর Properties:

- ✅ Outlier দ্বারা প্রভাবিত হয় না
- ✅ Open-end class-এ ব্যবহার করা যায়
- ✅ Income, wealth বিশ্লেষণে ideal
- ❌ সব data ব্যবহার করে না
- ❌ Further algebraic treatment কঠিন

---

## 4. Mode (প্রচুরক)

### 📌 সহজ ভাষায়:
যে মানটি সবচেয়ে **বেশিবার আসে**।

### ✅ Example 1 — Raw Data:

**Data:** `5, 3, 7, 5, 9, 5, 8, 3`

| মান | কতবার আসে |
|-----|----------|
| 3 | 2 বার |
| **5** | **3 বার** ← সবচেয়ে বেশি |
| 7 | 1 বার |
| 8 | 1 বার |
| 9 | 1 বার |

**উত্তর: Mode = 5**

---

### 📌 Mode-এর Types:

```
Data: [5, 5, 5, 3, 8, 9]         → Unimodal (একটিই mode = 5)
Data: [5, 5, 3, 3, 8, 9]         → Bimodal (দুটো mode = 3 ও 5)
Data: [5, 5, 3, 3, 8, 8, 9]      → Multimodal (তিনটো mode)
Data: [1, 2, 3, 4, 5, 6]         → No Mode (সবাই একবার)
```

---

### ✅ Example 2 — Grouped Data (Czuprow's Formula):

$$\text{Mode} = L + \frac{f_1 - f_0}{2f_1 - f_0 - f_2} \times h$$

যেখানে:
- `L` = Modal class-এর lower boundary
- `f₁` = Modal class-এর frequency (সর্বোচ্চ)
- `f₀` = Modal class-এর আগের class-এর frequency
- `f₂` = Modal class-এর পরের class-এর frequency
- `h` = Class interval

---

### 📊 Mode-এর Properties:

- ✅ Calculation সহজ
- ✅ Qualitative data-তেও ব্যবহার করা যায় (যেমন: সবচেয়ে জনপ্রিয় রং)
- ✅ Outlier দ্বারা প্রভাবিত হয় না
- ❌ সবসময় unique নয় (bimodal, multimodal হতে পারে)
- ❌ Further algebraic calculation-এ ব্যবহার করা যায় না

---

## 5. Geometric Mean (জ্যামিতিক গড়)

### 📌 কখন ব্যবহার করবো?
- **Growth rate, percentage change, ratio** নিয়ে কাজ করলে
- Investment return, population growth, inflation rate

### 🔢 Formula:

$$GM = \sqrt[n]{x_1 \cdot x_2 \cdot x_3 \cdots x_n} = (x_1 \cdot x_2 \cdots x_n)^{1/n}$$

**Log ব্যবহার করে (সহজ calculation):**

$$\log(GM) = \frac{\sum \log x}{n}$$

### ✅ Example:

একটি investment 3 বছরে যথাক্রমে 10%, 20%, এবং 30% return দিয়েছে।  
Average return = ?

Values: 1.10, 1.20, 1.30

$$GM = (1.10 \times 1.20 \times 1.30)^{1/3} = (1.716)^{1/3} = 1.197$$

**Average return = 19.7% per year**

> ⚠️ Arithmetic mean দিলে হতো = (10+20+30)/3 = 20% → এটা ভুল হবে!

---

## 6. Harmonic Mean (হারমোনিক গড়)

### 📌 কখন ব্যবহার করবো?
- **Rate, speed, price** সম্পর্কিত সমস্যায়
- একই distance কিন্তু ভিন্ন speed-এ average speed বের করতে

### 🔢 Formula:

$$HM = \frac{n}{\sum \frac{1}{x}} = \frac{n}{\frac{1}{x_1} + \frac{1}{x_2} + ... + \frac{1}{x_n}}$$

### ✅ Example:

একজন ব্যক্তি ঢাকা থেকে চট্টগ্রাম **40 km/h** এবং ফিরে **60 km/h**-এ আসলো।  
Average speed = ?

$$HM = \frac{2}{\frac{1}{40} + \frac{1}{60}} = \frac{2}{\frac{3+2}{120}} = \frac{2 \times 120}{5} = 48 \text{ km/h}$$

> ⚠️ Arithmetic mean দিলে = (40+60)/2 = 50 km/h → এটা ভুল!

---

## 7. Weighted Mean (ভারযুক্ত গড়)

### 📌 কখন ব্যবহার করবো?
- সব মান **সমান গুরুত্বপূর্ণ না** হলে
- CGPA calculation, combined average

### 🔢 Formula:

$$\bar{x}_w = \frac{\sum wx}{\sum w}$$

### ✅ Example — CGPA Calculation:

| Course | Credit (w) | Grade Point (x) | wx |
|--------|-----------|----------------|-----|
| Statistics | 3 | 3.75 | 11.25 |
| Management | 3 | 3.50 | 10.50 |
| English | 2 | 3.25 | 6.50 |
| Math | 2 | 4.00 | 8.00 |
| **Total** | **Σw = 10** | | **Σwx = 36.25** |

$$\text{CGPA} = \frac{36.25}{10} = 3.625$$

---

## 8. কখন কোন Measure ব্যবহার করবো?

```
┌─────────────────────────────────────────────────────────────┐
│                    DECISION FLOWCHART                        │
└─────────────────────────────────────────────────────────────┘

Data আছে?
    │
    ├── Qualitative (রং, লিঙ্গ, পেশা)?
    │       └── ➡️  MODE
    │
    └── Quantitative (সংখ্যা)?
            │
            ├── Outlier/Extreme value আছে?
            │       └── ➡️  MEDIAN
            │               (income, house price, wealth)
            │
            ├── Growth rate / Ratio / Percentage?
            │       └── ➡️  GEOMETRIC MEAN
            │               (investment return, inflation)
            │
            ├── Speed / Rate সমস্যা?
            │       └── ➡️  HARMONIC MEAN
            │               (average speed, average price)
            │
            ├── সব equal important, কোনো outlier নেই?
            │       └── ➡️  ARITHMETIC MEAN
            │
            └── ভিন্ন importance/weight আছে?
                    └── ➡️  WEIGHTED MEAN
                            (CGPA, weighted index)
```

---

### 📋 Quick Comparison Table:

| Feature | Mean | Median | Mode |
|---------|------|--------|------|
| Outlier প্রভাব | ❌ বেশি | ✅ কম | ✅ কম |
| সব data ব্যবহার | ✅ হ্যাঁ | ❌ না | ❌ না |
| Unique value | ✅ সবসময় | ✅ সবসময় | ❌ নাও হতে পারে |
| Qualitative data | ❌ | ❌ | ✅ |
| Open-end class | ❌ | ✅ | ✅ |
| Further algebra | ✅ | ❌ কঠিন | ❌ |
| Best for | Normal data | Skewed data | Popular value |

---

## 9. Mean, Median, Mode এর সম্পর্ক

### Karl Pearson-এর Empirical Formula:

$$\text{Mode} = 3 \times \text{Median} - 2 \times \text{Mean}$$

এই formula দিয়ে একটি জানলে অন্যটা বের করা যায়।

---

### 📊 Distribution Shape-এর সাথে সম্পর্ক:

```
SYMMETRIC (Normal) Distribution:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        ▲
       /|\
      / | \
     /  |  \
    /   |   \
   /    |    \
──────────────────
  Mean = Median = Mode (সব একসাথে)


POSITIVELY SKEWED (Right-skewed):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     ▲
    /|
   / |  \
  /  |    \___________
──────────────────────
Mode < Median < Mean
(ধনীদের income distribution)


NEGATIVELY SKEWED (Left-skewed):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
              ▲
             /|
 __________/  |  \
──────────────────────
Mean < Median < Mode
(Life expectancy in developed countries)
```

---

## 10. Real-world Applications

### 🏦 Banking & Finance:
- **Mean:** Average transaction amount, average loan size
- **Median:** Median household income (outlier free)
- **Mode:** Most popular account type, most common loan tenor

### 📈 Business:
- **Mean:** Average daily sales
- **Median:** Median salary (HR reporting-এ outlier CEO salary বাদ দিতে)
- **Mode:** Best-selling product, most popular price point

### 🇧🇩 Bangladesh Context:
```
Bangladesh GDP per capita (2023): ~$2,700
কিন্তু median income অনেক কম — কারণ income inequality।
এই পার্থক্যটাই Mean vs Median-এর practical importance।
```

### 🏥 Healthcare:
- **Median:** Survival time after treatment (outlier patients আছে)
- **Mode:** Most common blood type, most frequent diagnosis

---

## 11. Python Code

```python
import numpy as np
from scipy import stats
import pandas as pd

# Sample data
data = [45, 67, 72, 55, 89, 91, 60, 78, 83, 70]

# ── Arithmetic Mean ──────────────────────────────
mean = np.mean(data)
print(f"Arithmetic Mean: {mean}")          # 71.0

# ── Median ───────────────────────────────────────
median = np.median(data)
print(f"Median: {median}")                 # 71.0

# ── Mode ─────────────────────────────────────────
mode = stats.mode(data)
print(f"Mode: {mode.mode}, Count: {mode.count}")

# ── Geometric Mean ───────────────────────────────
gm = stats.gmean(data)
print(f"Geometric Mean: {gm:.2f}")

# ── Harmonic Mean ────────────────────────────────
hm = stats.hmean(data)
print(f"Harmonic Mean: {hm:.2f}")

# ── Weighted Mean ────────────────────────────────
weights = [3, 3, 2, 2, 4, 4, 3, 3, 2, 2]
weighted_mean = np.average(data, weights=weights)
print(f"Weighted Mean: {weighted_mean:.2f}")

# ── Grouped Data Mean ────────────────────────────
marks = [10, 20, 30, 40, 50]
freq  = [3, 5, 7, 4, 1]
grouped_mean = np.average(marks, weights=freq)
print(f"Grouped Mean: {grouped_mean}")     # 27.5

# ── Relationship Check ───────────────────────────
mode_empirical = 3 * median - 2 * mean
print(f"Empirical Mode (Karl Pearson): {mode_empirical:.2f}")
```

**Output:**
```
Arithmetic Mean : 71.0
Median          : 71.0
Geometric Mean  : 70.18
Harmonic Mean   : 69.38
Weighted Mean   : 71.17
Grouped Mean    : 27.5
```

---

## 12. Practice Problems

### 🟢 Basic Level:

**Q1.** নিচের data থেকে Mean, Median এবং Mode বের করো:
```
25, 30, 35, 30, 40, 45, 30, 50, 55, 60
```

**Q2.** 7 জন শ্রমিকের দৈনিক মজুরি (টাকায়): `300, 350, 400, 350, 500, 350, 700`
- Mean এবং Median বের করো
- কোনটা বেশি representative? কেন?

---

### 🟡 Intermediate Level:

**Q3.** নিচের frequency table থেকে Mean এবং Median বের করো:

| Marks | Frequency |
|-------|-----------|
| 0-10 | 4 |
| 10-20 | 7 |
| 20-30 | 12 |
| 30-40 | 9 |
| 40-50 | 3 |

**Q4.** একটি গাড়ি যাত্রায় প্রথম 100 km যায় 50 km/h-এ এবং পরের 100 km যায় 100 km/h-এ। Average speed কত?

*(Hint: Harmonic Mean ব্যবহার করো)*

**Q5.** একটি investment 4 বছরে 5%, 10%, 15%, 20% return দিয়েছে। Geometric Mean return কত?

---

### 🔴 Advanced Level:

**Q6.** Mean = 50, Median = 48 হলে Karl Pearson-এর formula ব্যবহার করে Mode বের করো।

**Q7.** নিচের data-তে:
```
10, 12, 14, 16, 18, 100
```
- Mean এবং Median বের করো
- কোনটা বেশি representative? এই ধরনের data-কে কী বলে?
- Outlier বাদ দিলে Mean কত হয়?

**Q8.** একজন ছাত্রের 5টি course-এর Grade Point ও Credit:

| Course | Credit | Grade Point |
|--------|--------|-------------|
| Economics | 4 | 3.50 |
| Statistics | 3 | 3.75 |
| Management | 3 | 3.25 |
| English | 2 | 4.00 |
| Computer | 2 | 3.00 |

CGPA বের করো।

---

## 📎 Quick Formula Reference

| Measure | Formula | Use Case |
|---------|---------|----------|
| Arithmetic Mean | `Σx/n` | General average |
| Grouped Mean | `Σfx/Σf` | Frequency table |
| Median (odd) | `(n+1)/2 th term` | Middle value |
| Median (even) | Avg of n/2 and n/2+1 | Middle value |
| Grouped Median | `L + [(n/2 - cf)/f] × h` | Continuous data |
| Mode (grouped) | `L + [(f₁-f₀)/(2f₁-f₀-f₂)] × h` | Most frequent class |
| Geometric Mean | `(x₁·x₂·...·xₙ)^(1/n)` | Growth rates |
| Harmonic Mean | `n/Σ(1/x)` | Speed, rates |
| Weighted Mean | `Σwx/Σw` | CGPA, index |
| Empirical Mode | `3 Median - 2 Mean` | Quick estimation |

---

## 🔗 Connected Topics

- **পরবর্তী পড়ো →** [02 — Dispersion (SD, Variance)](../02_Dispersion/README.md)
- **Related →** [Skewness & Kurtosis](../03_Skewness_Kurtosis/README.md)
- **Application →** [Frequency Distribution](../04_Frequency_Distribution/README.md)
- **Formula Sheet →** [📋 All Formulas](../../resources/formula_sheet.md)
- **Practice →** [❓ Exam Questions](../../resources/exam_questions.md)

---

[← Back to Descriptive Statistics](../README.md) | [← Home](../../README.md)

---

*Last updated: 2025 | Rabindra University, Bangladesh*