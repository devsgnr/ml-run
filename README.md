## Machine Learning Run (Small Experiments & First Principles)

A hands-on repository dedicated to mastering the mathematical and algorithmic first principles behind machine learning and deep learning (neural networks). Rather than treating neural network operations as black-box abstractions, this repo focuses on translating core theory into explicit, 1-to-1 implementations from scratch in Python and NumPy—learning by doing and verifying every concept in code.

---

#### 01. Linear Algebra Foundations in NumPy

Building a direct geometric and programmatic bridge between matrix algebra and neural network weight transformations ($Wx$):

- **Weight Matrices, Linear Independence & Invertibility:** Modeled $Wx$ column-by-column as a linear combination of basis vectors ($Wx = x_1 w_1 + x_2 w_2$). Verified how linearly independent columns span the full 2D output space ($\det(W) \neq 0$, allowing exact input recovery via $W^{-1}y$), whereas linearly dependent columns collapse 2D space onto a 1D line ($\det(W) = 0$, resulting in a singular matrix).
- **Orthogonal Transformations & Norm Preservation:** Verified how orthogonal matrices ($A^\top A = I$) act as rigid rotations or reflections that preserve vector length ($\|Ax\|_2 = \|x\|_2$) and invert directly through their transpose ($A^{-1} = A^\top$).
- **Symmetric Matrices & Eigendecomposition:** Used `np.linalg.eigh` on symmetric matrices ($S^\top = S$) to extract perpendicular stretch axes (eigenvectors) and stretch factors (eigenvalues), confirming $Sv = \lambda v$.
- **Singular Value Decomposition (SVD) & Controlled Collapse:** Decomposed general asymmetric weight matrices into three geometric stages ($W = U\Sigma V^\top$ via `np.linalg.svd`): an input rotation ($V^\top$), an axis-aligned stretch ($\Sigma$), and an output rotation ($U$). Established that a square matrix is invertible if and only if every singular value in $\Sigma$ is non-zero, and demonstrated that zeroing out the smallest singular value ($\sigma_2 = 0$) locks the matrix columns onto a single ratio and induces controlled dimensional collapse ($\det(W) \approx 0$).

---

### Getting Started

Want to join me in learning and having fun? Follow the simple steps below to get started. For `pip` users, you can create your environment by running the following command (making sure `pip` is installed on your machine first):

```bash
$ pip install -r ./_pip/requirements.txt
```

---

Current Experiments

- Titanic - Machine Learning for Disaster [here](https://github.com/devsgnr/ml-run/tree/main/%40titanic)
