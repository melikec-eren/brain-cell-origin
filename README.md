# Brain cells by embryonic origin

Does where a brain cell comes from predict how it spends its mitochondrial budget?

Status: complete. The answer is no. One dataset appeared to support the idea, and a
pre-specified replication did not confirm it.

## The question

Microglia derive from yolk sac mesoderm. Endothelial cells are mesoderm. Neurons,
astrocytes, oligodendrocytes and their precursors are neuroectoderm. Mural cells are
mixed: in the forebrain a large share derive from the neural crest, elsewhere from
mesoderm. If embryonic origin leaves a lasting mark on metabolism, cells that share an
origin should share a mitochondrial profile, even when they sit in different niches and
do different work.

## The measure

Each pathway is scored within a cell type as the mean expression of its genes minus the
mean of all other measured MitoCarta genes. The grouping is then tested by exact
permutation: count the pathways where a group of cell types sits entirely outside the
range of all the others, and rank that count among every possible group of the same
size. With seven cell types there are 21 pairs, so the smallest attainable p is 0.048.

## What happened, in order

**Mouse, purified cell types.** The mesoderm pair separates 18 per cent of pathways,
sixth of ten pairs. The strongest pairings cross origin: astrocyte with OPC, and
endothelial cell with myelinating oligodendrocyte.

**Human, purified cell types.** 24 per cent, fourth of ten. Astrocyte with endothelial
cell is among the strongest pairs.

**Across the two species.** Each cell type's own profile is well conserved, with rank
correlations between 0.80 and 0.84. The rankings are not. The first principal component
of the ten combined profiles explains 43 per cent of the variance and separates the two
species completely, with every mouse sample on one side and every human sample on the
other. Cell type appears only in the second component. The finer orderings within one
species therefore carry no weight, and an interpretation drawn from the mouse ordering
was withdrawn.

**The vessel wall.** In a brain vascular atlas, pericytes are closest to smooth muscle
cells (rho 0.98) rather than to endothelial cells. What separates pericytes from smooth
muscle is the respiratory chain: smooth muscle scores higher on complex III subunits by
1.44, on the TCA cycle by 1.29 and on OXPHOS subunits by 1.10. A contractile cell is
built for oxidative work. Function, not origin.

**Single cell cortex and hippocampus.** The first test grouped microglia, endothelial
cells and mural cells together as mesoderm, and gave rank 7 of 35, p = 0.200. That
grouping was wrong for this tissue, because forebrain mural cells are largely neural
crest derived and belong on the ectoderm side. Regrouped as microglia and endothelial
cells alone, the pair separates 29 of 82 pathways and ranks first of 21, p = 0.048. A
positive result, but reached after the first grouping failed, which is how false
positives are made.

**Pre-specified replication.** The test below was written out before the fourth dataset
was touched. In mouse frontal cortex metacells the pair separates 12 of 89 pathways and
ranks sixth of 21, p = 0.286. Not confirmed.

![Rank of the mesoderm pair across four datasets](origin_test_across_datasets.png)

## The pre-specified test, as written before the data were loaded

- Data: an independent mouse brain dataset containing mural cells, microglia,
  endothelial cells, neurons, astrocytes, oligodendrocytes and OPCs.
- Group tested: microglia and endothelial cells, against the other five. No other
  grouping to be substituted afterwards.
- Statistic: the number of MitoCarta pathways where the pair sits entirely outside the
  range of the rest.
- Test: rank that count among all 21 pairs, tie-inclusive exact p = rank / 21.
- Decision: p at or below 0.05 confirms; otherwise not confirmed.
- Scoring: the same function, pathways with at least 8 genes present and at least 80
  comparison genes.
- One run. Neither the threshold nor the cell type list to be changed afterwards.

## Conclusion

Across four datasets, embryonic origin does not organise the mitochondrial pathway
profile of brain cells. What does organise it, at least within the vessel wall, is what
the cell has to do. Beyond that, species differences outweigh cell type differences in
these data, which limits how far any cross-species ordering can be pushed.

## What I got wrong

Grouping forebrain mural cells with mesoderm, when most of them are neural crest.

Redefining the group after a negative result and then reading the new p value as though
it had been planned. The pre-specified replication exists because of this.

Reading an axis out of the mouse ordering before checking whether the ordering holds in
human. It does not.

## Open questions

Pericyte origin cannot be resolved without regional annotation, so neural crest and
mesoderm pericytes are pooled here.

The competitive score depends on which cell types are in the comparison set, which is
the most likely reason the same pair ranks sixth in one dataset and first in another. A
score that does not depend on the panel would settle this.

Metacells and pseudobulk profiles carry no within-type error, so no confidence interval
is available for any single score.

## Method

Counts were normalised to counts per million and log transformed. Cell types in the
single cell and metacell datasets were assigned from canonical markers rather than from
published labels, and the marker evidence is printed in the notebook. Clustering used
principal components followed by k-means. Pathway definitions come from MitoCarta 3.0
(mouse).

## Public data

Mouse brain purified cell types: GEO GSE52564
Human brain purified cell types: GEO GSE73721
Mouse cortex and hippocampus, single cell: GEO GSE60361
Mouse brain atlas metacells: GEO GSE116470
Mouse brain vasculature: GEO GSE98816
MitoCarta 3.0, Broad Institute

## Related

The pathway score and the exact grouping test were developed in microglia-mitochondria
and microglia-evolution.

## Author

Melike Cansel Eren, ORCID 0000-0001-8629-6145
