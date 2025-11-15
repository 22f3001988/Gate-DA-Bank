Suppose we fit a Gaussian Mixture Model with $K = 2$ for the following dataset:
$D = \{x_1 = 1, x_2 = 3, x_3 = 2, x_4 = 5\}$.
At the beginning of the $t$-th time step of the EM algorithm, we have $\theta ^ t$ as follows:
$\pi_1 = 0.5, \pi_2 = 0.5$
$\mu_1 = 1, \mu_2 = 3$
$\sigma_1^2 = 1, \sigma_2^2 = 1$
What is the probability that $x_1$ belongs to the first component? Enter the answer correct to two decimal places.

<details>
<summary>Answer</summary>
0.88
</details>

<details>
<summary>Solution</summary>
The question asks for the probability that the data point $x_1$ belongs to the first component, given the current parameters of the Gaussian Mixture Model (GMM). This is calculated during the Expectation (E) step of the EM algorithm and is known as the "responsibility" of the first component for the data point $x_1$.

The responsibility of component $k$ for a data point $x_i$, denoted as $\lambda_k^i$, is the posterior probability $P(z_i = k | x_i)$, which can be calculated using Bayes' theorem. The unnormalized posterior is proportional to the likelihood weighted by the component prior:

$\lambda_k^i \propto \pi_k \mathcal{N}(x_i | \mu_k, \sigma_k^2)$

To get the final responsibility, we normalize by summing over all components:

$$ \lambda_k^i = \frac{\pi_k * \mathcal{N}(x_n | \mu_k, \sigma_k^2)}{\sum_{j=1}^{K} \pi_j * \mathcal{N}(x_n | \mu_j, \sigma_j^2)} $$

Here, we need to calculate $\lambda_1^1$, the responsibility of the first component ($k=1$) for the first data point ($i=1$), which is $x_1 = 1$.

**Given Parameters:**
*   **Data point:** $x_1 = 1$
*   **Component 1:** $\pi_1 = 0.5, \mu_1 = 1, \sigma_1^2 = 1$
*   **Component 2:** $\pi_2 = 0.5, \mu_2 = 3, \sigma_2^2 = 1$

**Step 1: Calculate the likelihood of $x_1$ under each Gaussian component.**

The probability density function (PDF) for a 1-D Gaussian distribution is:
$$ \mathcal{N}(x | \mu, \sigma^2) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{(x - \mu)^2}{2\sigma^2}} $$

For the first component ($k=1$):
$\mathcal{N}(x_1 | \mu_1, \sigma_1^2) = \mathcal{N}(1 | 1, 1) = \frac{1}{1 \cdot \sqrt{2\pi}} e^{-\frac{(1 - 1)^2}{2 \cdot 1}}$
$= \frac{1}{\sqrt{2\pi}} e^{0} = \frac{1}{\sqrt{2\pi}}$

For the second component ($k=2$):
$\mathcal{N}(x_1 | \mu_2, \sigma_2^2) = \mathcal{N}(1 | 3, 1) = \frac{1}{1 \cdot \sqrt{2\pi}} e^{-\frac{(1 - 3)^2}{2 \cdot 1}}$
$= \frac{1}{\sqrt{2\pi}} e^{-\frac{(-2)^2}{2}} = \frac{1}{\sqrt{2\pi}} e^{-2}$

**Step 2: Calculate the responsibility $\lambda_1^1$.**

Using the responsibility formula for $k=1$ and $n=1$:
$$ \lambda_1^1 = \frac{\pi_1 * \mathcal{N}(x_1 | \mu_1, \sigma_1^2)}{\pi_1 * \mathcal{N}(x_1 | \mu_1, \sigma_1^2) + \pi_2 * \mathcal{N}(x_1 | \mu_2, \sigma_2^2)} $$

Substitute the values we calculated:
$$ \lambda_1^1 = \frac{0.5 \cdot \frac{1}{\sqrt{2\pi}}}{0.5 \cdot \frac{1}{\sqrt{2\pi}} + 0.5 \cdot \frac{1}{\sqrt{2\pi}} e^{-2}} $$

We can factor out the common term $0.5 \cdot \frac{1}{\sqrt{2\pi}}$ from the denominator:
$$ \lambda_1^1 = \frac{0.5 \cdot \frac{1}{\sqrt{2\pi}}}{0.5 \cdot \frac{1}{\sqrt{2\pi}} (1 + e^{-2})} $$

Cancel the common term from the numerator and denominator:
$$ \lambda_1^1 = \frac{1}{1 + e^{-2}} $$

**Step 3: Compute the final numerical value.**
$e^{-2} \approx 0.1353$
$\lambda_1^1 = \frac{1}{1 + 0.1353} = \frac{1}{1.1353} \approx 0.88079$

Rounding the result to two decimal places, we get 0.88.
</details>