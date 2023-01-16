# inter-regional attribute similarity

* receptor similarity [ref](https://www.nature.com/articles/s41593-022-01186-3)
* anatomical covariance[ref](https://www.nature.com/articles/s41593-022-01186-3#ref-CR13)
* morphometric similarity[ref](https://www.nature.com/articles/s41593-022-01186-3#ref-CR14)
* gene coexpression[ref](https://www.nature.com/articles/s41593-022-01186-3#ref-CR15)
* temporal profile similarity[ref](https://www.nature.com/articles/s41593-022-01186-3#ref-CR16)
* microstructural similarity[ref](https://www.nature.com/articles/s41593-022-01186-3#ref-CR17)

# Pipeline
scil_decompose_connectivity.py

# Method
**SIFT2**: the optimal weighted set of streamlines is determined so that the resulting weighted local orientation density of streamlines is as close as possible to the fibre ODFs estimated using spherical. 
**COMMIT2**: solves a global inverse problem to estimate a weight for each streamline by assuming a generative multi-compartment microstructure model for the measured data, which usually includes the intra- and extra-axonal spaces and free water. The global optimization problem is solved by using constant microstructure properties throughout each streamline trajectory
