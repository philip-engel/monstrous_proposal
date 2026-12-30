# Computer code for the root stratum census

**Philip Engel and Eduard Looijenga**  
Ancillary files for *Allcock's Monstrous Proposal* (2026)

These five SageMath notebooks reproduce the census of root loci in
Appendix A and the finite calculations in §4. For the full census and
the gluing matrices, open the [last two cells of Notebook 3](03_Cusps.ipynb).
For the eleven affine layers in Table 1, see [Notebook 5](05_Affine_filtration.ipynb).
All notebooks include their computed output.

## Guide to the calculations

| Notebook | Paper | Calculation | Output |
| :-- | :-- | :-- | :-- |
| [1. Gluing codes](01_Gluing_codes.ipynb) | A.1–A.3 | Enumerate admissible codes up to monomial equivalence and apply the primitive embedding criterion. | [188 root loci](data/root_loci.json) |
| [2. Incidences](02_Incidences.ipynb) | A.4 | Compute the stabilizer orbits of irreducible factors, replace a factor, and recover the code after saturation. | [550 orbits of flags](data/flags.json) |
| [3. Cusps](03_Cusps.ipynb) | A.5 | Enumerate cyclic extensions in rank 12 and propagate cusp incidences to lower ranks. Display both appendix tables. | [296 incidences and the cusp codes](data/cusps.json) |
| [4. Heegner divisors](04_Heegner_divisors.ipynb) | §§4.3–4.4 | Evaluate the neighbor counts and enumerate the short vectors entering the orders of the distinguished divisors. | [12 order triples and 10 excluded flags](data/divisor_orders.json) |
| [5. Affine filtration](05_Affine_filtration.ipynb) | §§4.2–4.5 | Construct the filtration, take successive differences, and check the lists in the interior and at the cusps. | [11 layers and the compatibility calculations](data/affine_layers.json) |

The notebooks use the mathematical reductions proved in the paper. In
particular the primitive embedding theorem, the local factor replacements,
the formula for the number of neighbors and the choice of coefficients of
the distinguished divisors are inputs. The enumeration starts from the
zero code. Neither manuscript tables nor external data files are needed
to generate the five JSON files.

## Running the notebooks

Use Jupyter with the **SageMath** kernel. The computations were tested
with SageMath 10.9 and its bundled NumPy. The first code cell disables
Sage's preparser for the session, so the subsequent cells use Python
syntax. Each notebook imports its own dependencies.

1. Open Jupyter in the directory containing these notebooks.
2. Run the notebooks in numerical order, using **Restart Kernel and Run
   All Cells** for each. Notebook 1 creates the `data/` directory if it
   is absent. Each notebook replaces just its own JSON file.
3. To run one notebook separately, leave the supplied data files in place.
   Notebook 1 has no prerequisites. Notebook 2 needs 1, Notebooks 3 and 4
   need 1 and 2, and Notebook 5 needs all four.

To regenerate everything from scratch while keeping the original files,
copy the five notebooks alone to an empty directory. Run them there and
compare the resulting `data/` directory with the supplied one. The
enumeration in Notebook 1 accounts for most of the running time.
On the test machine the full calculation took about two minutes,
including kernel startup.

## Reading the data

Labels such as `10.30` are **strings**. The part before the point is
the rank of the root normal. The label `0.01` denotes the whole ball
quotient. For a flag $M\subset P$, the corresponding root loci satisfy
$D_P\subset D_M$.

* `root_loci.json` gives the multiplicities `r` in the order
  $(r_1,r_2,r_3,r_4)$, discriminant dimensions `a` in the order
  $(a_3,a_4)$, and generator rows `C3`, `C4`. An empty list is the zero
  code. The ternary coordinates of type $\mathbf L_1$ precede those of
  type $\mathbf L_3$. The quaternary digits $0,1,2,3$ denote
  $0,1,\zeta_3,\zeta_3^2$.
* In `flags.json`, `factor` and `index` specify a factor of $R(P)$.
  The index starts at zero among the factors of that type. Replacing it
  by the types listed in `replacement` and saturating gives $M$.
  The empty list means deletion. For example, `[1, 1]` denotes
  $2\mathbf L_1$.
* `cusps.json` records the cusp labels on each closure and the codes of
  the four cusp lattices with roots. In Notebook 3, `census_table(10)`
  and `code_table(10)` display just the rank-10 rows.
* In `divisor_orders.json`, `n` is recorded where the formula in §4.4
  applies. The `phi` rows give the two counts determining positivity.
  Their difference counts summands containing the wall in their support
  and need not equal the order. The `xi` rows give the four counts $p_L(M),p_L(P),q_L(M),q_L(P)$
  and the three orders in the paper. The list `excluded` gives the
  flags where the order of $E_M$ is zero.
* In `affine_layers.json`, `components` lists the labels in
  $\mathcal S_r$, while `strata` lists **all** open strata in
  $\mathcal A_r$. For example, $8.05$ is a stratum in layer 7.
  The field `terminal` describes $\overline K$. The fields `interior`
  and `cusp_cases` record the finite tests in §4.5, including the
  rank-10 interior cases omitted from the printed list.

## Citation and license

Philip Engel and Eduard Looijenga, *Computer code for the root stratum
census* (2026). Ancillary files, *Allcock's Monstrous Proposal*.
See [CITATION.cff](CITATION.cff).

The authors release the notebooks, code, data and documentation under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE).
