# Java Programming Lab

Fourteen small console exercises for studying object construction, method dispatch, recursion and collections. Each program can be compiled independently with the JDK.

## Start with an account

```sh
mkdir -p out
javac -d out BankingApplication.java
java -cp out BankingApplication
```

Read [BankingApplication](BankingApplication.java) in two passes. First find the state held by `BankAccount`. Then follow the calls from `main` to see which operations can change that state.

## Reading guide

| Topic | Exercises |
| --- | --- |
| Constructors and overloads | [Constructor chaining](ConstructorChainingExample.java) · [Method overloading](MethodOverloadingDemo.java) · [Area](Amain.java) |
| Objects and arithmetic | [Complex numbers](ComplexCalculator.java) · [Employee](Main.java) · [Payroll](SalaryCalculator.java) |
| Numerical problems | [Number operations](NumberOperations.java) · [Quadratic roots](QuadraticSolver.java) · [Racer qualification](QualifyingRacers.java) |
| Recursion and collections | [Recursive menu](RecursiveMenu.java) · [String vector](StringVectorExample.java) · [Reverse a list](ReverseArrayList.java%20.txt) |
| Student records | [Student information](StudentInfo%20.java) |

## Two filenames need attention

The public class name must match the source filename. Copy these two exercises into the output directory with the names the compiler expects.

```sh
mkdir -p out
cp 'StudentInfo .java' out/StudentInfo.java
cp 'ReverseArrayList.java .txt' out/ReverseArrayList.java
javac -d out out/StudentInfo.java out/ReverseArrayList.java
```
