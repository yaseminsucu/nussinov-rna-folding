# Nussinov RNA Folding

Team 9 micropresentation, CHEM 274B.
An Nguyen, Yasemin Sucu, Joann Sum, Nhi Bui.

## What the algorithm does

_Area A writes this section._

## How to run it

1. Install the requirements: `pip install -r requirements.txt`
2. Open `nussinov.ipynb` in Jupyter or VS Code and pick a Python kernel that has those packages.
3. Run the cells from top to bottom (Restart and Run All).
4. Section B prints the folded structure of the example `GGGAAAUCC`:
   pairs `[(0, 8), (1, 7), (2, 6)]` and structure `(((...)))`, followed by an arc diagram.
5. To try your own sequence, set `sequence = "..."` and
   `table = fill_nussinov_table(sequence)`, then rerun the cells in section B.

## Data and sources

_Area C writes this section._

## References

1. Nussinov R, Pieczenik G, Griggs JR, Kleitman DJ (1978). Algorithms for loop matchings. SIAM J. Appl. Math. 35(1):68–82. [doi:10.1137/0135006](https://doi.org/10.1137/0135006)
2. Nussinov R, Jacobson AB (1980). Fast algorithm for predicting the secondary structure of single-stranded RNA. PNAS 77(11):6309–6313. [doi:10.1073/pnas.77.11.6309](https://doi.org/10.1073/pnas.77.11.6309)

## Folder layout

- `nussinov.ipynb`: the notebook, one section per area
- `data/`: sample sequences
- `slides/`: the slide deck and its PDF
