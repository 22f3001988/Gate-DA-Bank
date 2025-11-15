Consider the following linear regression model:

$$ y_i | x_i = w^T x_i + \epsilon $$

where the noise $\epsilon$ follows the following distribution:

$$ f_E(\epsilon; \mu, b) \propto \exp\left(-\frac{|\epsilon - \mu|}{b}\right) $$

with $\mu = 0$. $b$ is a parameter.

2) Find the log-likelihood function for the parameters $w$ if the samples are taken from the above model.

**Note:** If $X \sim \text{Laplace}(\mu, b)$, then $aX + c \sim \text{Laplace}(a\mu + c, |a|b)$

- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(-\frac{w^T x_i}{b}\right) $$
- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(-\frac{|w^T x_i|}{b}\right) $$
- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(\frac{w^T x_i - y_i}{b}\right) $$
- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(-\frac{|w^T x_i - y_i|}{b}\right) $$

<br>

<details>
<summary>Answer</summary>

- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(-\frac{w^T x_i}{b}\right) $$
- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(-\frac{|w^T x_i|}{b}\right) $$
- [ ] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(\frac{w^T x_i - y_i}{b}\right) $$
- [x] $$ \log(L(w; x_1, x_2, ...x_n, y_1, y_2, ..., y_n)) = \sum_{i=1}^{n} \left(-\frac{|w^T x_i - y_i|}{b}\right) $$

</details>

<br>

<details>
<summary>Solution</summary>

The problem asks for the log-likelihood function of a linear regression model where the noise term follows a Laplace distribution.

**Step 1: Define the probability distribution of the noise.**

The noise term $\epsilon$ follows a distribution whose density function is proportional to $\exp\left(-\frac{|\epsilon - \mu|}{b}\right)$. This is the kernel of the Laplace distribution. The full probability density function (PDF) of a Laplace distribution is given by:
$$ f(\epsilon | \mu, b) = \frac{1}{2b} \exp\left(-\frac{|\epsilon - \mu|}{b}\right) $$
Given that $\mu = 0$, the PDF for the noise term $\epsilon$ is:
$$ p(\epsilon) = \frac{1}{2b} \exp\left(-\frac{|\epsilon|}{b}\right) $$

**Step 2: Determine the conditional distribution of $y_i$.**

The linear regression model is defined as $y_i = w^T x_i + \epsilon_i$. We can express the noise term as $\epsilon_i = y_i - w^T x_i$.

The conditional probability of observing $y_i$ given $x_i$ and the model parameters $w$ is determined by the probability of the noise $\epsilon_i$ taking the value $y_i - w^T x_i$. Therefore, we can find the conditional PDF $p(y_i | x_i; w)$ by substituting $\epsilon_i = y_i - w^T x_i$ into the noise PDF:
$$ p(y_i | x_i; w, b) = \frac{1}{2b} \exp\left(-\frac{|y_i - w^T x_i|}{b}\right) $$
Note that $|y_i - w^T x_i| = |-(w^T x_i - y_i)| = |w^T x_i - y_i|$.

**Step 3: Construct the likelihood function.**

The likelihood function $L(w, b)$ is the probability of observing the entire dataset $\{y_1, y_2, ..., y_n\}$ given the inputs $\{x_1, x_2, ..., x_n\}$ and the parameters. Assuming the samples are independent and identically distributed (i.i.d.), the likelihood is the product of the individual probabilities:
$$ L(w, b; \mathbf{X}, \mathbf{y}) = \prod_{i=1}^{n} p(y_i | x_i; w, b) $$
$$ L(w, b) = \prod_{i=1}^{n} \frac{1}{2b} \exp\left(-\frac{|y_i - w^T x_i|}{b}\right) $$

**Step 4: Derive the log-likelihood function.**

The log-likelihood function, denoted as $\log(L)$, is the natural logarithm of the likelihood function. Taking the logarithm simplifies the product into a sum, which is mathematically more convenient for optimization.
$$ \log(L(w, b)) = \log \left( \prod_{i=1}^{n} \frac{1}{2b} \exp\left(-\frac{|y_i - w^T x_i|}{b}\right) \right) $$
Using the properties of logarithms, $\log(ab) = \log(a) + \log(b)$ and $\log(e^x) = x$:
$$ \log(L(w, b)) = \sum_{i=1}^{n} \log \left( \frac{1}{2b} \exp\left(-\frac{|y_i - w^T x_i|}{b}\right) \right) $$
$$ \log(L(w, b)) = \sum_{i=1}^{n} \left[ \log\left(\frac{1}{2b}\right) + \log\left(\exp\left(-\frac{|y_i - w^T x_i|}{b}\right)\right) \right] $$
$$ \log(L(w, b)) = \sum_{i=1}^{n} \left[ -\log(2b) - \frac{|y_i - w^T x_i|}{b} \right] $$
$$ \log(L(w, b)) = -n\log(2b) - \frac{1}{b} \sum_{i=1}^{n} |y_i - w^T x_i| $$

The question asks for the log-likelihood function for the parameters $w$. In the context of Maximum Likelihood Estimation (MLE), we seek to find the parameters $w$ that maximize this function. Any terms that do not depend on $w$ are constants with respect to the optimization and can be ignored. The term $-n\log(2b)$ is constant with respect to $w$. Therefore, the part of the log-likelihood that depends on $w$ is:
$$ \log(L(w)) \propto - \frac{1}{b} \sum_{i=1}^{n} |y_i - w^T x_i| $$
This can be written as:
$$ \log(L(w)) = \sum_{i=1}^{n} \left( -\frac{|y_i - w^T x_i|}{b} \right) = \sum_{i=1}^{n} \left( -\frac{|w^T x_i - y_i|}{b} \right) $$

</details>