# LU Decomposition

## What is it?

Factoring a matrix into $A = LU$: $U$ is the upper-triangular result of Gaussian elimination; $L$ is lower-triangular with 1s on the diagonal, holding the **multipliers** used during elimination.

## Why is it needed?

Elimination solves $Ax=b$ but repeats the work per new $b$. $LU$ records the elimination once — then each new $b$ costs just two triangular solves ($Ly=b$, $Ux=y$). Also the basis for determinants, inverses.

## How does it work? — the row-combination view

Key intuition: **$L$ is a recording of the exact row operations you used to simplify $A$ into $U$, played back in reverse.** $L \times U$ literally undoes the elimination subtractions to rebuild the original rows.

Elimination = *subtracting multiples of upper rows from lower rows*. For

$$A = \begin{pmatrix} 2 & 3 & 1 \\ 4 & 7 & 5 \\ -2 & 1 & 2 \end{pmatrix}$$

the rows of $U$ came out as:

- Row 1 of $U$ = Row 1 of $A$
- Row 2 of $U$ = Row 2 of $A$ − **2**(Row 1 of $U$)
- Row 3 of $U$ = Row 3 of $A$ − **(−1)**(Row 1 of $U$) − **4**(Row 2 of $U$)

To reconstruct $A$, rearrange — solve each for the row of $A$:

- Row 1 of $A$ = **1**(Row 1 of $U$)
- Row 2 of $A$ = **2**(Row 1 of $U$) + **1**(Row 2 of $U$)
- Row 3 of $A$ = **(−1)**(Row 1 of $U$) + **4**(Row 2 of $U$) + **1**(Row 3 of $U$)

The bold coefficients ARE the rows of $L$:

$$L = \begin{pmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -1 & 4 & 1 \end{pmatrix}$$

So $L \times U$ isn't magic — each row of the product says "row $i$ of $A$ = these combos of rows of $U$," which is exactly un-doing the subtractions.

## Important details

- Sign flip intuition: elimination subtracts $\ell_{ij} \cdot (\text{row } j)$ from row $i$; reconstruction *adds it back* — the multiplier stored in $L_{ij}$ is the same number, just read in the opposite direction.
- **Row view vs column view:** thinking "rows of the product = combos of rows of $U$" is often clearer than the column-picture — the multipliers fall out as literal row-recipes.
- Diagonal of $L$ is all 1s (Doolittle) — each row of $A$ needs its own row of $U$ exactly once.
- Pivoting (partial) gives $PA = LU$ — same idea with a row-permutation record on the side.

## Related concepts

- [[Trace via Elementwise Sum]] — same family of "matrix ops as sums of row/column combos"

## Projects / Journeys

## Sources

- Claude session — row-recipe walkthrough of $L \times U$ reconstruction

## Questions / Things to revisit

- Pivoting: where does $P$ come from and why is it needed for stability?
