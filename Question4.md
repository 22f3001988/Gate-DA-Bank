For the Lloyd's algorithm, what would be the correct relationship among the following three quantities?

(1) $$ \sum_{i=1}^{n} \|x_i - \mu^{t}_{z_{i}^{t+1}}\|^2 $$
(2) $$ \sum_{i=1}^{n} \|x_i - \mu^{t}_{z_{i}^{t}}\|^2 $$
(3) $$ \sum_{i=1}^{n} \|x_i - \mu^{t+1}_{z_{i}^{t+1}}\|^2 $$

where $ \mu^{t}_{z_{i}} $ and $ \mu^{t+1}_{z_{i}} $ refer to means of the cluster to which point $x_i$ is assigned in iterations $t$ and $t+1$ respectively. $z_i^t$ denotes the cluster assignment for point $x_i$ at iteration $t$.

***

### OPTIONS:

- [ ] (1) > (2) > (3)
- [ ] (1) < (2) < (3)
- [ ] (3) < (1) < (2)
- [ ] (2) < (3) < (1)

<details>
<summary>Answer</summary>

- [ ] (1) > (2) > (3)
- [ ] (1) < (2) < (3)
- [x] (3) < (1) < (2)
- [ ] (2) < (3) < (1)

</details>

<details>
<summary>Solution</summary>

### Understanding Lloyd's Algorithm (K-Means)

Lloyd's algorithm, commonly known as the K-means algorithm, is an iterative method for partitioning a dataset into K distinct, non-overlapping clusters. The algorithm aims to minimize the **Within-Cluster Sum of Squares (WCSS)**, which is the sum of squared distances from each data point to the mean (centroid) of its assigned cluster. The objective function is:

$$ J = \sum_{i=1}^{n} \|x_i - \mu_{z_i}\|^2 $$

where $x_i$ is a data point, $z_i$ is the index of the cluster to which $x_i$ is assigned, and $\mu_{z_i}$ is the centroid of that cluster.

An iteration of Lloyd's algorithm consists of two main steps:
1.  **Assignment Step:** Each data point is assigned to the cluster whose centroid is nearest.
2.  **Update Step:** The centroids of the clusters are recalculated as the mean of all data points assigned to them.

The algorithm is guaranteed to converge because the WCSS is monotonically non-increasing with each step. Let's analyze the three given quantities in the context of one full iteration, moving from iteration $t$ to $t+1$.

### Interpreting the Quantities

Let's carefully interpret each quantity based on the standard notation for the K-means algorithm.
*   **Quantity (2):** $$ \sum_{i=1}^{n} \|x_i - \mu^{t}_{z_{i}^{t}}\|^2 $$
    This represents the WCSS at the end of iteration $t$ (or the beginning of iteration $t+1$). We are measuring the squared distance from each point $x_i$ to the centroid of its cluster from iteration $t$, denoted by $\mu^{t}_{z_{i}^{t}}$. Let's call this value $J_t$.

*   **Quantity (1):** $$ \sum_{i=1}^{n} \|x_i - \mu^{t}_{z_{i}^{t+1}}\|^2 $$
    This quantity is calculated after the **Assignment Step** of iteration $t+1$. In this step, each point $x_i$ is reassigned to the nearest centroid from the *previous* iteration, $\mu^t$. The new cluster assignment is $z_{i}^{t+1}$. We are measuring the sum of squared distances to the *old* centroids ($\mu^t$) based on the *new* assignments ($z_{i}^{t+1}$). Let's call this value $J_{t+1, assign}$.

*   **Quantity (3):** $$ \sum_{i=1}^{n} \|x_i - \mu^{t+1}_{z_{i}^{t+1}}\|^2 $$
    This quantity is calculated after the **Update Step** of iteration $t+1$. Based on the new assignments $z_{i}^{t+1}$, new centroids $\mu^{t+1}$ are computed. This expression represents the final WCSS for iteration $t+1$. Let's call this value $J_{t+1}$.

### Deriving the Relationship

1.  **Relationship between (2) and (1): The Assignment Step**

    In the assignment step of iteration $t+1$, each data point $x_i$ is assigned to the cluster with the closest centroid from iteration $t$. The new assignment $z_i^{t+1}$ is determined by:
    $$ z_i^{t+1} = \arg\min_{k} \|x_i - \mu_k^t\|^2 $$
    This definition implies that for any point $x_i$, the distance to its newly assigned centroid $\mu^t_{z_i^{t+1}}$ must be less than or equal to the distance to its old centroid $\mu^t_{z_i^t}$:
    $$ \|x_i - \mu^t_{z_i^{t+1}}\|^2 \leq \|x_i - \mu^t_{z_i^t}\|^2 $$
    Summing over all data points $i=1, \dots, n$:
    $$ \sum_{i=1}^{n} \|x_i - \mu^t_{z_i^{t+1}}\|^2 \leq \sum_{i=1}^{n} \|x_i - \mu^t_{z_i^t}\|^2 $$
    Therefore, we have **(1) ≤ (2)**. Assuming the algorithm has not yet converged, at least one point will be reassigned to a strictly closer centroid, making the inequality strict: **(1) < (2)**.

2.  **Relationship between (1) and (3): The Update Step**

    In the update step, the new centroid $\mu_k^{t+1}$ for each cluster $k$ is calculated as the mean of all points assigned to it. The mean is the point that minimizes the sum of squared Euclidean distances. Thus, for any cluster $k$:
    $$ \mu_k^{t+1} = \arg\min_{c} \sum_{i: z_i^{t+1}=k} \|x_i - c\|^2 $$
    This property means that the sum of squared distances to the new centroid $\mu_k^{t+1}$ is less than or equal to the sum of squared distances to any other point, including the old centroid $\mu_k^t$:
    $$ \sum_{i: z_i^{t+1}=k} \|x_i - \mu_k^{t+1}\|^2 \leq \sum_{i: z_i^{t+1}=k} \|x_i - \mu_k^t\|^2 $$
    Summing this inequality over all clusters $k=1, \dots, K$:
    $$ \sum_{k=1}^{K} \sum_{i: z_i^{t+1}=k} \|x_i - \mu_k^{t+1}\|^2 \leq \sum_{k=1}^{K} \sum_{i: z_i^{t+1}=k} \|x_i - \mu_k^t\|^2 $$
    The left side is exactly Quantity (3), and the right side is Quantity (1). Therefore, we have **(3) ≤ (1)**. If cluster assignments have changed, the centroids will move, making the inequality strict: **(3) < (1)**.

### Conclusion

By combining the two derived relationships, we get:
$$ (3) < (1) < (2) $$
This demonstrates that both the assignment and update steps of Lloyd's algorithm are guaranteed to decrease the WCSS objective function in every step, ensuring the algorithm's convergence.

</details>