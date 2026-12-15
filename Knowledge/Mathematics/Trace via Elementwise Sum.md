# Trace via Elementwise Sum

## What is it?

The identity `np.sum(A * B.T) == trace(A @ B)` — the trace of a matrix product can be computed without ever forming the product, using only an element-wise multiply and a sum.

$$\operatorname{tr}(AB) = \sum_{i,k} A_{ik}\, B_{ki} = \sum_{i,k} A_{ik}\, (B^\top)_{ik}$$

## Why is it needed?

- `A @ B` computes all $m^2$ entries ($m^2 \cdot n$ multiplies) then trace throws away all but the $m$ diagonal ones.
- `A * B.T` computes only the $m \cdot n$ products that actually contribute — and skips allocating the $(m \times m)$ intermediate.

## Worked example: $A$ is $(2,3)$, $B$ is $(3,2)$

$$A = \begin{bmatrix} a_{00} & a_{01} & a_{02} \\ a_{10} & a_{11} & a_{12} \end{bmatrix} \qquad B = \begin{bmatrix} b_{00} & b_{01} \\ b_{10} & b_{11} \\ b_{20} & b_{21} \end{bmatrix}$$

`trace(A @ B)` sums only the diagonal of the $(2,2)$ product:

- $(AB)_{00} = a_{00}b_{00} + a_{01}b_{10} + a_{02}b_{20}$ (row 0 of A · **column 0** of B)
- $(AB)_{11} = a_{10}b_{01} + a_{11}b_{11} + a_{12}b_{21}$ (row 1 of A · **column 1** of B)

Every entry of B appears exactly once across the two diagonal terms.

Now `B.T` is $(2,3)$ with $(B^\top)_{ik} = B_{ki}$:

$$A \odot B^\top = \begin{bmatrix} a_{00}b_{00} & a_{01}b_{10} & a_{02}b_{20} \\ a_{10}b_{01} & a_{11}b_{11} & a_{12}b_{21} \end{bmatrix}$$

`np.sum` of all 6 entries = **exactly the same sum** — transposing just lays B's columns out as rows so the element-wise multiply lines up.

## The general proof

$$(AB)_{ii} = \sum_k A_{ik}B_{ki} \implies \operatorname{tr}(AB) = \sum_i \sum_k A_{ik}B_{ki} = \sum_i \sum_k A_{ik}(B^\top)_{ik}$$

That double sum over $(i,k)$ *is* `sum(A * B.T)`.

## Important details

- Transpose is metadata-free in NumPy (a view) — `B.T` costs nothing; `*` and `sum` do the real work.
- The pattern generalizes: Frobenius inner product $\langle A, B^\top \rangle_F = \operatorname{tr}(AB)$ — trace of product IS the matrix inner product.

## Related concepts

## Projects / Journeys

## Sources

- Claude session — index-by-index trace of the identity

## Questions / Things to revisit

- When does this appear in ML? (Frobenius norms, trace tricks in matrix calculus)
