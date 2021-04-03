#Evaluation Strategies and Termination

## The substitution model
This scheme of expression evaluation is called the substitution model. The idea underlying this model is that all evaluation does is reduce an expression to a value. It can be applied to all expressions, as long as the have no side effects. The substitution model is formalized in the lambda-calculus, which gives a foundation for functional programming. Does every expression reduce to a value (in a finite number of steps)?
No. Here is a counter-example:
def loop: int = loop
  
There are 2 types of substitution model: call-by-name and call-by-value

##