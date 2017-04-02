**Sub-org:** Scipy  
**Name:** Aman Pratik  
**GitHub:** [amanp10](https://www.github.com/amanp10)  
**Email:** amanpratik10@gmail.com  
**Telephone:** +91 7052378509  
**Timezone:** GMT +5.30 hrs 

### Code Patch:

* [ENH: Add evaluation of periodic splines #6730](https://github.com/scipy/scipy/pull/7185)
Fixes #6730 (Issue 1). In this PR I attempt to add the extrapolate='periodic' parameter to the class 'BSpline' of 'scipy.interpolate' and add the related functionality.

* [DOC: Bad documentation of k in sparse.linalg.eigs See #6990](https://github.com/scipy/scipy/pull/6995)
Fixes #6990. In this PR I corrected a very minor error in the documentation of 'sparse.linalg.eigs'.

* [ENH: scipy.linalg.eigsh cannot get all eigenvalues #7004](https://github.com/scipy/scipy/pull/7004)
Fixes #6430. I added few lines of code in 'eigs' and 'eigsh' so that if user passes value of 'k' greater than the limit, it should automatically call 'np.linalg.eigvals()' after converting the array to dense.

### About Me:

I am currently pursuing my B.Tech from Indian Institute of Technology, Varanasi. I am a keen software developer and not very new to the open source community. Python is my preferred language for software development, on which I have been working for the past 2 years. Previously, I have developed a social-networking based website ([URL](http://protected-tor-4410.herokuapp.com)) using Python/Django and other languages/utilities. I have also worked on a Machine Learning based project for Movie Success Prediction ([URL](https://github.com/amanp10/MovieSuccessPrediction)). I have basic knowledge of Cython as well.

## Project Title : Improve support for B splines 

### Abstract:

This project aims to make the Univariate B-spline feature of scipy.interpolate more self-sufficient (rely less on FITPACK). Also, adding more methods to the BSpline class for completeness, like that in PPoly and CubicSpline, is the basic aim of this project. Apart from these basic support features adding a variant of B-spline, Cardinal B-spline, is the major part of this project. All the feature additions would be accompanied with unit tests, Documentation (with examples) and Benchmark tests, if required.

### Tasks:

* Cardinal B-splines (B-splines with equidistant knots).

* Knot insertion.

* Root-finding.

* Constructing periodic splines.

* Subdivision Splines.

* Adding string aliases to the bc_type keyword of make_interp_spline.

* Convert a PPoly object to a BSpline object.

* Documentation for 'scipy.interpolate'.

## Timeline:

### Before GSoC:
I would like to read some literature on splines, piecewise polynomial and interpolation since it would be crucial to my project. I would like to read the book "A Practical Guide to Splines" by Carl R de Boor thoroughly to have a better understanding on the implementation of the new functionality to be added in the project.

### Community Bonding ( May 05 - May 29):
During this time I would like to get more familiar with the Scipy code structure and features. Reading the developer documentation would be really beneficial. In the mean time, I would like to get my PRs merged and also try to solve more issues, in the given time frame, related to 'scipy.interpolate'. I would also work on my Cython skills during this period.

### Week 1: May 30 - June 05
Convert a PPoly object to a BSpline. Adequate literature can be found in "A Practical Guide to Spline" by Carl R de Boor.

### Week 2 to 5: June 06 - July 03
Cardinal B-splines (B-splines with equidistant knots).  
Create a different class 'CardinalBSpline', similar to BSpline but different in the following way,  
Parameter and attribute 't' will be a 3-tuple instead of a vector. Containing first knot, last knot and the              uniform separation, (f, l, d).  
This would be converted to a vector whenever necessary.

### *Week 2: June 06 - June 12*
**Add initializer method.**  
Similar to BSpline. Except,  
Treats 't' as a 3-tuple, (f, l, d)  
f = First knot  
l = Last knot  
d = Uniform Separation  
Add checks for 'f - l' being an integer multiple of 'd'.

**Add method 'construct_fast'.**  
Similar to BSpline.

**Add method 'tck'.**  
Similar to BSpline.

**Add method 'basis_element'.**  
Similar to BSpline, the only difference being forming the knot vector by changing the value of first and last knot vector considering 'k' and the uniform distance. Also, add checks for 'f - l' being an integer multiple of 'd'.  

first_knot = f - k * d  
last_knot = l + k * d  

Calls construct_fast in return statement.

### *Week 3: June 13 - June 19*
**Add method '\_evaluate' like in BSpline.**  
Convert 'self.t' from a 3-tuple to knot vector and pass this knot vector to '\_bspl.evaluate_spline' keeping the other parameters same.  
This can be done simply by creating a vector of '((l - f) / d) + 1' knots with f and l being the first and last knots respectively.

**Add call method to evaluate the spline.**  
This method would be similar to the call method in BSpline, except,  
Treats 't' as a 3-tuple for preparing 'x'.  
Calls to '\_evaluate' for Evaluation.

**Change '\_bspl.evaluate_spline'**  
1 Add checks if the knot vector 't' is uniformly separated.  
2 Modify the parameters passed to '\_deBoor_D' to take advantage of shifted B-splines (Cardinal B-splines).  
3 Modify the linear combination step.

### *Week 4 & 5: June 20 - July 03*
**Add method 'derivative'.**  
Re-implement '\_fitpack_impl.splder' along with necessary changes:-  
1 Treat 't' as 3-tuple  
2 c(i)' = (c(i) - c(i-1)) / dt  
3 dt = d

**Add method 'antiderivative'.**  
Re-implement '\_fitpack_impl.splantider' along with necessary changes:-  
1 Treat 't' as 3-tuple  
2 dt = d * (k + 1)

**Add method 'integrate'.**  
Re-implement 'BSpline.integrate', with the following changes:-  
Treat 't' as 3-tuple  
Using self.antiderivative instead of \_fitpack_impl.splantider.

**Add method 'insert'.**  
This method would add knots in the middle of two consecutive knots, hence change the parameter d to d / 2.  
It would be done using the method '\_bspl.insert', calling it multiple times for inserting the required number of knots to maintain the uniformity.  
't' would be passed as a knot vector. After, the knots have been inserted the parameter d in t would be halved.

**Add method 'roots'.**  
This would simply wrap the '\_bspl.roots' method. 't' would be passed as a knot vector.


### Week 6: July 04 - July 10
**Subdivision B-splines.**  
Reference : <http://faculty.cs.tamu.edu/schaefer/research/nonuniformLR.pdf>  
Add method 'SubdivBSpline' in \_bsplines.py  
1 Take as input (t, c, k) or a BSpline/CardinalBSpline object.  
2 Double the control points c i.e. c' = (c(0), c(0), ..., c(n), c(n))  
3 Repeated weighted average, for k = 1, ..., d for d = degree.   

C_u = ((y - u)/(y - x)) * C_x + ((u - x)/(y - x)) * C_y  

where,  
u = knot to be inserted between x and y  
C_i = B-spline coeff corresponding to knot value i  

4 Return the new knot sequence along with the new coefficients.      

### Week 7: July 11 - July 17
**Constructing periodic splines.**  
Its already implemented in Fitpack. With full matrices it's straightforward, a naive implementation with banded matrices has issues with numerical stability. The aim would be to re-implement it in scipy.interpolate, correcting the error found in FITPACK.

### Week 8: July 18 - July 24
**Knot insertion.**  
Add method 'insert' in \_bspl.pyx, this method would use, W. Boehm, "Inserting new knots into b-spline curves" algorithm to insert the knots one-at-a-time. [See formula, page 95](http://www.uio.no/studier/emner/matnat/ifi/INF-MAT5340/v11/undervisningsmateriale/book.pdf)  
For knots of multiplicity more than 1, the algorithm would be used multiple times for the same knot.

### Week 9 & 10: July 25 - August 7
**Root-finding.**  
Add new method 'roots' in \_bspl.pyx. This method would be using the algorithm in [Reference](http://www.uio.no/studier/emner/matnat/ifi/INF-MAT5340/v11/undervisningsmateriale/chapter11.pdf). This algorithm involves calculating the left-most root of the spline and then disconnecting the spline at the root, repeat the process for other roots of the spline.  
The following recursive algorithm would be used for calculating the leftmost root:-  
1 Calculate the initial guess for the root by calculating the root of the control polygon,  

x1 = t(k)* - c(k) * (t(k+p) - t(k))/((c(k) - c(k-1)) * p)  

where,  
c(k-1) * c(k) <= 0 and c(k-1) != 0, for smallest k.  
p = degree of B-spline  
t(k)* = (t(k+1) + ... + t(k+p)) / p    

2 Insert the knot x1 in the spline.  
3 Check if sign changes between t(k+1)* and t(k)* or between t(k)* and t(k-1)* of the new knot vector to ensure the presence of zero. Stop otherwise.  
Stops after a pre-determined number of iterations are over or the zero has converged,  

max(|xi - xj|) / max(|t(k)|, |t(k+p)|) < e  

where e = 10^-7

**Add string aliases to the bc_type keyword of make_interp_spline** to match what CubicSpline allows. I.e. bc_type="natural" should be equivalent to bc_type=((2, 0), (2, 0)).

### Week 11: August 8 - August 14
* Rework the tutorial for scipy.interpolate: The 1D interpolation section prominently recommends interp1d. We likely want to tone it down and recommend instead CubicSpline, Akima1DInterpolator, BSpline etc. This can be done after reading some basics about these algorithms and making the changes as required.
* Come up with better names for make_interp_spline/make_lsq_spline routines.

### Week 12: August 15 - August 21
All the new features and methods would undergo additional, rigorous tests and doctests. Benchmark tests could also be added wherever necessary. Proper Documentation along with examples would be added. Features having scope for work could be reported on GitHub.

### References:

* "A Practical Guide to Splines" by Carl R de Boor
* <https://en.wikipedia.org/wiki/B-spline>
* <http://www.uio.no/studier/emner/matnat/ifi/INF-MAT5340/v11/undervisningsmateriale/>
* <http://faculty.cs.tamu.edu/schaefer/research/nonuniformLR.pdf>
* <https://www.cs.unc.edu/~dm/UNC/COMP258/Papers/bsplbasic.pdf>