# Numerical Optimization: Gradient Descent and Newton's Method

This project compares Gradient Descent and Newton's Method on quadratic functions and the Rosenbrock function. It examines how learning rates and curvature affect convergence, and how the two methods perform on different objective functions. Both algorithms are implemented in Python.

## Project Files

- [View Jupyter Notebook](./numerical_optimization.ipynb)
- [View Rosenbrock Optimization Paths](./figures/rosenbrock_paths.png)
- [View Rosenbrock Convergence Plot](./figures/rosenbrock_convergence.png)
- [View Requirements](./requirements.txt)

[Open Notebook in Google Colab](https://colab.research.google.com/github/Cameron-S-Anderson/numerical-optimization-study/blob/main/numerical_optimization.ipynb)

## Overview

The notebook covers the mathematical background and derivation of both methods, followed by four experiments:

1. **Learning Rate:** How different learning rates affect the convergence of Gradient Descent.
2. **Condition Number and Gradient Descent:** How changes in curvature affect convergence, using the optimal fixed learning rate for each quadratic function.
3. **Condition Number and Newton's Method:** How Newton's Method performs on quadratic functions with different condition numbers.
4. **Rosenbrock Function:** A comparison of both methods on a nonlinear objective function, including their convergence and optimization paths.

## Selected Results

| Experiment | Result |
|---|---|
| Gradient Descent, learning rate 0.2 | 32 iterations |
| Gradient Descent, condition number 50 | 461 iterations |
| Newton's Method on quadratic functions | 1 iteration for each condition number tested |
| Gradient Descent on Rosenbrock | 32,076 iterations |
| Newton's Method on Rosenbrock | 6 iterations |

For the Rosenbrock comparison, both methods started at \((-1.2, 1)\) with a gradient tolerance of \(10^{-6}\). Gradient Descent used a fixed learning rate of 0.001.

The difference between the methods is particularly noticeable on the Rosenbrock function. Gradient Descent took 32,076 iterations to converge, compared with 6 for Newton's Method. However, Newton's Method involves additional calculations at each iteration, so the iteration counts alone do not establish which method is computationally faster.

## Visualizations

### Optimization Paths on the Rosenbrock Function

[![Rosenbrock Optimization Paths](./figures/rosenbrock_paths.png)](./figures/rosenbrock_paths.png)

[View full-size image](./figures/rosenbrock_paths.png)

### Convergence Comparison

[![Rosenbrock Convergence](./figures/rosenbrock_convergence.png)](./figures/rosenbrock_convergence.png)

[View full-size image](./figures/rosenbrock_convergence.png)

## Technologies

- Python
- NumPy
- Matplotlib
- Google Colab

## Running the Notebook

The notebook can be opened in Google Colab or run locally using Jupyter.

Install the required packages with:

```bash
pip install -r requirements.txt
```

Run the notebook cells in order to reproduce the experiments and generate the figures.

## Limitations

The experiments are limited to a small selection of two-dimensional objective functions. For the Rosenbrock comparison, Gradient Descent uses a fixed learning rate that was not established to be optimal.

Execution time was not measured. As a result, the comparison does not establish which method has the lower total computational cost.

## References

- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature, 585*, 357–362. https://doi.org/10.1038/s41586-020-2649-2
- Matplotlib Development Team. (n.d.). *Matplotlib documentation*. https://matplotlib.org/stable/
- Nocedal, J., & Wright, S. J. (2006). *Numerical Optimization* (2nd ed.). Springer.
