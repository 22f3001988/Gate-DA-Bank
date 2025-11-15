The histogram below represents a one-dimensional dataset generated from a Gaussian Mixture Model (GMM) with three components.
Assume the three components have unit variance.

![GMM1.jpg](attachment:GMM1.jpg)


---

If the point −3 is observed, what is the probability that it has come from mixture-2? Use the values of $\pi_1$, $\pi_2$, $\pi_3$ obtained from the previous question. Enter your answer correct to two decimal places.

<details>
<summary>Answer</summary>
0.22
</details>

<details>
<summary>Solution</summary>
The problem asks for the posterior probability that an observed data point $x = -3$ belongs to the second component (mixture-2) of the GMM. This probability is often called the "responsibility" of the second component for the data point $x$. We can calculate this using Bayes' theorem.

**1. Formulation using Bayes' Theorem**

Let $z$ be a latent variable indicating which component a data point $x$ was generated from. We want to find $P(z=2 | x=-3)$. According to Bayes' theorem:

$P(z=k | x) = \frac{P(x | z=k) P(z=k)}{P(x)}$

Where:
*   $P(z=k)$ is the prior probability of selecting component $k$, which is the mixing coefficient $\pi_k$.
*   $P(x | z=k)$ is the likelihood of observing $x$ given it came from component $k$. For a GMM, this is the Gaussian probability density function $\mathcal{N}(x | \mu_k, \sigma_k^2)$.
*   $P(x)$ is the marginal probability of observing $x$, calculated by summing over all components: $P(x) = \sum_{j=1}^3 P(x | z=j) P(z=j) = \sum_{j=1}^3 \mathcal{N}(x | \mu_j, \sigma_j^2) \pi_j$.

Substituting these into the formula for $k=2$:

$P(z=2 | x=-3) = \frac{\pi_2 \mathcal{N}(x=-3 | \mu_2, \sigma_2^2)}{\sum_{j=1}^3 \pi_j \mathcal{N}(x=-3 | \mu_j, \sigma_j^2)}$

**2. Assembling the Parameters**

From the previous question and the problem statement, we have:
*   Data point: $x = -3$
*   Means: $\mu_1 = -6$, $\mu_2 = 0$, $\mu_3 = 6$
*   Mixing coefficients: $\pi_1 = 0.7$, $\pi_2 = 0.2$, $\pi_3 = 0.1$
*   Variances: $\sigma_1^2 = 1$, $\sigma_2^2 = 1$, $\sigma_3^2 = 1$

**3. Evaluating the Likelihoods**

The Gaussian PDF is given by $\mathcal{N}(x | \mu, \sigma^2) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)$.
Since the variance $\sigma^2=1$ for all components, the formula simplifies to:
$\mathcal{N}(x | \mu, 1) = \frac{1}{\sqrt{2\pi}} \exp\left(-\frac{(x - \mu)^2}{2}\right)$.

Let's calculate the term in the exponent for each component at $x=-3$:
*   Component 1: $-\frac{(x - \mu_1)^2}{2} = -\frac{(-3 - (-6))^2}{2} = -\frac{3^2}{2} = -4.5$
*   Component 2: $-\frac{(x - \mu_2)^2}{2} = -\frac{(-3 - 0)^2}{2} = -\frac{(-3)^2}{2} = -4.5$
*   Component 3: $-\frac{(x - \mu_3)^2}{2} = -\frac{(-3 - 6)^2}{2} = -\frac{(-9)^2}{2} = -40.5$

The likelihood for each component $j$, let's call it $L_j$, is:
$L_1 = \mathcal{N}(x=-3 | \mu_1, 1) = \frac{1}{\sqrt{2\pi}} e^{-4.5}$
$L_2 = \mathcal{N}(x=-3 | \mu_2, 1) = \frac{1}{\sqrt{2\pi}} e^{-4.5}$
$L_3 = \mathcal{N}(x=-3 | \mu_3, 1) = \frac{1}{\sqrt{2\pi}} e^{-40.5}$

**4. Calculation**

Now we substitute these into the posterior probability formula:

$P(z=2 | x=-3) = \frac{\pi_2 L_2}{\pi_1 L_1 + \pi_2 L_2 + \pi_3 L_3}$

$P(z=2 | x=-3) = \frac{0.2 \left(\frac{1}{\sqrt{2\pi}} e^{-4.5}\right)}{0.7 \left(\frac{1}{\sqrt{2\pi}} e^{-4.5}\right) + 0.2 \left(\frac{1}{\sqrt{2\pi}} e^{-4.5}\right) + 0.1 \left(\frac{1}{\sqrt{2\pi}} e^{-40.5}\right)}$

The constant term $\frac{1}{\sqrt{2\pi}}$ cancels from the numerator and denominator:

$P(z=2 | x=-3) = \frac{0.2 e^{-4.5}}{0.7 e^{-4.5} + 0.2 e^{-4.5} + 0.1 e^{-40.5}}$

We can factor out $e^{-4.5}$ from the first two terms in the denominator:

$P(z=2 | x=-3) = \frac{0.2 e^{-4.5}}{(0.7 + 0.2) e^{-4.5} + 0.1 e^{-40.5}} = \frac{0.2 e^{-4.5}}{0.9 e^{-4.5} + 0.1 e^{-40.5}}$

The value of $e^{-40.5}$ is extremely small compared to $e^{-4.5}$ (approximately $3.8 \times 10^{-18}$ vs $0.011$). Therefore, the term $0.1 e^{-40.5}$ is negligible and can be approximated as zero.

$P(z=2 | x=-3) \approx \frac{0.2 e^{-4.5}}{0.9 e^{-4.5}}$

The $e^{-4.5}$ terms cancel out:

$P(z=2 | x=-3) \approx \frac{0.2}{0.9}$
$P(z=2 | x=-3) \approx 0.2222\dots$

Rounding the result to two decimal places gives **0.22**.

</details>