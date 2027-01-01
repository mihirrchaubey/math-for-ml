# math-for-ml

The maths behind machine learning, worked out in small notebooks. Each one explains an
idea briefly, builds it with NumPy, and checks the result against a formula, a simulation
or a library function.

| Topic | Notebooks |
|---|---|
| Linear algebra | [matrix operations](01_linear_algebra/matrix_operations.ipynb), [eigenvalues and eigenvectors](01_linear_algebra/eigenvalues_eigenvectors.ipynb), [SVD](01_linear_algebra/svd.ipynb) |
| Probability and statistics | [probability simulations](02_probability_statistics/probability_simulations.ipynb), [distributions](02_probability_statistics/distributions.ipynb), [expectation and variance](02_probability_statistics/expectation_variance.ipynb) |
| Optimisation | [gradient descent](03_optimization/gradient_descent.ipynb), [convex optimisation](03_optimization/convex_optimization.ipynb), [Lagrange multipliers](03_optimization/lagrange_multipliers.ipynb) |
| Calculus | [chain rule](04_calculus/chain_rule.ipynb), [Jacobians and Hessians](04_calculus/jacobians_hessians.ipynb), [backpropagation](04_calculus/backpropagation.ipynb) |
| Graph theory | [adjacency matrices](05_graph_theory/adjacency_matrices.ipynb), [graph Laplacian](05_graph_theory/graph_laplacian.ipynb), [spectral graph theory](05_graph_theory/spectral_graph_theory.ipynb), [Dirichlet energy](05_graph_theory/dirichlet_energy.ipynb) |
| Graph neural networks | [GCN experiments](06_gnn_derivations/gcn/experiments.ipynb) on made-up graphs |

The outputs are saved, so the notebooks can be read on GitHub without running them.

## Running

```bash
pip install numpy matplotlib notebook
jupyter notebook
```

## Related

[gnn-from-scratch](https://github.com/mihirrchaubey/gnn-from-scratch) has the derivations
and code for GCN, GraphSAGE, GAT and message passing.

[when-do-gnn-help](https://github.com/mihirrchaubey/when-do-gnns-help)  Experiments comparing these models with an MLP on homophilous and heterophilous graphs are in
