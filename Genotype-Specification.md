
# Introduction

This document describes the logic used by _gnomic_ to compute full inherited genotypes from differential genotypes.

# General Rules (DRAFT)

* Mutations are applied sequentially from left to right.
* A genotype with a parent genotype is functionally equivalent to a genotype without a parent genotype but with all the changes from the other genotype applied first.

# ...



# Insertion followed by deletion and vice versa (DRAFT)

Two inverse insertion and deletion mutations result in a return to the original state. If one or both of the mutations are applied with the multiple flag, the change resolution becomes more complex.

| Change 1 | Change 2 | Effect |
|----------|----------|--------|
| +A       |          | +A     |
| -A       |          | -A     |
| +A       | -A       |        |
| -A       | +A       |        |
| B>A      |        | B>A |
| +B     | B>A      | A |
| -B     | B>A      | 'B>A' or '' **[ambiguous; potentially invalid; needs review]** |
| +B     | B>>A      | B>>A |
| -B     | B>>A      | 'B>>A' or '' **[ambiguous; potentially invalid; needs review]**  |
| -A       | ++A      | ++A **[provisional]** |
| +A       | --A      | --A **[provisional]** |
| --A       | +A      | +A |
| ++A       | -A      | **[ambiguous; invalid; needs review]**  |
| --A       | ++A      | ++A **[provisional]** |
| ++A       | --A      | **[provisional]** |

# Repeated integrative changes without locus (DRAFT)

Repeated changes such as `+A, +A` or `-A -A` are ambiguous and may be invalid, raising an exception. **[needs review]**

# Mutation Loci (DRAFT) 

Each integrative mutation may optionally have a locus. (Mutations that insert plasmids or set a phenotype are non-integrative and may not have a locus).

A locus acts as a namespace controlling interactions between mutations. 

Consider these examples:

* `A>B B>C`: The loci of the two mutations in this genotype are identical as they are both `None`. Therefore, both mutations are allowed to interact with each other and the final genotype becomes `A>C`. **[potentially ambiguous; needs review]**
* `A>B B>>C`: The loci of the two mutations in this genotype are identical as they are both `None`. Therefore, both mutations are allowed to interact with each other. As the second mutation is a multiple insertion mutation, it is also applied on its own. The final genotype becomes `A>C A>>C`. **[potentially ambiguous; needs review]**
* `A@locus-1>B B@locus-2>C`: Since the loci of the two mutations are different, they are not allowed to interact with each other and the final genotype is `A@locus-1>B B@locus-2>C`.
* `A@>B B@locus-2>C`: Since the loci of the two mutations are different (`None` and `'locus-2'`), they are not allowed to interact with each other and the final genotype is `A@>B B@locus-2>C`.

# Ranges (TODO)

...


# Terminology

* _integrative mutation_: A mutation with a specified change on the genome. This includes non-integrated plasmids (e.g. `(p1)`), feature variants (e.g. `A+`), and markers (e.g. `+x::A+`).
* _multiple insertion mutation_ and _multiple deletion mutation_: A mutation with the multiple flag (e.g. `++A` **[provisional]**, `--A` **[provisional]**, `A>>B`)