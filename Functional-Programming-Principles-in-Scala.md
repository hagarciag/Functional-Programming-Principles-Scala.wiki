# Evaluation Strategies and Termination

## The substitution model
This scheme of expression evaluation is called the substitution model. The idea underlying this model is that all evaluation does is reduce an expression to a value. It can be applied to all expressions, as long as the have no side effects. The substitution model is formalized in the lambda-calculus, which gives a foundation for functional programming. Does every expression reduce to a value (in a finite number of steps)?  
No. Here is a counter-example:  
def loop: int = loop  
  
There are 2 types of substitution model: call-by-name (CBN) and call-by-value (CBV).  

If CBV evaluation of an expression terminates, then CBN evaluation of that terminates too. The other way is not true.  

Let's use these functions to explain both concepts:  
`
  def first(x: Int, y: Int) = x                   //> first: (x: Int, y: Int)Int  
  def loop: Int = loop                            //> loop: => Int  
`  


### call-by-name
It does not evaluate loop  
`
first(1, loop)
`  
### call-by-value
It evaluates loop  
`
first(1, loop) -- It does not finish never
`  
Scala normally uses call-by-value, but if the type of a function parameters stars with => it uses call-by-name  

Example:  
`
def constOne(x: Int, y: => Int) = 1
`  

Scala returns 1:  
`  
constOne(1 + 2, loop) //1
`  
First parameter is called by value and the second by name, so the function runs without problem  

`  
constOne(loop, 1 + 2) //infinite loop
`  
Both parameters are reduce by value, so the function enters in an infinite loop  

## Value definitions
We have seen that the function parameters can be passed by value or passed by name.

### `def`
The `def` form is "by-name", its right hand side is evaluated on each use.

### `val`
The `val` form is "by-value", the right-hand side of a `val` definition is evaluated at the point of the definition itself. Afterwards, the name refers to the value.

# Recursive Functions

```scala
def isGoodEnough(guess: Double, x: Double): Boolean =
  abs(guess * guess - x) / x < 0.001            //> isGoodEnough: (guess: Double, x: Double)Boolean

def improve(guess: Double, x: Double): Double =
  (guess + x / guess) / 2                       //> improve: (guess: Double, x: Double)Double

// sqrtIter is recursive because it calls itself. This type of function needs an *explicit* return type, for non-recursive the return type is optional.
def sqrtIter(guess: Double, x: Double): Double =  
    if (isGoodEnough(guess, x)) guess  
    else (sqrtIter(improve(guess, x), x))         //> sqrtIter: (guess: Double, x: Double)Double  

def sqrt(x: Double) = sqrtIter(1.0, x)          //> sqrt: (x: Double)Double  
``` 




sqrt(2)  

## Blocks

```Scala
  def sqrt(x: Double) = {

    def sqrtIter(guess: Double, x: Double): Double =
      if (isGoodEnough(guess, x)) guess
      else (sqrtIter(improve(guess, x), x))

    def isGoodEnough(guess: Double, x: Double): Boolean =
      abs(guess * guess - x) / x < 0.001

    def improve(guess: Double, x: Double): Double =
      (guess + x / guess) / 2

    sqrtIter(1.0, x)

  }                                               //> sqrt: (x: Double)Double

  //We can eliminate redundant parameter x
  def sqrt(x: Double) = {

    def sqrtIter(guess: Double): Double =
      if (isGoodEnough(guess)) guess
      else (sqrtIter(improve(guess)))

    def isGoodEnough(guess: Double): Boolean =
      abs(guess * guess - x) / x < 0.001

    def improve(guess: Double): Double =
      (guess + x / guess) / 2

    sqrtIter(1.0)

  }                                               //> sqrt: (x: Double)Double

```

## Tail Recursion
*Implementation Consideration:* If a function calls itself as its last action, the function' stack frame can be reused. This is called tail recursion.  
=>Tail recursive functions are iterative processes.  
In general, if the last action of a function consists of calling  a function (which may be the same), one stack frame would be sufficient for both functions. Such calls are called tail-calls.  
A function has around 2000 stacks. if the execution goes beyond that a stack overflow occurs.  

```Scala
  def factorial(n: Int): Int =
    if (n == 0) 1 else n * factorial(n - 1)       //> factorial: (n: Int)Int


  //Tail recursive version of factorial
  def factorial(n: Int): Int = {
    def loop(acc: Int, n: Int): Int =
      if (n == 0) acc
      else loop(acc * n, n - 1)
    loop(1, n)
  }                                               //> factorial: (n: Int)Int
  factorial(4) 
```  

