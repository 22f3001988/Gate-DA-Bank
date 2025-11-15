Consider the following linear regression model:

$$ y_i | x_i = w^T x_i + \epsilon $$

where the noise $\epsilon$ follows the following distribution:

$$ f_E(\epsilon; \mu, b) \propto \exp\left(-\frac{|\epsilon - \mu|}{b}\right) $$

with $\mu = 0$. $b$ is a parameter.

3) Choose the correct statement.

- [ ] ML estimator assuming noise following the above distribution is the same as linear regression with squared error.
- [ ] ML estimator assuming noise following the above distribution is the same as linear regression with absolute error.

<br>

<details>
<summary>Answer</summary>

- [ ] ML estimator assuming noise following the above distribution is the same as linear regression with squared error.
- [x] ML estimator assuming noise following the above distribution is the same as linear regression with absolute error.

</details>

<br>

<details>
<summary>Solution</summary>

The principle of Maximum Likelihood Estimation (MLE) involves finding the parameter values that maximize the log-likelihood function of the observed data.

**Step 1: Recall the Log-Likelihood Function**

From the previous analysis, the log-likelihood function for the parameter $w$, given the linear model with Laplace-distributed noise, is:
$$ \log(L(w, b)) = -n\log(2b) - \frac{1}{b} \sum_{i=1}^{n} |y_i - w^T x_i| $$

**Step 2: Formulate the Maximization Problem**

The Maximum Likelihood (ML) estimator for $w$, denoted as $\hat{w}_{ML}$, is the value of $w$ that maximizes this function:
$$ \hat{w}_{ML} = \arg\max_w \left( -n\log(2b) - \frac{1}{b} \sum_{i=1}^{n} |y_i - w^T x_i| \right) $$

**Step 3: Simplify the Optimization Problem**

Maximizing a function is equivalent to minimizing its negative. Therefore, we can write the problem as:
$$ \hat{w}_{ML} = \arg\min_w \left( n\log(2b) + \frac{1}{b} \sum_{i=1}^{n} |y_i - w^T x_i| \right) $$
In this expression, the term $n\log(2b)$ and the scaling factor $\frac{1}{b}$ are positive constants with respect to the optimization variable $w$. Removing these constants does not change the location of the minimum. Thus, the optimization problem simplifies to:
$$ \hat{w}_{ML} = \arg\min_w \sum_{i=1}^{n} |y_i - w^T x_i| $$

**Step 4: Connect to Linear Regression Cost Functions**

The expression $\sum_{i=1}^{n} |y_i - w^T x_i|$ is the sum of the absolute differences between the observed values $y_i$ and the predicted values $w^T x_i$. This is known as the **Sum of Absolute Errors (SAE)** or the L1 loss function. Minimizing this sum is the objective of **Least Absolute Deviations (LAD) regression**.

In contrast, standard linear regression, often called Ordinary Least Squares (OLS), minimizes the **Sum of Squared Errors (SSE)**:
$$ \hat{w}_{OLS} = \arg\min_w \sum_{i=1}^{n} (y_i - w^T x_i)^2 $$
Minimizing the SSE is equivalent to finding the ML estimator under the assumption of Gaussian (normal) noise, not Laplace noise.

**Conclusion**

Since maximizing the likelihood under the assumption of Laplace noise is equivalent to minimizing the sum of absolute errors, the ML estimator in this case is the same as performing linear regression with an absolute error cost function. Therefore, the second statement is correct.

</details>