# numpy → RNumPy mapping (for pl2pl) / numpy → RNumPy 対応表

Status: **Implemented** = exists in RNumPy 0.1.0 with a unit test. Everything not listed is **not supported** (pl2pl must report it, not guess).
状態: **実装済み** = RNumPy 0.1.0 にあり単体テストあり。載っていないものは**未対応**(pl2pl は推測せず報告すること)。

| Python | Rust (rnumpy) | Status |
|---|---|---|
| `np.zeros(shape)` / `np.ones(shape)` / `np.full(shape, v)` | `zeros(&[..])` / `ones(&[..])` / `full(&[..], v)` | Implemented |
| `np.eye(n)` | `eye(n)` | Implemented |
| `np.arange(a, b, s)` | `arange(a, b, s)` | Implemented |
| `np.linspace(a, b, n)` | `linspace(a, b, n)` | Implemented |
| `np.array([...])` / 2-D list | `Array::from_vec(..)` / `Array::from_rows(..)` | Implemented |
| `a.shape`, `a.ndim`, `a.size` | `a.shape()`, `a.ndim()`, `a.len()` | Implemented |
| `a.reshape(..)` (`-1` = infer) | `a.reshape(&[.., usize::MAX])` | Implemented |
| `a.T`, `a.flatten()` | `a.t()` (1-D/2-D), `a.flatten()` | Implemented |
| `a[i, j]` / `a[i]` / `a[:, j]` | `a.get(&[i, j])` / `a.row(i)` / `a.col(j)` (copies, no views) | Implemented |
| `a + b`, `a - b`, `a * b`, `a / b` (with broadcasting), scalar forms | `&a + &b` etc., `&a * 2.0` | Implemented |
| `np.abs`, `np.sqrt`, `np.exp`, `np.log`, `np.tanh`, `np.sign`, `np.clip`, `a ** n` | `.abs() .sqrt() .exp() .ln() .tanh() .sign() .clip(lo,hi) .powi(n)` | Implemented |
| `a.sum()`, `a.mean()`, `a.std()`, `a.max()`, `a.min()`, `a.argmax()`, `a.argmin()` | same names | Implemented |
| `a.sum(axis=k)`, `a.mean(axis=k)`, `a.max(axis=k)` | `sum_axis(k)`, `mean_axis(k)`, `max_axis(k)` | Implemented |
| `a @ b`, `np.dot`, `np.matmul` (1-D/2-D) | `a.dot(&b)?` (threaded for large) | Implemented |
| `np.linalg.solve / inv / det` | `linalg::solve / inv / det` | Implemented |
| `np.random.uniform / normal` (+ `seed`) | `random::Rng::seed(s).uniform(..) / .normal(..)` — **different random stream than NumPy** | Implemented (not stream-compatible) |
| dtypes other than float64, complex, `np.fft`, fancy/boolean indexing, views, `np.where`, `np.concatenate`, `np.einsum`, `np.linalg.svd/eig` | — | **Not supported** |
