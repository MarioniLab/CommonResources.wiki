# Overview

This document provides an overview of the R coding style guide within the Marioni group.
It focuses on code in analysis scripts and one-off function files,
but the advice can also be applied to general package development.

# Syntax

Use `<-` for assignment instead of `=`.

- This facilitates static code analysis as variable assignments can be more distinguished easily from named function arguments. 
It also allows assignments in function calls, e.g.,

    ```r
    sum(x <- 1:50)
    x
    ```

Do **NOT** use `T` or `F`, use `TRUE` or `FALSE` instead.

- It should be fairly obvious that `T` and `F` are bad.

    ```r
    T <- FALSE # e.g., for Brachyury
    F <- TRUE # e.g., for F-statistics
    ```

Use `seq_along(x)` and `seq_len(n)` instead of `1:length(x)` and `1:n`, respectively.

- These are resistant to situations where `x` is empty or `n=0`. 
This edge-case correctness is critical for package code but occasionally happens even in analysis code.

# Whitespace rules

Always use four spaces for indenting. Do not use tabs.

- This avoids ugly ragged code on editors where tabs are not equivalent to four spaces.

Leave a space after any binary operators, e.g., `a <- b`, `a == b`, `a + b`.

- Improves readability.

Always use a space after a comma, e.g., `FUN(a, b, c)`.

- Improves readability.

Do not use a space after a named function argument, e.g., `FUN(x=a, y=b, c=z)`.

- Improves readability.

Do not use a space between the function name and the opening parentheses.

- Improves readability.
- The exception is that of basic flow-control constructs `if`, `while`, `for`, etc.
In such cases, it is more legible to leave a space between the construct and the opening parentheses.

Comments should be indented to the same level as the surrounding code.

- This makes it clearer that (i) a statement is a comment and (ii) that it refers to an indented block of code.

    ```r
    for (i in seq_len(10)) {
        # do something here.
        x <- i + 1L
    }
    ```

# Nomenclature

The following rules aim to avoid ambiguity between different types of objects during static code analysis.

- Class names should be written in camel case, starting with an upper-case letter, e.g., `MyClass`.
- Exported function names should be written in camel case, starting with a lower case letter, e.g., `myFunction`.
The exception is that of class constructors, which can follow the nomenclature of the class name.
- Arguments and variables should be written in lower-case with `.` or `_` separators between words.
- Variables or functions intended for internal use should be prefixed with `.`.

If these rules are violated, they should be violated consistently for a given project or package.

Needless to say, all R files should have the extension `.R`.

# Actual code

Minimize use of global variables.

- These are not amenable to static code analysis and problems related to them are difficult to debug.

Do not use `get` or `assign`.

- These are not amenable to static code analysis.
The worst case occurs when they are called from inside a function that `assign`s to the global environment,
as this side-effect is not visible from an inspection of the code.
Instead, multiple variables should be handled via lists in function returns and explicitly assigned to individual variables.

Functions should only use variables passed via arguments.

- Do not rely on variables in the global scope, as this results in difficult-to-predict behaviour:

   ```r
   y <- 10
   FUN <- function(x) x + y
   FUN(1) # gives 11
   y <- 20
   FUN(1) # gives 21
   y <- seq_len(50)
   FUN(1) # gives 2:51
   ```

# Miscellaneous

Lines should not be longer than 150 characters, including the indenting at the front.

- Improves readability.
