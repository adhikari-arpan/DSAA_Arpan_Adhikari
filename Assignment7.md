# Assignment 7: Analysis of Variance (ANOVA)

## Introduction

- **ANOVA (Analysis of Variance)** is a statistical technique used to compare the **means of three or more groups**.
- It checks whether the differences between group means are **real** or only due to **random variation**.
- It works by comparing the **variation between groups** with the **variation within groups**.

**Example:** Comparing the average examination marks of students from three different colleges.

---

## 1. Why Use ANOVA Instead of Many t-tests?

A t-test compares only **two** means. Comparing three groups needs three t-tests (A–B, A–C, B–C), and each test has its own 5% chance of a false result (Type I error).

$$
P(\text{at least one false result}) = 1 - (0.95)^3 = 0.143
$$

So the error rises from **5% to about 14.3%**. ANOVA tests all groups **in a single test** and keeps the error at 5%.

---

## 2. Key Terms

| Term | Meaning |
| --- | --- |
| **Factor** | The independent variable that forms the groups (e.g. College) |
| **Levels** | The categories of a factor (e.g. College A, B, C) |
| **Dependent variable** | The continuous variable being measured (e.g. Marks) |
| **Grand mean** ($\bar{x}$) | Mean of all observations together |
| **Sum of Squares (SS)** | Total of squared deviations, a measure of variation |
| **Degrees of freedom (df)** | Number of values free to vary |
| **Mean Square (MS)** | $\dfrac{SS}{df}$, the average variation |
| **F-ratio** | Ratio of between-group to within-group mean squares |

---

## 3. Hypotheses

$$
H_0 : \mu_1 = \mu_2 = \mu_3 = \cdots = \mu_k
$$

$$
H_1 : \text{At least one group mean is different}
$$

- If $F$ is **large** (greater than the critical value), reject $H_0$.
- If $F$ is **close to 1**, the group means are not significantly different.

---

## 4. The Basic Idea of ANOVA

The total variation in the data is split into two parts:

$$
\text{Total Variation} = \text{Between-Group Variation} + \text{Within-Group Variation}
$$

$$
F = \frac{\text{Variation Between Groups}}{\text{Variation Within Groups}}
$$

- **Between-group variation:** How much each group mean differs from the grand mean. This is the effect of the factor.
- **Within-group variation:** How much each observation differs from its own group mean. This is random error.

![Between-group and within-group variation](images/anova_variation.svg)

*The red arrows show how far each group mean is from the grand mean (between-group variation). The thin lines show how far each mark is from its own group mean (within-group variation). When the red arrows are large compared to the thin lines, $F$ is large.*

---

## 5. Assumptions of ANOVA

1. **Independence:** Observations in each group are independent of each other.
2. **Normality:** The dependent variable is approximately normally distributed in each group.
3. **Homogeneity of variance:** All groups have roughly equal variances.
4. The dependent variable is measured on a **continuous** scale.

---

## 6. Types of ANOVA

### 6.1 One-Way ANOVA

One-Way ANOVA compares the means of three or more groups based on **one independent variable (factor)**.

- It considers only one factor.
- It tells whether at least one group mean is significantly different.
- **Example:** Comparing the marks of students from three different colleges.

**Formulas:**

$$
SST = \sum \sum (x_{ij} - \bar{x})^2
$$

$$
SSB = \sum n_j(\bar{x}_j - \bar{x})^2
$$

$$
SSW = \sum \sum (x_{ij} - \bar{x}_j)^2
$$

$$
SST = SSB + SSW
$$

$$
MSB = \frac{SSB}{k - 1}, \qquad MSW = \frac{SSW}{N - k}
$$

$$
F = \frac{MSB}{MSW}
$$

Where:

| Symbol | Meaning |
| :-: | --- |
| $SST$ | Total Sum of Squares |
| $SSB$ | Sum of Squares Between Groups |
| $SSW$ | Sum of Squares Within Groups |
| $MSB$ | Mean Square Between Groups |
| $MSW$ | Mean Square Within Groups |
| $x_{ij}$ | $i$-th observation in group $j$ |
| $\bar{x}_j$ | Mean of group $j$ |
| $n_j$ | Number of observations in group $j$ |
| $k$ | Number of groups |
| $N$ | Total number of observations |

**One-Way ANOVA Table:**

| Source of Variation | SS | df | MS | F |
| --- | :-: | :-: | :-: | :-: |
| Between Groups | $SSB$ | $k - 1$ | $MSB$ | $\dfrac{MSB}{MSW}$ |
| Within Groups (Error) | $SSW$ | $N - k$ | $MSW$ | |
| Total | $SST$ | $N - 1$ | | |

### 6.2 Two-Way ANOVA

Two-Way ANOVA studies the effect of **two independent variables (factors)** on one dependent variable.

