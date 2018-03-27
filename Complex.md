# Complex

## What is it?
Complex is a struct representation of a complex number in the [usual form](https://en.wikipedia.org/wiki/Complex_number)

(a + b*i)

## Methods
### new
_Method:_   `new() -> Complex`

Takes no arguments, returns a Complex with value (0 + 0*i) 

***

### new_from
_Method:_   `new_from(&EComplex) -> Complex`

Takes a reference to a EComplex number, returns a Complex number of the same value

Can be considered to be a cast or transformation between types

It is a static method
***
### module
_Method:_   `module(&self) -> f64`

Takes no arguments, returns the module of the equivalent EComplex
***
### arg
_Method:_   `arg(&self) -> f64`

Takes no arguments, returns the argument (angle) of the equivalent EComplex in radians
***
### argd
_Method:_   `argd(&self) -> f64`

Takes no arguments, returns the argument (angle) of the equivalent EComplex in degrees
***
### sqrt
_Method:_   `sqrt(&self) -> Result<Vec<Complex>, &'static str>`

Takes no arguments, returns the two square roots of the number
***
### root
_Method:_   `root(&self, n: usize) -> Result<Vec<Complex>, &'static str>`

Takes a usize, returns n possible nth roots of a number or a string error if it fails.
***
### powi
_Method:_   `powi(&self, p: isize) -> Complex`

Takes an isize, returns the number to the power of p
***
### powf
_Method:_   `powf(&self, p: f64) -> Complex`

Takes a 64 bit float, returns the number to the power of p

It uses a 64 bit float to reduce inaccuracies
***
### conjugate
_Method:_   `conjugate(&self) -> Complex`

Takes no arguments, returns the conjugate Complex number
***
### abs
_Method:_   `abs(&self) -> f64`

Takes no arguments, returns the absolute value of the module of the number
***
### exp
_Method:_   `exp(&self) -> Complex`

Takes no arguments, returns the result of elevating **_e_** to the complex number
***
### ln
_Method:_   `ln(&self) -> Complex`

Takes no arguments, return the main logarithm of the number
***
### log
_Method:_   `log(&self, b: f64) -> Complex`

Takes a 64 bit float, returns the logarithm in base **_b_** of the number
***
### inverse
_Method:_   `inverse(&self) -> Complex`

Takes no arguments, returns one divided by the number (1/number)
***
### cos
_Method:_   `cos(&self) -> Complex`

Takes no arguments, returns the cosine of the number
***
### sin
_Method:_   `sin(&self) -> Complex`

Takes no arguments, returns the sine of the number
***
### tan
_Method:_   `tan(&self) -> Option<Complex>`

Takes no arguments, returns the tangent of the number or `None` if it tends to infinity 
***
### cosh
_Method:_   `cosh(&self) -> Complex`

Takes no arguments, returns the hyperbolic cosine of the number
***
### sinh
_Method:_   `sinh(&self) -> Complex`

Takes no arguments, returns the hyperbolic sine of the number
***
### tuple
_Method:_   `tuple(&self) -> (f64, f64)`

Takes no arguments, returns the real and imaginary part of the number as a tuple
(real, imag)
***
### exp_tuple
_Method:_   `exp_tuple(&self) -> (f64, f64)`

Takes no arguments, returns the module and argument of the equivalent EComplex
***