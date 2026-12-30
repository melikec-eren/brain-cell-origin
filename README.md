# Brain cells by embryonic origin

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25788307.svg)](https://doi.org/10.5281/zenodo.25788307)

Does where a brain cell comes from predict how it spends its mitochondrial budget?

Status: finished. The answer is no, and it took four datasets and one embarrassing
detour to be sure of it.

## The idea

It is a tidy thought. Microglia come from the yolk sac, endothelial cells from mesoderm,
while neurons, astrocytes, oligodendrocytes and their precursors come from
neuroectoderm. Mural cells refuse to be tidy: in the forebrain most of them are neural
crest, elsewhere they are mesoderm. If a cell's origin leaves a lasting mark on its
metabolism, then cells that share an origin should still resemble each other in the
adult brain, however differently they end up earning a living. 

That is the kind of hypothesis that is pleasant to believe and worth trying to break.

## How it was measured

Within each cell type, a pathway is scored as the mean expression of its genes minus the
mean of every other measured MitoCarta gene. Then the grouping is put on trial: count
the pathways where a group of cell types sits entirely outside the range of all the
others, and see where that count ranks among every possible group of the same size.
Seven cell types give 21 pairs, so the best p this test can ever return is 0.048. It is
a blunt instrument, but an honest one.

## What actually happened

**Mouse, purified cell types.** The mesoderm pair separates 18 per cent of pathways and
comes sixth of ten. The strongest pairs ignore germ layers entirely: astrocyte with OPC,
and endothelial cell with myelinating oligodendrocyte. Not a promising start.

**Human, purified cell types.** 24 per cent, fourth of ten. Astrocyte sits happily
beside endothelial cell, which it has no business doing.

**Putting the two species side by side.** Each cell type's own profile is well conserved
across species, with rank correlations of 0.80 to 0.84. The rankings are not conserved
at all. The first principal component of the ten profiles takes 43 per cent of the
variance and sorts them perfectly by species, every mouse on one side, every human on
the other. Cell type only appears in the second component. So the elegant story I had
begun to tell about the mouse ordering was about the mouse, and I stopped telling it.

![Species separates the profiles more cleanly than cell type does](species_versus_cell_type.png)

**The vessel wall.** In a brain vascular atlas, pericytes turn out to be closest to
smooth muscle cells, rho 0.98, not to the endothelial cells they are wrapped around.
What divides pericytes from smooth muscle is the respiratory chain: smooth muscle is
higher on complex III subunits by 1.44, the TCA cycle by 1.29 and OXPHOS subunits by
1.10. A cell that contracts for a living builds itself accordingly. Function, not
ancestry.

**Single cell cortex and hippocampus.** Here I made the interesting mistake. I grouped
microglia, endothelial cells and mural cells together as mesoderm, which gave rank 7 of
35 and p = 0.200. Then I remembered that forebrain mural cells are mostly neural crest,
and this tissue is all forebrain, so they were sitting in the wrong germ layer. Regroup
to microglia and endothelial cells alone and the pair separates 29 of 82 pathways, rank
1 of 21, p = 0.048.

A result at last. It was also a result I had reached by changing the grouping after the
first one failed, which is the standard recipe for a false positive, so it could not be
left standing on its own.

**The test I wrote down before looking.** Written out in full, then run once on a fourth
dataset. Mouse frontal cortex metacells: 12 of 89 pathways, rank 6 of 21, p = 0.286. Not
confirmed. The tidy thought does not survive.

![Rank of the mesoderm pair across four datasets](origin_test_across_datasets.png)

## The test, exactly as written before the data were loaded

- Data: an independent mouse brain dataset with mural cells, microglia, endothelial
  cells, neurons, astrocytes, oligodendrocytes and OPCs.
- Group tested: microglia and endothelial cells against the other five. No substitutions
  afterwards.
- Statistic: pathways where the pair sits entirely outside the range of the rest.
- Test: rank among all 21 pairs, tie-inclusive exact p = rank / 21.
- Decision: p at or below 0.05 confirms, otherwise it does not.
- Scoring: the same function, pathways with at least 8 genes present and at least 80
  comparison genes.
- One run. Neither the threshold nor the cell type list to be adjusted afterwards.

## Where this leaves it

Embryonic origin does not organise the mitochondrial programme of brain cells. Four
datasets, one positive result, and that one did not replicate under a test written in
advance. What does organise the programme, at least inside the vessel wall, is the work
the cell does. And across species, the species difference is larger than the differences
between cell types, which should make anyone cautious about ranking cell types in a
single animal and calling it biology.

## Things I got wrong

I put forebrain mural cells in the mesoderm group, when most of them are neural crest.
The data noticed before I did.

I redefined the group after a negative result and briefly treated the new p value as
though I had planned it all along. The pre-specified replication exists because of that,
and it is the most useful thing in this repository.

I started reading an axis out of the mouse ordering before checking it in human. It is
not there in human.

## Still open

Pericyte origin cannot be settled without regional annotation, so neural crest and
mesoderm pericytes are pooled here and the most interesting cell in the question is the
one we can least resolve.

The competitive score depends on which cell types are in the comparison set, which is
the likeliest reason the same pair comes sixth in one dataset and first in another. A
score that does not depend on the panel would decide this properly.

Metacells and pseudobulk give no within-type error, so none of these scores carries a
confidence interval.

## Method

Counts were normalised to counts per million and log transformed. Cell types in the
single cell and metacell datasets were assigned from canonical markers rather than from
published labels, and the marker evidence is printed in the notebook so it can be
disagreed with. Clustering used principal components followed by k-means. Pathway
definitions come from MitoCarta 3.0 (mouse).

## Code

The scoring, the nulls and the power calculations come from [mitoscore](https://github.com/melikec-eren/mitoscore), a small tested package pulled out of this work.

## Public data
- Mouse brain purified cell types: GEO GSE52564
- Human brain purified cell types: GEO GSE73721
- Mouse cortex and hippocampus, single cell: GEO GSE60361
- Mouse brain atlas metacells: GEO GSE116470
- Mouse brain vasculature: GEO GSE98816
- MitoCarta 3.0, Broad Institute

## Related

The pathway score and the exact grouping test come from microglia-mitochondria and
microglia-evolution.

## Author

Melike Cansel Eren, ORCID 0000-0001-8629-6145