- It considers two factors at the same time.
- It examines the **main effect** of each factor separately.
- It also examines the **interaction effect**, which shows whether the effect of one factor depends on the level of the other factor.
- **Example:** Studying the effect of teaching method and gender on students' examination marks.

**Partition of variation:**

$$
SST = SS_A + SS_B + SS_{AB} + SS_E
$$

**Formulas (F-ratios):**

$$
F_A = \frac{MS_A}{MS_E}, \qquad F_B = \frac{MS_B}{MS_E}, \qquad F_{AB} = \frac{MS_{AB}}{MS_E}
$$

Where:

| Symbol | Meaning |
| :-: | --- |
| $MS_A$ | Mean square of factor A |
| $MS_B$ | Mean square of factor B |
| $MS_{AB}$ | Mean square of interaction between A and B |
| $MS_E$ | Mean square error (within cells) |
| $a, b$ | Number of levels of factor A and factor B |
| $n$ | Number of observations in each cell |

**Two-Way ANOVA Table:**

| Source of Variation | df | MS | F |
| --- | :-: | :-: | :-: |
| Factor A | $a - 1$ | $MS_A$ | $\dfrac{MS_A}{MS_E}$ |
| Factor B | $b - 1$ | $MS_B$ | $\dfrac{MS_B}{MS_E}$ |
| Interaction A × B | $(a-1)(b-1)$ | $MS_{AB}$ | $\dfrac{MS_{AB}}{MS_E}$ |
| Error | $ab(n - 1)$ | $MS_E$ | |
| Total | $abn - 1$ | | |

So a Two-Way ANOVA gives **three F-tests**: one for factor A, one for factor B, and one for the interaction.

### 6.3 Repeated Measures ANOVA

Repeated Measures ANOVA is used when the **same participants are measured several times** under different conditions or at different times.

- It compares means from repeated observations of the same subjects.
- It removes the variation caused by **individual differences** between subjects, which makes the test more powerful.
- **Example:** Measuring students' examination marks before, during, and after a training program.

**Partition of variation:**

$$
SST = SS_{\text{Condition}} + SS_{\text{Subjects}} + SS_{\text{Error}}
$$

**Formula (F-ratio):**

$$
F = \frac{MS_{\text{Condition}}}{MS_{\text{Error}}}
$$

Where:

| Symbol | Meaning | df |
| :-: | --- | :-: |
| $MS_{\text{Condition}}$ | Mean square between measurement conditions | $k - 1$ |
| $MS_{\text{Subjects}}$ | Mean square between subjects (removed from error) | $n - 1$ |
| $MS_{\text{Error}}$ | Mean square error | $(k-1)(n-1)$ |

Here $k$ = number of conditions and $n$ = number of subjects.

> **Extra assumption:** Repeated Measures ANOVA also assumes **sphericity**, meaning the variances of the differences between every pair of conditions are equal.

---

## 7. Numerical Example (One-Way ANOVA)

**Question:** The marks of 5 students from each of three colleges are given below. Test at the 5% level whether the mean marks of the colleges are significantly different.

| Student | College A | College B | College C |
| :-: | :-: | :-: | :-: |
| 1 | 60 | 70 | 80 |
| 2 | 65 | 75 | 85 |
| 3 | 70 | 80 | 90 |
| 4 | 55 | 65 | 75 |
| 5 | 50 | 60 | 70 |
| **Total** | **300** | **350** | **400** |

### Step 1: State the hypotheses

$$
H_0 : \mu_A = \mu_B = \mu_C
$$

$$
H_1 : \text{At least one college mean is different}
$$

### Step 2: Calculate the group means and grand mean

$$
\bar{x}_A = \frac{300}{5} = 60, \qquad \bar{x}_B = \frac{350}{5} = 70, \qquad \bar{x}_C = \frac{400}{5} = 80
$$

$$
\bar{x} = \frac{300 + 350 + 400}{15} = \frac{1050}{15} = 70
$$

### Step 3: Calculate SSB (Between Groups)

$$
SSB = \sum n_j(\bar{x}_j - \bar{x})^2
$$

$$
SSB = 5(60 - 70)^2 + 5(70 - 70)^2 + 5(80 - 70)^2
$$

$$
SSB = 5(100) + 5(0) + 5(100) = 1000
$$

### Step 4: Calculate SSW (Within Groups)

| College A ($x - 60$)² | College B ($x - 70$)² | College C ($x - 80$)² |
| :-: | :-: | :-: |
| $(0)^2 = 0$ | $(0)^2 = 0$ | $(0)^2 = 0$ |
| $(5)^2 = 25$ | $(5)^2 = 25$ | $(5)^2 = 25$ |
| $(10)^2 = 100$ | $(10)^2 = 100$ | $(10)^2 = 100$ |
| $(-5)^2 = 25$ | $(-5)^2 = 25$ | $(-5)^2 = 25$ |
| $(-10)^2 = 100$ | $(-10)^2 = 100$ | $(-10)^2 = 100$ |
| **250** | **250** | **250** |

