## TypePipe Architecture
TypePipe follows a [pipeline approach](http://en.wikipedia.org/wiki/Pipeline_(software)) which allows multiple independent participants to generate code collaboratively. Each participant gets a model of the code to be generated represented by a set of mutable reflection classes. The modifications to these classes are recorded and later translated into executable code.

## Expression Trees and LambdaCompiler
TypePipe uses [Expression trees](http://msdn.microsoft.com/en-us/library/system.linq.expressions.aspx) to represent method bodies and takes advantage of the [DLR](http://dlr.codeplex.com/) LambdaCompiler to generate IL code for them. Read [more](Expression Tree Issues).

## Development
The source code repository for TypePipe can be found at [https://github.com/re-motion/TypePipe](https://github.com/re-motion/TypePipe).

## Getting Started
See [Getting Started](Getting Started)

## More Information
* [Motivation](Motivation)