# RNumPy

**日本語**: NumPy の主要部分だけを、依存なしの純 Rust で書き直した小さなライブラリ。pl2pl が Python の `numpy.*` 呼び出しを Rust(と RMojo)へ変換するときの行き先にする(対応表は `NUMPY-MAP.md`)。NumPy 本体は C 言語製なので、ソースを機械変換するのではなく「同じ名前・同じ動きの部品」を用意する方式。**限界**: float64 のみ、ビュー無し(切り出しはコピー)、乱数は NumPy と同じ値にならない、FFT・svd・eig 無し、BLAS との速度比較は未実施。
**English**: A small dependency-free pure-Rust rewrite of the core of NumPy. It is the target pl2pl maps Python `numpy.*` calls to (table in `NUMPY-MAP.md`). NumPy itself is C, so instead of translating its source we provide parts with the same names and behaviour. **Limits**: float64 only, no views (slices copy), random numbers differ from NumPy's streams, no FFT/svd/eig, not benchmarked against BLAS.

```rust
use rnumpy::{arange, linalg, Array};
let a = arange(0.0, 6.0, 1.0).reshape(&[2, 3]).unwrap();
let b = &a + &Array::from_vec(vec![10.0, 20.0, 30.0]);   // broadcasting
let c = a.dot(&a.t()).unwrap();                          // matmul
```