$$
SSW = 250 + 250 + 250 = 750
$$

### Step 5: Calculate SST (check)

$$
SST = SSB + SSW = 1000 + 750 = 1750
$$

Calculating $SST$ directly from $\sum (x - 70)^2$ for all 15 marks also gives $750 + 250 + 750 = 1750$. ✔

### Step 6: Degrees of freedom

$$
df_{\text{between}} = k - 1 = 3 - 1 = 2
$$

$$
df_{\text{within}} = N - k = 15 - 3 = 12
$$

$$
df_{\text{total}} = N - 1 = 15 - 1 = 14
$$

### Step 7: Mean squares and F-ratio

$$
MSB = \frac{SSB}{k - 1} = \frac{1000}{2} = 500
$$

$$
MSW = \frac{SSW}{N - k} = \frac{750}{12} = 62.5
$$

$$
F = \frac{MSB}{MSW} = \frac{500}{62.5} = 8.0
$$

### Step 8: ANOVA Table

| Source of Variation | SS | df | MS | F |
| --- | :-: | :-: | :-: | :-: |
| Between Groups | 1000 | 2 | 500 | **8.0** |
| Within Groups | 750 | 12 | 62.5 | |
| Total | 1750 | 14 | | |

### Step 9: Decision

- Critical value: $F_{0.05}(2, 12) = 3.89$
- Calculated value: $F = 8.0$
- Since $8.0 > 3.89$, **reject $H_0$** ($p \approx 0.006$).

> **Final Answer:** The mean marks of the three colleges are **significantly different** at the 5% level.

### Step 10: Effect size

$$
\eta^2 = \frac{SSB}{SST} = \frac{1000}{1750} = 0.571
$$

About **57.1%** of the total variation in marks is explained by the college a student attends.

---

## 8. Post-Hoc Tests

ANOVA tells us **whether** a significant difference exists, but not **which** groups differ. Post-hoc tests answer that question. Common ones are:

- **Tukey's HSD (Honestly Significant Difference):** compares every pair of groups.
- **Bonferroni test:** adjusts the significance level for the number of comparisons.
- **Scheffé test:** more conservative, useful for complex comparisons.

**Tukey's HSD for the example:**

$$
HSD = q_{\alpha}\sqrt{\frac{MSW}{n}} = 3.77\sqrt{\frac{62.5}{5}} = 3.77 \times 3.536 = 13.33
$$

Here $q_{\alpha} = 3.77$ is the critical value of the studentized range for $k = 3$ groups and $df = 12$ at $\alpha = 0.05$.

| Pair | Difference in Means | Compared with 13.33 | Result |
| --- | :-: | :-: | --- |
| A vs B | 10 | 10 < 13.33 | Not significant |
| B vs C | 10 | 10 < 13.33 | Not significant |
| A vs C | 20 | 20 > 13.33 | **Significant** |

So the significant difference is between **College A and College C**.

---

## 9. Difference Between the Three Types of ANOVA

| Basis | One-Way ANOVA | Two-Way ANOVA | Repeated Measures ANOVA |
| --- | --- | --- | --- |
| **Number of factors** | One | Two | Usually one (time or condition) |
| **Participants** | Different groups | Different groups | Same participants in all conditions |
| **Interaction effect** | Not studied | Studied | Not studied (in the one-factor design) |
| **Number of F-tests** | One | Three (A, B and A × B) | One for conditions |
| **Error term** | Within-group variation | Within-cell variation | Error after removing subject differences |
| **Purpose** | Compare group means | Study two factors and their interaction | Compare repeated measurements |
| **Example** | Marks from 3 colleges | Marks based on gender and teaching method | Marks before, during and after training |

---

## 10. Advantages and Limitations

**Advantages:**

1. Compares many groups in **one test**, keeping the Type I error at the chosen level.
2. Can study **more than one factor** and their **interaction** (Two-Way ANOVA).
3. Splits total variation into clear, meaningful parts.
4. Widely used in experiments, education, agriculture, medicine and business.

**Limitations:**

1. Only says that **some** difference exists, so post-hoc tests are needed to find which groups differ.
2. Results can be misleading if the assumptions (normality, equal variance) are badly violated.
3. Sensitive to **outliers**.
4. Requires a continuous dependent variable.

---

## Conclusion

ANOVA compares the means of three or more groups by comparing the **variation between groups** with the **variation within groups** using the **F-ratio**.

- **One-Way ANOVA** uses one factor.
- **Two-Way ANOVA** uses two factors and also tests their interaction.
- **Repeated Measures ANOVA** compares repeated observations of the same participants.

In the example, $F = 8.0 > 3.89$, so the mean marks of the three colleges are significantly different, and Tukey's HSD shows that the difference is between **College A and College C**.
