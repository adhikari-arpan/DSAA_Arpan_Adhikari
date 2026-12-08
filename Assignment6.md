# Assignment 6: Point Biserial Correlation with Numerical Example

## Introduction

- **Point Biserial Correlation** measures the strength and direction of the relationship between a **continuous** variable and a **dichotomous** (two-category) variable.
- It is a special case of **Pearson's correlation**, where one variable is coded as **0** and **1**.
- Its value lies between **-1** and **+1**.

---

## 1. What is Point Biserial Correlation?

**Point Biserial Correlation** ($r_{pb}$) shows whether the values of a continuous variable tend to be higher in one group than in the other.

**Types of variables involved:**

| Variable | Type | Example |
| --- | --- | --- |
| $X$ | Dichotomous (two categories, coded 0 and 1) | Pass/Fail, Male/Female, Yes/No |
| $Y$ | Continuous (measured on a scale) | Marks, height, salary, study hours |

**Real-life examples:**

1. Gender (Male/Female) and examination marks.
2. Pass/Fail status and number of study hours.
3. Selected/Not Selected status and aptitude test scores.
4. Smoker/Non-smoker and lung capacity.

> **Key idea:** If one group has a much higher mean than the other, the correlation is strong. If both groups have similar means, the correlation is close to zero.

---

## 2. Assumptions

1. One variable is **continuous** and the other is **truly dichotomous** (naturally has only two categories).
2. The continuous variable is **approximately normally distributed** within each group.
3. Both groups have **roughly equal variances**.
4. There are **no extreme outliers** in the continuous variable.
5. All observations are **independent** of each other.

---

## 3. Formula

$$
r_{pb} = \frac{M_1 - M_0}{S_y}\sqrt{pq}
$$

Where:

| Symbol | Meaning |
| :-: | --- |
| $M_1$ | Mean of the continuous variable for group 1 |
| $M_0$ | Mean of the continuous variable for group 0 |
| $S_y$ | Population standard deviation of the continuous variable (all observations) |
| $p$ | Proportion of observations in group 1 $= \dfrac{n_1}{n}$ |
| $q$ | Proportion of observations in group 0 $= \dfrac{n_0}{n}$ |

And,

$$
p + q = 1
$$

**Standard deviation used in the formula:**

$$
S_y = \sqrt{\frac{\sum (Y - \bar{Y})^2}{n}}
$$

**Alternative form (using sample standard deviation $s_y$):**

$$
r_{pb} = \frac{M_1 - M_0}{s_y}\sqrt{\frac{n_1 n_0}{n(n-1)}}
$$

Both forms give the **same answer**.

---

## 4. Steps to Calculate

1. Code the two categories as **1** and **0**.
2. Find the mean of the continuous variable for each group ($M_1$ and $M_0$).
3. Find the proportions $p$ and $q$.
4. Find the standard deviation $S_y$ of all values of the continuous variable.
5. Substitute the values into the formula.
6. Interpret the sign and the size of $r_{pb}$.

---

## 5. Numerical Example

**Question:** Calculate the point biserial correlation between study group (Studied/Not Studied) and examination marks of 10 students.

| Student | Study Group | Code ($X$) | Marks ($Y$) |
| :-: | --- | :-: | :-: |
| 1 | Studied | 1 | 80 |
| 2 | Studied | 1 | 75 |
| 3 | Studied | 1 | 85 |
| 4 | Studied | 1 | 70 |
| 5 | Studied | 1 | 90 |
| 6 | Not Studied | 0 | 50 |
| 7 | Not Studied | 0 | 55 |
| 8 | Not Studied | 0 | 45 |
| 9 | Not Studied | 0 | 60 |
| 10 | Not Studied | 0 | 40 |

### Step 1: Calculate the group means

Mean of Group 1 (Studied):

$$
M_1 = \frac{80 + 75 + 85 + 70 + 90}{5} = \frac{400}{5} = 80
$$

Mean of Group 0 (Not Studied):

$$
M_0 = \frac{50 + 55 + 45 + 60 + 40}{5} = \frac{250}{5} = 50
$$

### Step 2: Calculate $p$ and $q$

$$
p = \frac{n_1}{n} = \frac{5}{10} = 0.5
$$

$$
q = \frac{n_0}{n} = \frac{5}{10} = 0.5
$$

### Step 3: Calculate the standard deviation

Overall mean of marks:

$$
\bar{Y} = \frac{400 + 250}{10} = 65
$$

