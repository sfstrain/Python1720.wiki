# 2. Variables <br />
## 2.1 Variables and assignments<br />
Python doesn't use semicolons, and it doesn't give output (unless you ask for it with "print" or a similar command).

Swapping variables: Python has an advantage over MATLAB here! This is valid Python:<br />
`>>> apples = 2`<br />
`>>> oranges = 5`<br />
`>>> apples, oranges = oranges, apples`<br />
`>>> apples`<br />
`5`<br />
`>>> oranges`<br />
`2`<br />
No temporary variables needed!!<br />
MATLAB and Python use the same symbols for arithmetic operators: + - * /
HOWEVER, Python uses ** for exponents, not ^   !!!IMPORTANT!!!
<br />
## 2.2 Identifiers
Valid variable names in Python are almost the same as MATLAB except variable names can start with an underscore in Python but not in MATLAB. A list of Python keywords can be found here: https://www.programiz.com/python-programming/keyword-list.
<br />
## 2.3 Numerical variables<br />
Python has four numerical types: int, float, long, complex. The following built-in functions support these types:<br />
int(x) -- x converted to integer<br />
long(x) -- x converted to long integer<br />
float(x) -- x converted to floating point<br />
complex(re,im) -- a complex number with real part re, imaginary part im. im defaults to zero.<br />
Complex numbers can be written in the form 3 + 4j, but unlike MATLAB, only 'j' is recognized, and 'i' cannot be used.
<br />
