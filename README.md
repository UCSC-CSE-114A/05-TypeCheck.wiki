# Assignment 5: Type Checking

In [Assignment 4](https://github.com/UCSC-CSE-114A/04-nano/wiki/README), you wrote an *interpreter* for the Nano programming language, which resembles a (very, very small) cousin of Haskell. This interpreter lets you *execute* Nano programs and see what their results are.

However, some Nano programs don't really make sense: for example, what should a program like `3 && True`, or `(\x -> x) && False`, or `3 + head` mean? Should these programs even *have* a meaning? In fact, our Nano interpreter will throw an error for them. Wouldn't it be great if we could tell if a Nano program was going to fail *before* we ran it?

By now, you will have seen Haskell report *type errors* for this kind of situation. For example, you can use the `:t` command in GHCi to ask what the type of any Haskell expression is -- *without actually evaluating the expression*. This is called type checking, and it's a form of *static analysis*: static, because it occurs before the program is run, and analysis, because we are studying a program to obtain some information about it. Type checking can't catch *all* errors; but if your program is considered well-typed by the type checker, then you're *guaranteed* that it won't exhibit the specific kinds of errors that your *type system* is meant to catch.

In this assignment, you will implement a type checker for Nano, just like the `:t` command in GHCi. If a program fails to type-check, you will be able to identify the error (e.g., if your program tried to add `3` and `False`); and if a program *does* type-check, you will be able to say what its type actually is.

As a bonus, your checker is designed in such a way that it can support *type polymorphism*, so that generic functions like `\x -> x` and `map` can be defined without having to write down specialized copies for every type of data you want to invoke them on.

**Note:** Start early! Type inference has many subtle points that can take a while to get right.

## Submission Instructions

**This assignment may be done either individually, or as a team of two.**

If you choose to work as a team of two, **both teammates will be expected to be able to understand and explain all of the submitted code**.  You need to work on all the problems collaboratively -- pair programming on all problems -- rather than splitting up the problems and working independently. As a result, working as a team may actually be harder than working alone, since it depends on both of your communication and collaboration skills.
When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.

When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.
* If you want to work individually, just create a new team for yourself (and name your team however you like). We recommend working alone unless you have already identified a teammate who you know well and are confident that you can communicate and collaborate with well.
* If you want to work together with another student, then decide which person will create the team, and then have the other person join the newly created team. Both of you will need to accept the assignment on GitHub Classroom, but the first person will create the team and the second person will join the team.  The team will then work together in a single repository.  **Do not join someone's team without getting their permission first!**

Even if you work on a team, **each teammate still needs to individually submit the assignment to the autograder** and will individually receive a grade.

To submit your code, first commit and push your repository to GitHub.  Then, submit to the autograder using the instructions below.  **It's not enough to push to GitHub -- you need to actually submit to the autograder to receive credit!**

When you are ready to submit your assignment to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - **If you work as a team, then your team's INTEGRITY.md file should include the names of both teammates, and should explain how you collaborated on all the assignment problems.**
    - See [Assignment 0](https://github.com/UCSC-CSE-114A/00-lambda/wiki/README) for an example of the level of detail that is expected.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
2. Commit your changes and push your Git repository. (You should be doing this incrementally as you work on the assignment anyway.)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.run.submit \
        INTEGRITY.md \
        src/Language/Nano/TypeCheck.hs \
        src/Language/Nano/Eval.hs \
        --user <email> \
        --pass <password> \
        --course <course>
    ```
    where `<email>` is your UCSC email address, `<password>` is your autograder password, and `<course>` is an identifier specific to this course and section, which you can find on the Canvas assignment description for this assignment.

Running the `autograder.run.submit` command will submit your code to the autograder for evaluation and print out the results. Have patience -- it might take a minute or two to see output from the autograder. You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has other commands that you can use to interact with the autograder. In particular, you can run `python3 -m autograder.run.peek` to see the results of your last submission, and `python3 -m autograder.run.history` to see the results of all your submissions. Refer to the [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) for more information.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!

## Solving the Problems

In this assignment, you will edit the [src/Language/Nano/TypeCheck.hs](../blob/main/src/Language/Nano/TypeCheck.hs) file. This file contains a set of functions with bodies that simply throw an error (`error "TBD: ..."`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

Most problems require relatively little code ranging from 2 to 10 lines. Some functions, particularly `unify` and `infer`, will have many clauses due to pattern matching; then each clause should individually require relatively little code. If any clause requires more than that, you can be sure that you need to rethink your solution.

## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/05-nano/wiki/README/_edit#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.


# Problem descriptions

## Data Structures and Overview

This assignment builds upon our previous implementation of Nano from HW4,
so most data types in `Types.hs` are the same as they were before.
We have added the following definitions to support type inference.

### Types

We will use the following Haskell data types to represent Nano's types. Below, `TIntList` represents type of lists of integers.

```haskell
data Type
  = TInt               -- Int
  | TBool              -- Bool
  | TFun Type Type     -- T1 -> T2
  | TIntList           -- [Int]
```

The terms of our language is the set of expressions generated by the following grammar.

```haskell
type Id = String

data Expr
  = EInt  Int
  | EBool Bool
  | ENil
  | EVar  Id
  | EBin  Binop Expr Expr
  | EIf   Expr Expr Expr
  | ELam  Id Type Expr          -- \(x :: T) -> e
  | EApp  Expr Expr
  | ELet  Id Type Expr Expr     -- let x :: t = e1 in e2   (recursive: x is in scope in e1)
```
Observe that the `ELet` and `ELam` constructors includes a `Type`! This is because we are extending Nano to be an *intrinsically* typed lambda calculus. Here "intrinsic" means that types are built into the syntax of the language itself. To allow us to type-check this language with a relatively simple algorithm, we must annotate our functions and variable declarations with their types. For instance
```
let timesThree (x :: Int) :: Int = x * 3 in ...
```
defines a function `timesThree` of type `Int -> Int`. Most languages support some kind of [type inference](https://en.wikipedia.org/wiki/Type_inference) that allows the user to be less verbose with their type annotations, but the type-checking algorithm is more complicated, so we study this simpler version here.


There are two files that you will need to modify in order to implement the solution.
First, is the `TypeCheck.hs` file, which contains our type-checker.
The second is the `Eval.hs` file which contains our interpreter for the language.
It's fairly common to separate type checking and evaluation into distinct phases.

### Problem 1: Typechecking

In the `TypeCheck.hs` file, we need to implement a haskell function called `typeCheck :: TypeEnv -> Expr -> TypeOrError`.
Here is the definition of `TypeOrError`:

```haskell
-- | The result of type checking: a type, or an error message
data TypeOrError = Ok Type | Error String
```


The behavior of `typeCheck` should take a type environment `env :: TypeEnv` (which contains pairs of the form `(x,t) :: (String,Type)`) and an expression `e :: Expr` and type check `e` and determine if there exists a derivable type `t` for which `e` has type `t`. In that case, `typeCheck` should return `Ok t`. If no such type exists, then `e` is malformed and you should return `Error "type error"`.

What is the type environment? The idea is that when the type-checker finds a variable `x`, it can look up `x`'s type in the type environment. This allows us to assign types to expressions like `x + 2` where the type information of `x` is not obvious.

Write the type checker for each expression `e` of type `Expr`. Your solution will involve recursion.

* Hint 1: Do case analysis on its constructors. Some types will be obvious, such as `EInt n` which clearly should have type `TInt`.

* Hint 2: Type checking binary operations should reduce to simple case analysis, though it may be a bit tedious.

* Hint 3: When type checking a let expression, `let x : t = e1 in e2`, think about what should happen if `e1` does not have type `t`?

Finally, at the bottom of the page, you should see a `preludeTypes :: TypeEnv` declaration. Since Nano includes some primitive functions to work with lists like cons (`:`), `head`, `tail` and `null` (which should check if a list is empty), you will need to assign these primitive functions types. 

## Part 2: Evaluation

In `Eval.hs`, you will implement the interpreter for your language with four functions: `lookupId`, `eval`, `evalOp` and `typeSafeEval`.
If you understood homework 4, this should be relatively straightforward, though we now have to define some primitive functions by defining a `prelude :: Env` list (Hint: what types did you implement for `preludeTypes`?).

Lastly, there is a function `typeSafeEval :: Env -> Expr -> Value`.
The intended behavior of `typeSafeEval` is that it should take an `env :: Env` and an `e :: Expr` and return a non-error value if and only if `e` type checks. If `e` fails to type-check, then we formally define `e` as to evaluate to a `VErr m` value, where `m` is some error message. 

Hint: If you implemented `typeCheck` and `eval` correctly, this implementation is straightforward.


##  Development and Debugging Tips

As with the previous assignments, you can use the `stack ghci` command to start the GHCi interpreter with your code loaded.  We very strongly recommend using GHCi to develop and debug your code.

In GHCi, we recommend using the following provided functions to develop and debug your code as you work on the assignment:

### `typeOfExpr`

The `typeOfExpr` function takes an expression, represented as a Nano AST of type `Expr`, and infers the type of the expression, passing the `preludeTypes` type environment.

```haskell
ghci> typeOfExpr (EBin Plus (EInt 1) (EInt 2))
Int
```

### `typeOfString`

Since it would be annoying to always have to write out ASTs for Nano programs, there's also a `typeOfString` helper function that takes a string, parses it into a Nano expression, and then infers the type of the expression.

For example, this will work once you correctly implement the `EBool` case of `infer`:

```haskell
ghci> typeOfString "True"
Bool
```

Most Nano programs will exercise more parts of `infer`.  For example, adding two numbers requires the `EApp` case of `infer` to be implemented (since `1 + 2` is an `EBin` expression, and the `EBin` case, which is implemented for you, leverages the `EApp` case).

Once you've implemented the `EApp` case, this will work:

```haskell
>>> typeOfString "1 + 2"
Int
```

Once you've implemented `EApp` and `ELet`, this will work:

```
>>> typeOfString "let x = 1 in x + 2"
Int
```

Note that backslashes (`\`) are escape characters in Haskell strings, so you need to escape them with another backslash to write lambda expressions. For example, the lambda expression `\x -> x + 1` should be written as `"\\x -> x + 1"`.

Once you've implemented the `EApp` and `ELam` cases of `infer`, this should work:

```haskell
ghci> typeOfString "\\x -> x + 1"
(Int) -> Int
```

### `typeOfFile`

You can write your own Nano programs, save them in files, and call `typeOfFile` to type-check them.

The `typeOfFile` function takes a file path, reads the file's contents as a string, parses the string into a Nano AST, and type-checks the AST using `infer`, passing the `preludeTypes` type environment. This function is useful for testing your code with files.

```haskell
>>> typeOfFile "tests/input/3atest1.no"
Bool
```


