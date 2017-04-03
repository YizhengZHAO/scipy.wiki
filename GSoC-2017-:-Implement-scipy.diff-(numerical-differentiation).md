## Sub-org
Scipy  
## Prior project with numerical analysis:
1. Realize inverse rasterization process by using B-spline  
2. Build an adaptive interpolation method for zooming bitmap base on the edge information  
3. In a river pollution problem, build differential equation and then use the interpolation polynomial numerical solution to find the numerical solution
## Student Info
Python is my favorite develop language and I am willing to make my own contributing to community. I have 2 years experience with python. I am familiar with scipy both as user and developer. I majored in math in college and I am familiar numerical analysis and numerical differentiation.  
* **Name:** Yizheng Zhao  
* **Resume:** <https://s3.amazonaws.com/yizheng/resume.pdf>  
* **Email:** yizhengz@andrew.cmu.edu  
* **Telephone:** +1 408 431 2414  
* **Time Zone:** PDT (UTC -7)  
* **University:** Carnegie Mellon University  
* **Major:** Software Engineering
* **Expected Graduation Date:** Dec 1027  
* **Degree:** Master  
## Code Sample
<https://github.com/YizhengZHAO/code_sample>
## Project Info
### Proposal Title
Implement scipy.diff (numerical differentiation)  
### Proposal Abstract
#### Deliverables
At the end of this project, the scipy will be enhanced with following:
* A sub-package under scipy.diff from numdifftools code and some of code from statsmodels
#### Description
In numerical analysis, numerical differentiation describes algorithms for estimating the derivative of a mathematical function or function subroutine using values of the function and perhaps other knowledge about the function.  
The general problem of differentiation of a function typically pops up in three ways in Python.  
* The symbolic derivative of a function
* Compute numerical derivatives of a function defined only by a sequence of data points
* Compute numerical derivatives of a analytically supplied function  

The traditional definition of a derivative:  
(1)![](http://numdifftools.readthedocs.io/en/latest/_images/math/697440acb40c9fc84b0579d1c0ea902123f0cd91.png)  
For small ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png), the limit approaches f'(x). This is a one-sided approximation for the derivative. For a fixed value of ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png), this is also known as a finite difference approximation (a forward difference.) Other approximations for the derivative are also available. We will see the origin of these approximations in the Taylor series expansion of a function f(x) around some point x0.  
(2)![](http://numdifftools.readthedocs.io/en/latest/_images/math/36a4fae7f3fd280b11b29c1ef73bbdd221d3c9d5.png)  
Truncate the series in (2) to the first three terms, divide by ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png) and rearrange yields the forward difference approximation (1):  
(3)![](http://numdifftools.readthedocs.io/en/latest/_images/math/905e2afc743239215a44b0e5825ccb1a07046681.png)  
When ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png) is small, ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png)^2 and any higher powers are vanishingly small. So we tend to ignore those higher powers, and describe the approximation in (3) as a first order approximation since the error in this approximation approaches zero at the same rate as the first power of ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png). [1] The values of f''(x_0) and f'''(x_0), while unknown to us, are fixed constants as ![](http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png) varies.  
Higher order approximations arise in the same fashion. The central difference (4) is a second order approximation.  
(4)![](http://numdifftools.readthedocs.io/en/latest/_images/math/bb0f4876362fe454a57c92789b5cffebff1d15ae.png)  

Also, there are other method we need to implement like Complex step derivative, and High order derivative.  
#### High order derivative  
In order to do so we simply set ![](http://numdifftools.readthedocs.io/en/latest/_images/math/e400663412a1c5e13359c8bc7388a99232af6593.png) equal to its 3-term Taylor expansion:  
(5)![](http://numdifftools.readthedocs.io/en/latest/_images/math/d327276df711a92223697e2ce35d5b65131219ac.png)  
By inserting three different stepsizes into (5), eg ![](http://numdifftools.readthedocs.io/en/latest/_images/math/da6a2207a91a548eba5c611e475fee0751180734.png), we get a set of linear equations:  
(6)![](http://numdifftools.readthedocs.io/en/latest/_images/math/368866f9411636ce212060ebf2192042d0a9925e.png)  
The solution of these equations are simply:  
(7)![](http://numdifftools.readthedocs.io/en/latest/_images/math/5ee48e5863a10ffac30e20697b7c83c798817cb1.png)  
The first row of (7) gives the coefficients for 6’th order approximation. Looking at at row two and three, we see also that this gives the 6’th order approximation for the 3’rd and 5’th order derivatives as bonus. Thus this is also a general method for obtaining high order differentiation rules. As previously noted these formulas have the additional benefit of beeing applicable to any scale, with only a scale factor applied.

#### Complex step derivative  
The derivation of the complex-step derivative approximation is accomplished by replacing http://numdifftools.readthedocs.io/en/latest/_images/math/b35a9439ad8c8657b1b1d792ad5c2d77a52c0aef.png in (2) with a complex step i h:  
(8)![](http://numdifftools.readthedocs.io/en/latest/_images/math/26637a4f2c685cb88e4599cc48673f160ee3ff24.png)  
Taking only the imaginary parts of both sides gives  
(9)![](http://numdifftools.readthedocs.io/en/latest/_images/math/730bdd93e8e1579aae0d5f0bc6de2a6926af26c6.png)  
Dividing with h and rearranging yields:  
(10)![](http://numdifftools.readthedocs.io/en/latest/_images/math/af546e361e65884f87debc8124c7744caec89a4b.png)  
Terms with order h^2 or higher can safely be ignored since the interval h can be chosen up to machine precision without fear of rounding errors stemming from subtraction (since there are not any). Thus to within second-order the complex-step derivative approximation is given by:  
(11)![](http://numdifftools.readthedocs.io/en/latest/_images/math/a26b7d7e6fe2a44246c18a753a41f9709a536111.png)  
This approximation is still subject to difference errors, but the error associated with this approximation is proportional to h^4. Neglecting these higher order terms yields:  
(12)![](http://numdifftools.readthedocs.io/en/latest/_images/math/075993b93c4b0a0085e66a4b81a0f3af6e3b3134.png)  
  
#### Implementation
The implementation language will be Python. Core parts of the work will be done in Cython.  
  
Unit tests will be added to validate against the existing packages like numdifftools and statsmodels. Benchmark analysis will be done. Documentation and examples will be added to the user guide and the API.
## Timeline
#### Community Bonding Period May 05 - May 29
* Setup environment and warmup  
* Familiarize with the code and the community  
* Familiarize with the documentation and test system used  
* Familiarize with the Cython
#### Week 1 May 30 - June 5
Review related math conception of differentiation  
Experiment with Cython  
#### Week 2-4 June 6 - June 26
Familiarise with code in numdifftools  
#### Week 5 June 27 - July 5
Familiarise with code in statsmodels

#### Week 6 July 5 - July 10
Define the API, specifically broadcasting behavior  
#### Week 7－9 July 11 - July 31
Implement API(core in Cython)

#### Week 10 Aug 1 - Aug 7
Add benchmarks and unit tests for scipy.diff 
#### Week 11 Aug 8 - Aug 14
Add documentation and examples for scipy.diff  
#### Week 12-13 Aug 15 - Aug 28
Further refine tests and documentation for the whole project  
