taylor.c is a set of math functions that perform various operations like sin, cos, tan, sqrt, using taylor approximations.


* `t_sin(double x)`
  * Calculates Sin(x) using taylor polynomials with arbitrary precision.

* `t_cos(double x)` 
  * Calculates Cos(x) using taylor polynomials with arbitrary precision.

* `t_tan(double x)` 
  * Calculates Tan(x) using taylor polynomials with arbitrary precision.

* `t_sqrt(double x)`
  * Calculates sqrt(x) using taylor polynomials with arbitrary precision. Doesn't tend to work very well for values close to 0, but is reasonably accurate for x > 0.5.

* `t_atan(double x)`
  * Calculates the arctangent(x) using a technically-not-Taylor series with arbitrary precision - tends to get muddy at values very close to 1, but works reasonably well most of the time.

* `t_atan2(double y, double x)`
  * Calculates the arctangent(y/x) using t_atan, and accounts for the correct quadrants based on value of x and y. 

* `power(double x, int p)`
  * Calculates x^p, where p is an integer (will be moved to a more appropriate file later)

* `factorial(unsigned long x)`
  * Calculates x! (will be moved to a more appropriate file later).

