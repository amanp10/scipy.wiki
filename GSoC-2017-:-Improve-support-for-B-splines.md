# About Me:

I am currently pursuing my B.Tech from Indian Institute of Technology, Varanasi. I am a keen software developer and not very new to the open source community. Python is my preferred language for software development, on which I have been working for the past 2 years. Previously, I have developed a social-networking based website ([URL](http://protected-tor-4410.herokuapp.com)) using Python/Django and other languages/utilities. I have also worked on a Machine Learning based project for Movie Success Prediction ([URL](https://github.com/amanp10/MovieSuccessPrediction)). I have basic knowledge of Cython as well.

### My GitHub Profile: [amanp10](https://www.github.com/amanp10)

# Contributions:

* [ENH: Add evaluation of periodic splines #6730](https://github.com/scipy/scipy/pull/7185)
Fixes #6730 (Issue 1). In this PR I attempt to add the extrapolate='periodic' parameter to the class 'BSpline' of 'scipy.interpolate' and add the related functionality.

* [DOC: Bad documentation of k in sparse.linalg.eigs See #6990](https://github.com/scipy/scipy/pull/6995)
Fixes #6990. In this PR I corrected a very minor error in the documentation of 'sparse.linalg.eigs'.

* [ENH: scipy.linalg.eigsh cannot get all eigenvalues #7004](https://github.com/scipy/scipy/pull/7004)
Fixes #6430. I added few lines of code in 'eigs' and 'eigsh' so that if user passes value of 'k' greater than the limit, it should automatically call 'np.linalg.eigvals()' after converting the array to dense.

# Abstract:

This project aims to make the Univariate B-spline feature of scipy.interpolate more self-sufficient (rely less on FITPACK). Also, adding more methods to the BSpline class for completeness, like that in PPoly and CubicSpline, is the basic aim of this project. Apart from these basic support features adding a variant of B-spline, Cardinal B-spline, is the major part of this project. All the feature additions would be accompanied with unit tests, Documentation (with examples) and Benchmark tests, if required.

# Tasks:

* Adding string aliases to the 'bc_type' keyword of 'make_interp_spline'.
This is a simple task aimed at enabling string aliases like "natural" (like that in CubicSpline) in the 'bc_type' parameter of 'make_interp_spline'.

* Convert a PPoly object to a BSpline object.
This task requires a new method, like 'BSpline.from_ppoly(...)' which would convert a piecewise polynomial to a B-spline for a given knot sequence 't'.

* Knot insertion.
This task involves re-implementing 'fitpack.insert' as a method in BSpline for knot insertion. This would be done in Cython.

* Root-finding.
This task would involve imitating PPoly.solve and PPoly.roots for developing a new method in BSpline class for arbitrary spline orders.

* Constructing periodic splines.
This one involves solving the issue with banded matrices in FITPACK and re-implementing it in scipy.interpolate. 

* Cardinal B-splines (B-splines with equidistant knots).
This is the major part of the project. It would involve constructing a whole new class, with BSpline as base class and some new methods for its construction and evaluation.

* Documentation for 'scipy.interpolate'.
Documentation changes for scipy.interpolate, which would involve making the necessary changes to recommend CubicSpline, BSpline etc. for 1D-interpolation.

# Timeline:

## Before GSoC:
I would like to read some literature on splines, piecewise polynomial and interpolation since it would be crucial to my project. I would like to read the book "A Practical Guide to Splines" by Carl R de Boor thoroughly to have a better understanding on the implementation of the new functionality to be added in the project.

## Community Bonding ( May 05 - May 29):
During this time I would like to get more familiar with the Scipy code structure and features. Reading the developer documentation would be really beneficial. In the mean time, I would like to get my PRs merged and also try to solve more issues, in the given time frame, related to 'scipy.interpolate'. I would also work on my Cython skills during this period.

## Week 1: May 30 - June 05
Add string aliases to the 'bc_type' keyword of 'make_interp_spline' to match what CubicSpline allows. I.e. 'bc_type="natural"' should be equivalent to 'bc_type=((2, 0), (2, 0))'. Including required Tests and Documentation. This requires mainly imitating whats there in CubicSpline so wont be very difficult.

## Week 2: June 06 - June 12
Convert a PPoly object to a BSpline. Converting a spline to a piecewise polynomial has already been implemented in 'scipy.interpolate'. Similarly, conversion from piecewise polynomial (PPoly) to B-spline (BSpline) can also be done. The basic principle being that, a spline function coincides with a certain space of piecewise polynomial functions, these functions can be represented using B-splines. Adequate literature can be found in "A Practical Guide to Spline" by Carl R de Boor. The task would include adding Tests and Documentation (with examples) as well.

## Week 3 & 4: June 13 - June 26
Knot insertion: BSpline class should grow a method 'insert_knot', by re-implementing parts of fitpack.insert (e.g. retain the buffer swapping plumbing from _fitpack and re-implement the Fortran routine fitpack/fpinst.f in C or Cython). For best results the method would be implemented in the simplest way, guided by fitpack.insert, in Cython. This task would also include tests and documentation (with examples).
See also, < https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf >

## Week 5: June 27 - July 3
Root-finding: This new method would be a generalized one for arbitrary spline orders. The implementation would be guided by PPoly.solve and PPoly.roots, or maybe simply re-implement them if seems better. This task would also include tests and documentation (with examples).

## Week 6 & 7: July 4 - July 17
Constructing periodic splines. Its already implemented in Fitpack. With full matrices it's straightforward, a naive implementation with banded matrices has issues with numerical stability. The aim would be to re-implement it in scipy.interpolate, correcting the error found in FITPACK. Proper tests and documentation would accompany.

## Week 8 to 10: July 18 - August 7
Cardinal B-splines (B-splines with equidistant knots). We need representation, evaluation and construction, scipy.signal has some. The task here is to have an interface which is both compatible with regular B-splines and piecewise polynomials and is useful for signal processing as well.
Reference : < https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf >
It can be broken up into the following tasks,

* Construct a separate class, 'CardinalBSpline' with 'BSpline' as the base class.

* Add method '__call__' for evaluation: The formula used here will be a simplified version of what was used in BSpline. (See [Reference](https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf))

* Add method 'basis_element': This method would utilize a simplified formula for constructing a Cardinal spline basis element like that in BSpline. (See [Reference](https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf))

* For other functionality (derivative, antiderivative and integral), wrap the methods of BSpline class.

* Unit Tests and Documentation (with examples) for the class 'CardinalBSpline' and its methods.

* Knot Insertion for Cardinal B-spline. (See [Reference](https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf)) [Adding this method would depend on the time available to us.]

## Week 11: August 8 - August 14
* Rework the tutorial for scipy.interpolate: The 1D interpolation section prominently recommends interp1d. We likely want to tone it down and recommend instead CubicSpline, Akima1DInterpolator, BSpline etc. This can be done after reading some basics about these algorithms and making the changes as required.
* Come up with better names for make_interp_spline/make_lsq_spline routines.

## Week 12: August 15 - August 21
All the new features and methods would undergo additional, rigorous tests and doctests. Benchmark tests could also be added wherever necessary. Proper Documentation along with examples would be added. Features having scope for work could be reported on GitHub.

# References:

* https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf
* "A Practical Guide to Splines" by Carl R de Boor
* https://en.wikipedia.org/wiki/B-spline