| Marks ($Y$) | $Y - \bar{Y}$ | $(Y - \bar{Y})^2$ |
| :-: | :-: | :-: |
| 80 | 15 | 225 |
| 75 | 10 | 100 |
| 85 | 20 | 400 |
| 70 | 5 | 25 |
| 90 | 25 | 625 |
| 50 | -15 | 225 |
| 55 | -10 | 100 |
| 45 | -20 | 400 |
| 60 | -5 | 25 |
| 40 | -25 | 625 |
| **Total** | **0** | **2750** |

$$
S_y = \sqrt{\frac{\sum (Y - \bar{Y})^2}{n}} = \sqrt{\frac{2750}{10}} = \sqrt{275} = 16.583
$$

### Step 4: Apply the formula

$$
r_{pb} = \frac{M_1 - M_0}{S_y}\sqrt{pq}
$$

$$
r_{pb} = \frac{80 - 50}{16.583}\sqrt{0.5 \times 0.5}
$$

$$
r_{pb} = \frac{30}{16.583} \times 0.5 = 1.809 \times 0.5
$$

$$
r_{pb} = 0.9045
$$

> **Final Answer:** $r_{pb} \approx +0.905$

### Step 5: Check using the alternative form

$$
s_y = \sqrt{\frac{2750}{9}} = 17.480
$$

$$
r_{pb} = \frac{30}{17.480}\sqrt{\frac{5 \times 5}{10 \times 9}} = 1.716 \times 0.527 = 0.9045
$$

The same value is obtained, so the answer is correct.

---

## 6. Interpretation

### Meaning of the sign

| Value | Meaning |
| --- | --- |
| Positive $r_{pb}$ | Group 1 has a **higher** mean than group 0 |
| Negative $r_{pb}$ | Group 1 has a **lower** mean than group 0 |
| $r_{pb} = 0$ | Both groups have the **same** mean |

> **Note:** The sign depends on which group is coded as 1. Swapping the codes changes only the sign, not the strength.

### Strength of the relationship

| Value of $\lvert r_{pb} \rvert$ | Strength |
| :-: | --- |
| 0.00 – 0.09 | Negligible |
| 0.10 – 0.29 | Weak |
| 0.30 – 0.49 | Moderate |
| 0.50 – 1.00 | Strong |

### Result of the example

- $r_{pb} = +0.905$ shows a **strong positive** relationship between studying and examination marks.
- Students who studied scored **higher marks on average** (80) than students who did not study (50).
- **Coefficient of determination:** $r_{pb}^2 = 0.818$, so about **81.8%** of the variation in marks is explained by whether a student studied or not.

---

## 7. Testing Significance

To check whether the correlation is statistically significant, a **t-test** is used:

$$
t = r_{pb}\sqrt{\frac{n - 2}{1 - r_{pb}^2}}
$$

with degrees of freedom $df = n - 2$.

**For the example:**

$$
t = 0.9045\sqrt{\frac{10 - 2}{1 - 0.818}} = 0.9045 \times \sqrt{44} = 6.00
$$

- Degrees of freedom $= 10 - 2 = 8$
- Critical value at the 5% level (two-tailed) $= 2.306$
- Since $6.00 > 2.306$, the correlation is **statistically significant**.

> This $t$ value is exactly the same as an **independent samples t-test** comparing the two group means. So point biserial correlation and the two-sample t-test give the same conclusion.

---

## 8. Comparison with Related Correlations

| Correlation | Variable 1 | Variable 2 |
| --- | --- | --- |
| **Pearson ($r$)** | Continuous | Continuous |
| **Point Biserial ($r_{pb}$)** | Continuous | Truly dichotomous (e.g. Male/Female) |
| **Biserial ($r_b$)** | Continuous | Artificially dichotomous (e.g. Pass/Fail made from marks) |
| **Phi ($\phi$)** | Dichotomous | Dichotomous |

---

## 9. Advantages and Limitations

**Advantages:**

1. Simple to calculate and easy to interpret.
2. Gives both the **direction** and the **strength** of the relationship.
3. Works directly with categorical data that has two groups.
4. Equivalent to Pearson's correlation, so standard methods for testing apply.

**Limitations:**

1. Works only when the categorical variable has **exactly two** categories.
2. Sensitive to **outliers** in the continuous variable.
3. Assumes normality and equal variances within groups.
4. Shows **association**, not **causation**.
5. Very unequal group sizes reduce the maximum possible value of $r_{pb}$.

---

## Conclusion

Point Biserial Correlation measures the relationship between a **continuous variable** and a **dichotomous variable**. It compares the means of the two groups and expresses the difference as a value from **-1** to **+1**:

- **+1:** Perfect positive correlation.
- **0:** No linear correlation.
- **-1:** Perfect negative correlation.

In the example, $r_{pb} = +0.905$ shows that studying is strongly associated with higher examination marks, and the result is statistically significant.
