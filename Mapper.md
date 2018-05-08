# The Mapper algorithm

The Mapper algorithm is a method for topological data analysis invented by Gurjeet Singh, Facundo Memoli and
Gunnar Carlsson. See the Reference [[R1]](#references) for the publication. While the Mapper algorithm alone does not
constitute a complete data analysis tool itself, it is the key part of a processing chain with (minimally) filter
functions, the Mapper algorithm itself and visualization of the results.

Informally, the Mapper algorithm works by performing a local clustering guided by a projection function.
The steps are as follows:

1. **Project** a dataset.
2. **Cover** this projection with overlapping intervals/hypercubes.

![](./img/mapper/mapper1.png)

3. **Cluster** the points inside an interval
4. **Graphization**. The clusters become nodes in a graph. Due to the overlap, a single point can appear in multiple
   nodes. When there is such a member intersection, draw an edge between these nodes.

![](./img/mapper/mapper2.png)

# Implementation details of SparkTDA Mapper

# How to use SparkTDA Mapper

# References

1. [G. Singh, F. Memoli, G. Carlsson (2007). Topological Methods for the Analysis of High Dimensional Data Sets and 3D Object Recognition, Point Based Graphics 2007, Prague, September 2007.](https://research.math.osu.edu/tgda/mapperPBG.pdf)
2. [J. Curry (2013). Sheaves, Cosheaves and Applications, arXiv 2013](https://arxiv.org/abs/1303.3255)
3. [T. K. Dey, F. Memoli, Y. Wang (2015), Mutiscale Mapper: A Framework for Topological Summarization of Data and Maps, arXiv 2015](https://arxiv.org/abs/1504.03763)
4. [E. Munch, B. Wang (2015). Convergence between Categorical Representations of Reeb Space and Mapper, arXiv 2015](https://arxiv.org/abs/1512.04108)
5. [E. Munch, B. Wang (2015). Reeb Space Approximation with Guarantees, The 25th Fall Workshop on Computational Geometry 2015.](https://www.cse.buffalo.edu/fwcg2015/assets/pdf/FWCG_2015_paper_2.pdf)
