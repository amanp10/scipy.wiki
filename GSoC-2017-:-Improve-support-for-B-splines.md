## Minor changes:-

###  Documentation:

* Rework the tutorial for scipy.interpolate: The 1D interpolation section prominently recommends interp1d. We likely want to tone it down and recommend instead CubicSpline, Akima1DInterpolator, BSpline etc. This can be done after reading some basics about these algorithms and making the changes as required.

* Come up with better names for make_interp_spline/make_lsq_spline routines. This too can be handled after some discussion.

Both these documentation changes can be done within a few days time, 3 to 4 days should be enough.

###  Enhancements:

* Add string aliases to the bc_type keyword of make_interp_spline to match what CubicSpline allows. I.e. bc_type="natural" should be equivalent to bc_type=((2, 0), (2, 0)). This requires mainly imitating whats there in CubicSpline so wont be very difficult.

* Convert a CubicSpline object to a BSpline
This could be done by assigning the __class__ attribute to the instance. However, since this is not preferred, we may construct a new method which will create a new BSpline object using a CubicSpline object by assigning the corresponding attribute values. (I need your suggestion, which approach to follow?)

Both these tasks should not take more than 6 to 7 days, including all the documentation and unit tests.


## Major Enhancements:-
	
* **Knot insertion:** BSpline class should grow a method insert_knot (or insert_knots). This can either wrap fitpack.insert directly, or reuse parts of it (e.g. retain the buffer swapping plumbing from _fitpack and reimplement the Fortran routine fitpack/fpinst.f in C or Cython).
Since fitpack.insert is already implemented for BSplines, wrapping around it would be the simplest solution as I perceive.

* **Root-finding:** At a minimum, sproot should be wrapped into a method of BSpline class. Better still, it should be generalized to allow non-cubic splines. The interface should mirror PPoly.solve and PPoly.roots.
This too can be done by imitating PPoly.roots and PPoly.solve.

Both these tasks can be completed within 10 days time including all the documentation and tests.

##  BSpline Variations:-

* **Cardinal BSplines (BSplines with equidistant knots).** We need representation, evaluation and construction. scipy.signal has some. The task here is to have an interface which is both compatible with regular b-splines and piecewise polynomials and is useful for the signal processing folks.
For implementing this feature I will have to read some material to get a good understanding of Cardinal BSplines and its implementation. The implementation in scipy.signal can be of help.
These are two of the places (for now) I would start my study from,
[Wikipedia](https://en.wikipedia.org/wiki/B-spline#Cardinal_B-spline), 
[Research Paper](http://dx.doi.org/10.1016/j.aml.2010.06.029). 
This task could take a long time, maybe 3 weeks or more.

* Spline fitting to data. ATM there's only FITPACK, and we want a more controllable alternative. A first exploratory shot could be to implement de Boors's newknot routine and see how it behaves in real life.
This too requires reading of some literature to understand the math and also looking at the FITPACK code for guidance.
The following literature can be helpful,
[Tutorial](https://www.cs.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/de-Boor.html), 
[Wikipedia](https://en.wikipedia.org/wiki/De_Boor%27s_algorithm).

Both these tasks would take over a month for complete implementation.

## optional:

I am not sure about the scope of these additions. Also, if we decide to implement these, I am not quite sure they can be completed within the span of GSoC. Probably, we can just take up one of these tasks.

* **PSpline:** The term P-spline stands for "penalized B-spline". It refers to using the B-spline representation where the coefficients are determined partly by the data to be fitted, and partly by an additional penalty function that aims to impose smoothness to avoid overfitting.
Adequate literature can be found here,
[Research Paper](https://projecteuclid.org/download/pdf_1/euclid.ss/1038425655). 
SAS have already implemented it,
[SAS Documentation](https://support.sas.com/documentation/cdl/en/statug/63033/HTML/default/viewer.htm#statug_transreg_sect020.htm).
This feature could take up a lot of time, including documentation,tests,examples etc.

* **Non-Uniform Rational B-splines (NURBS):**  Unlike simple B-splines, the control points each have a weight.
The following literature can be helpful,
[Wikipedia](https://en.wikipedia.org/wiki/Non-uniform_rational_B-spline), 
[Tutorial](https://www.rhino3d.com/nurbs). 
The following articles can help with the implementation, 
[Tutorial1](https://www.codeproject.com/Articles/996281/NURBS-curve-made-easy), 
[Tutorial2](http://www.nar-associates.com/nurbs/c_code.html#chapter4).
This feature too can take up lots of time for full completion.

* Constructing periodic splines. Fitpack does it. With full matrices it's straightforward, a naive implementation with banded matrices has issues with numerical stability.
We can definitely look into the banded matrix issue if time permits. I am not sure what we may find so cant say anything about the time required.

## Final Assessment:-

After these tasks have been completed. All the new features,methods would undergo rigorous tests and doctests. Benchmark tests could also be added wherever necessary. Features having scope for work could be reported on GitHub.

I plan on reading as much as I can related to Cardinal BSplines,De Boor's newknot routine,Penalized BSplines,NURBS etc. before the start of GSoC. This will help me in saving time finding literature related to all these new additions.

