Consider a GMM for 5 points:
$$ x_1 = 1, x_2 = 1.2, x_3 = 2, x_4 = 1.5, x_5 = 0.5 $$
At some time-step in the EM algorithm, following are the values of $\lambda_k^i$ for the k-th mixture after the E-step:
$$ \lambda_k^1 = 0.3, \lambda_k^2 = 0.1, \lambda_k^3 = 2.5, \lambda_k^4 = 0.6, \lambda_k^5 = 0.8 $$
What is the estimate of $\mu_k$ after the M-step? Enter your answer correct to two decimal places.

<details>
<summary>Answer</summary>
1.56
</details>

<details>
<summary>Solution</summary>
The Expectation-Maximization (EM) algorithm is an iterative method for finding maximum likelihood estimates of parameters in statistical models, such as Gaussian Mixture Models (GMMs). The algorithm alternates between an Expectation (E) step and a Maximization (M) step.

1.  **E-step (Expectation):** In this step, the responsibilities are calculated. The responsibility, denoted as $\lambda_k^i$, is the posterior probability that data point $x_i$ belongs to the $k$-th Gaussian component.

2.  **M-step (Maximization):** In this step, the model parameters (mixing coefficients, means, and covariances) are updated to maximize the expected log-likelihood computed using the responsibilities from the E-step.

The update rule for the mean $\mu_k$ of the $k$-th Gaussian component is a weighted average of all data points, where the weights are the responsibilities:

$$ \mu_k = \frac{\sum_{i=1}^{n} \lambda_k^i x_i}{\sum_{i=1}^{n} \lambda_k^i} $$

In this problem, we are given $n=5$ data points and the corresponding responsibilities $\lambda_k^i$ (which we use in place of $\lambda_k^i$).

**Given Data:**
- Data points: $x_1 = 1, x_2 = 1.2, x_3 = 2, x_4 = 1.5, x_5 = 0.5$
- Responsibilities for component $k$: $\lambda_k^1 = 0.3, \lambda_k^2 = 0.1, \lambda_k^3 = 2.5, \lambda_k^4 = 0.6, \lambda_k^5 = 0.8$

**Step 1: Calculate the numerator (weighted sum of data points)**

$$ \sum_{i=1}^{5} \lambda_k^i x_i = (\lambda_k^1 \cdot x_1) + (\lambda_k^2 \cdot x_2) + (\lambda_k^3 \cdot x_3) + (\lambda_k^4 \cdot x_4) + (\lambda_k^5 \cdot x_5) $$
$$ = (0.3 \cdot 1) + (0.1 \cdot 1.2) + (2.5 \cdot 2) + (0.6 \cdot 1.5) + (0.8 \cdot 0.5) $$
$$ = 0.3 + 0.12 + 5.0 + 0.9 + 0.4 $$
$$ = 6.72 $$

**Step 2: Calculate the denominator (sum of responsibilities)**

This sum, often denoted as $n_k$, represents the effective number of data points assigned to component $k$.

$$ \sum_{i=1}^{5} \lambda_k^i = 0.3 + 0.1 + 2.5 + 0.6 + 0.8 $$
$$ = 4.3 $$

**Step 3: Calculate the new estimate for $\mu_k$**

$$ \mu_k = \frac{6.72}{4.3} \approx 1.56279... $$

Rounding the result to two decimal places, we get:
$$ \mu_k = 1.56 $$
</details>