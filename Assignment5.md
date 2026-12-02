# Assignment 5: Probability Density Function (PDF) and Cumulative Distribution Function (CDF)

## Introduction

- **PDF** shows the density of probability over a range of values.
- **CDF** shows the total accumulated probability up to a given value.

---

## 1. Probability Density Function (PDF)

A **Probability Density Function (PDF)** is a function that describes the probability distribution of a continuous random variable. It shows how probability is distributed over different values.

**Formula:**

$$
P(a \leq X \leq b) = \int_{a}^{b} f(x)\,dx
$$

Where:

| Symbol | Meaning |
| :-: | --- |
| $f(x)$ | Probability density function |
| $a, b$ | Lower and upper limits |

**Properties:**

1. PDF is always non-negative: $f(x) \geq 0$.
2. Total area under the curve is equal to 1.
3. Probability at a single point is zero: $P(X = a) = 0$.

**Graph:**

![Probability Density Function graph](images/pdf_graph.svg)

*The shaded area between $a$ and $b$ is the probability $P(a \leq X \leq b)$.*

---

## 2. Cumulative Distribution Function (CDF)

A **Cumulative Distribution Function (CDF)** gives the probability that a random variable takes a value less than or equal to a given value.

**Formula:**

$$
F(x) = P(X \leq x)
$$

For a continuous random variable:

$$
F(x) = \int_{-\infty}^{x} f(t)\,dt
$$

Where:

| Symbol | Meaning |
| :-: | --- |
| $F(x)$ | Cumulative distribution function |
| $f(t)$ | Probability density function |

**Properties:**

1. CDF always lies between 0 and 1.
2. It is a non-decreasing function.
3. $F(-\infty) = 0$ and $F(+\infty) = 1$.
4. It gives the cumulative probability up to a particular value.

**Graph:**

![Cumulative Distribution Function graph](images/cdf_graph.svg)

*The curve starts near 0, rises steadily, and approaches 1. It never goes down.*

---

## Comparison Table

| #  | Basis           | PDF                                                  | CDF                                                    |
| :-: | --------------- | ---------------------------------------------------- | ------------------------------------------------------ |
| 1  | **Meaning**     | Density of probability at each value.                | Total probability up to a given value.                 |
| 2  | **Formula**     | $P(a \leq X \leq b) = \int_{a}^{b} f(x)\,dx$          | $F(x) = P(X \leq x)$                                   |
| 3  | **Range**       | $f(x) \geq 0$ (can be greater than 1).               | Always between 0 and 1.                                |
| 4  | **Shape**       | Curve such as a bell shape.                          | Non-decreasing S-shaped curve.                         |
| 5  | **Probability** | Found as the area under the curve.                   | Read directly from the curve.                          |

---

## Conclusion

> **The CDF is the running total of the PDF.**
> The PDF tells where probability is concentrated, and the CDF tells how much probability has built up to a given point.
