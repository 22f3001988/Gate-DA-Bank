Based on the above data, answer the given subquestions.

Consider the following dataset with feature vector **x** and label *y*:

| **x** | *y* |
| :--- | :-: |
| [4 1]<sup>T</sup> | 2 |
| [2 8]<sup>T</sup> | -14 |
| [1 4]<sup>T</sup> | -7 |
| [3 2]<sup>T</sup> | -1 |

Find the mean squared error for the training dataset.

<details>
<summary>Answer</summary>
0
</details>

<details>
<summary>Solution</summary>

### Calculating the Mean Squared Error (MSE)

The Mean Squared Error is a common metric used to measure the average squared difference between the estimated values and the actual value. The formula for MSE is:

$MSE = \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y}_i)^2$

where:
- *N* is the number of data points (in this case, N=4).
- *y<sub>i</sub>* is the actual label for the i-th data point.
- *ŷ<sub>i</sub>* is the predicted label for the i-th data point.

From the previous subquestion, the fitted linear regression model is:
*ŷ* = *x*<sub>1</sub> - 2*x*<sub>2</sub>

We now calculate the predicted value (*ŷ*) for each data point in the training set and then find the squared error.

**1. Calculate Predictions and Errors:**

| **x** = [x<sub>1</sub> x<sub>2</sub>]<sup>T</sup> | Actual *y* | Predicted *ŷ* = x<sub>1</sub> - 2x<sub>2</sub> | Error (*y* - *ŷ*) | Squared Error (*y* - *ŷ*)<sup>2</sup> |
| :--- | :-: | :--- | :-: | :---: |
| [4 1]<sup>T</sup> | 2 | 4 - 2(1) = 2 | 2 - 2 = 0 | 0<sup>2</sup> = 0 |
| [2 8]<sup>T</sup> | -14 | 2 - 2(8) = -14 | -14 - (-14) = 0 | 0<sup>2</sup> = 0 |
| [1 4]<sup>T</sup> | -7 | 1 - 2(4) = -7 | -7 - (-7) = 0 | 0<sup>2</sup> = 0 |
| [3 2]<sup>T</sup> | -1 | 3 - 2(2) = -1 | -1 - (-1) = 0 | 0<sup>2</sup> = 0 |

**2. Calculate the Sum of Squared Errors (SSE):**

The Sum of Squared Errors is the sum of the last column:
SSE = 0 + 0 + 0 + 0 = 0

**3. Calculate the Mean Squared Error (MSE):**

$MSE = \frac{SSE}{N} = \frac{0}{4} = 0$

The mean squared error for the training dataset is 0. This indicates that the linear model perfectly fits all the training data points.

</details>