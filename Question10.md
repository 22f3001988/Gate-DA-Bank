Based on the above data, answer the given subquestions.

A k-means++ algorithm with k = 3 is applied on the following 2D points:
(0, 1), (1, 0), (1, 2), (2, 1), (2, 3), (2, 4), (3, 2)

First cluster mean $\mu_1^0$ is chosen as (2, 1).
Suppose the point with the highest score is chosen as the 2nd cluster mean $\mu_2^0$.

Which point has the lowest probability of being chosen as the 3rd cluster mean? Use squared distance to calculate the scores.

**OPTIONS :**
- [ ] (1,0)
- [ ] (2,3)
- [ ] (3,2)
- [ ] (1,2)

<details>
<summary>Answer</summary>

- [ ] (1,0)
- [x] (2,3)
- [ ] (3,2)
- [ ] (1,2)

</details>

<details>
<summary>Solution</summary>

### K-Means++ Centroid Selection Probability
In the K-Means++ algorithm, after the initial centroid is chosen, subsequent centroids are selected from the remaining data points with a probability proportional to their squared distance from the nearest existing centroid. Let D(x)² be the squared distance of a point *x* to its closest centroid among the ones already selected. The probability of choosing *x* as the next centroid is given by:

P(x) = D(x)² / Σ D(xᵢ)²

where the summation is over all data points xᵢ not yet chosen as centroids. Consequently, the point with the lowest probability of being chosen is the one with the smallest D(x)² value, or the "score".

### Step-by-Step Solution

1.  **Identify the Existing Centroids:**
    From the problem statement and the previous subquestion, the first two centroids are:
    *   $\mu_1^0$ = (2, 1)
    *   $\mu_2^0$ = (2, 4)

2.  **Define the Candidate Points:**
    The remaining data points that are candidates for the third centroid (μ₃⁰) are:
    {(0, 1), (1, 0), (1, 2), (2, 3), (3, 2)}

3.  **Calculate the Score for Each Candidate Point:**
    For each candidate point, we must first calculate its squared Euclidean distance to both existing centroids, $\mu_1^0$ and $\mu_2^0$. The score for the point, D(x)², is the *minimum* of these two squared distances.

    *   **For point (0, 1):**
        *   Squared Distance from $\mu_1^0$ = (0 - 2)² + (1 - 1)² = 4 + 0 = 4
        *   Squared Distance from $\mu_2^0$ = (0 - 2)² + (1 - 4)² = 4 + 9 = 13
        *   Score D(x)² = min(4, 13) = 4

    *   **For point (1, 0):**
        *   Squared Distance from $\mu_1^0$ = (1 - 2)² + (0 - 1)² = 1 + 1 = 2
        *   Squared Distance from $\mu_2^0$ = (1 - 2)² + (0 - 4)² = 1 + 16 = 17
        *   Score D(x)² = min(2, 17) = 2

    *   **For point (1, 2):**
        *   Squared Distance from $\mu_1^0$ = (1 - 2)² + (2 - 1)² = 1 + 1 = 2
        *   Squared Distance from $\mu_2^0$ = (1 - 2)² + (2 - 4)² = 1 + 4 = 5
        *   Score D(x)² = min(2, 5) = 2

    *   **For point (2, 3):**
        *   Squared Distance from $\mu_1^0$ = (2 - 2)² + (3 - 1)² = 0 + 4 = 4
        *   Squared Distance from $\mu_2^0$ = (2 - 2)² + (3 - 4)² = 0 + 1 = 1
        *   Score D(x)² = min(4, 1) = 1

    *   **For point (3, 2):**
        *   Squared Distance from $\mu_1^0$ = (3 - 2)² + (2 - 1)² = 1 + 1 = 2
        *   Squared Distance from $\mu_2^0$ = (3 - 2)² + (2 - 4)² = 1 + 4 = 5
        *   Score D(x)² = min(2, 5) = 2

4.  **Identify the Point with the Lowest Score:**
    We summarize the calculated scores for all candidate points:

| Candidate Point | Score (D(x)²) |
| :--- | :--- |
| (0, 1) | 4 |
| (1, 0) | 2 |
| (1, 2) | 2 |
| **(2, 3)** | **1 (Minimum)** |
| (3, 2) | 2 |

    The lowest score is 1, which corresponds to the point (2, 3). This point has the smallest squared distance to its nearest existing centroid and therefore has the lowest probability of being selected as the third centroid.

</details>