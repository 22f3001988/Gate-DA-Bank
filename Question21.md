Gaussian kernel regression with parameter $\sigma^2 = 1/2$ was applied to the following dataset with two features:

$X = \begin{bmatrix} 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 \end{bmatrix} \quad y = [2.1, 1, 2, 1.2]^T$

The weight vector can be written as $w = X\alpha$. The vector $\alpha$ is given by $[1.4, -1.4, 2, 0]^T$ which is obtained as $(K)^{-1}y$, where $K$ is the kernel matrix.
What will be the prediction for point $[1, 1]^T$?

<details>
<summary>Answer</summary>
2
</details>

<details>
<summary>Solution</summary>
In kernel regression, the prediction for a new data point $x^*$ is given by the formula:
$$f(x^*) = \sum_{i=1}^{n} \alpha_i K(x_i, x^*)$$
where $x_i$ are the training data points, $K$ is the kernel function, and $\alpha = K^{-1}y$.

The problem specifies the Gaussian kernel (also known as the Radial Basis Function or RBF kernel), which is defined as:
$$K(u, v) = \exp\left(-\frac{\|u - v\|^2}{2\sigma^2}\right)$$

We are given the following information:
- The parameter $\sigma^2 = 1/2$. Therefore, $2\sigma^2 = 1$. The kernel function simplifies to $K(u, v) = \exp(-\|u - v\|^2)$.
- The training data points are the columns of matrix $X$:
  $x_1 = [1, 0]^T$
  $x_2 = [0, 1]^T$
  $x_3 = [1, 1]^T$
  $x_4 = [0, 0]^T$
- The coefficient vector $\alpha$ is given as $\alpha = [1.4, -1.4, 2, 0]^T$.
- The new point to predict is $x^* = [1, 1]^T$.

First, we must compute the kernel values $K(x_i, x^*)$ for each training point $x_i$ with the new point $x^*$.

1.  **For $x_1 = [1, 0]^T$**:
    $\|x_1 - x^*\|^2 = \|[1, 0]^T - [1, 1]^T\|^2 = \|[0, -1]^T\|^2 = 0^2 + (-1)^2 = 1$.
    $K(x_1, x^*) = \exp(-1)$.

2.  **For $x_2 = [0, 1]^T$**:
    $\|x_2 - x^*\|^2 = \|[0, 1]^T - [1, 1]^T\|^2 = \|[-1, 0]^T\|^2 = (-1)^2 + 0^2 = 1$.
    $K(x_2, x^*) = \exp(-1)$.

3.  **For $x_3 = [1, 1]^T$**:
    $\|x_3 - x^*\|^2 = \|[1, 1]^T - [1, 1]^T\|^2 = \|[0, 0]^T\|^2 = 0^2 + 0^2 = 0$.
    $K(x_3, x^*) = \exp(0) = 1$.

4.  **For $x_4 = [0, 0]^T$**:
    $\|x_4 - x^*\|^2 = \|[0, 0]^T - [1, 1]^T\|^2 = \|[-1, -1]^T\|^2 = (-1)^2 + (-1)^2 = 2$.
    $K(x_4, x^*) = \exp(-2)$.

Now, we can compute the final prediction using the formula $f(x^*) = \sum_{i=1}^{4} \alpha_i K(x_i, x^*)$:
$$f(x^*) = \alpha_1 K(x_1, x^*) + \alpha_2 K(x_2, x^*) + \alpha_3 K(x_3, x^*) + \alpha_4 K(x_4, x^*)$$
$$f(x^*) = (1.4) \cdot \exp(-1) + (-1.4) \cdot \exp(-1) + (2) \cdot 1 + (0) \cdot \exp(-2)$$
$$f(x^*) = 1.4e^{-1} - 1.4e^{-1} + 2 + 0$$
$$f(x^*) = 2$$

The prediction for the point $[1, 1]^T$ is 2.
</details>