# Tests

## Running Tests

To run the tests, make sure you have [Lean 4](https://lean-lang.org/) installed.

From the exercise directory, run:

```bash
lake test
```

## Unfinished code

A stub has a `sorry` wherever your code goes.
You do not have to replace every `sorry` before you run the tests.
A test of a function or a theorem that still depends on a `sorry` fails with the message `Not finished yet`, and the other tests run as usual.
So in an exercise with several tasks, you can solve the first task, run the tests, and go on to the next task.

`lake test` and the online test runner report the same results.
In both, a `sorry` is the only thing that Lean may warn about: any other warning, such as an unused variable, is an error.
A solution is finished when no `sorry` is left, and until then the summary does not say `ALL TESTS PASSED`.
If every test passes but a `sorry` is left, for example in a lemma that no test uses, both report an error for each declaration that still uses it, such as `error: Lasagna.lean:9:4: declaration uses `sorry``.
`admit` and `stop` count as `sorry`.

A definition without parameters, such as `def total : Nat := sorry`, is computed when the test program starts.
While it is `sorry`, no test can run, and both report the same errors.
Define such values first.

## Seeing what your code computes

You can look at what your code computes while you work, as you would in any Lean project.

- `#eval` shows the value of an expression, such as `#eval remaining 10`.
  Your editor shows the result next to the line.
- `dbg_trace` prints a message each time a function runs, which helps to follow a recursion:

  ```lean
  def countDown : Nat → List Nat
    | 0 => [0]
    | n + 1 =>
      dbg_trace s!"countDown {n + 1}"
      (n + 1) :: countDown n
  ```

- `#guard_msgs` checks the output of an `#eval` against the result you expect, written in a comment above it.
  If the output differs, it is an error, with both versions shown.

  ```lean
  /-- info: 30 -/
  #guard_msgs in
  #eval remaining 10
  ```

`lake test` shows, under each test, what your code printed while that test ran.
The online test runner shows it too, and also shows the output of each `#eval` with the tests of the function it uses, in the first task that tests that function.
An `#eval` that uses no tested function is shown with the tests of the function above it.
The online test runner shows at most 500 characters of output for each test.

An `#eval` of a function that still depends on a `sorry` is an error, in your editor, under `lake test` and on the online test runner.
Remove or comment out such an `#eval` until you have written the function.

## Tests that do not finish

A test that takes too long is stopped, and fails with a message that asks whether there is a loop that never ends, or a recursion that never reaches its base case.
The other tests still run.
On the online test runner, a solution that Lean takes too long to check, for example because of an `#eval` that never ends, is stopped with a message that says so.

## Solving the exercise

A solution to an exercise is a Lean module.
The module's name is defined in an _import statement_ at the beginning of the test suite:

```lean
import LeanTest
import ExerciseName

open LeanTest

def exerciseNameTests : TestSuite :=
  (TestSuite.empty "ExerciseName")
  |>.addTest "first test" (do
        return assertEqual someVal (ExerciseName.someFun someArg1 someArg2))
    ...

def main : IO UInt32 := do
  runTestSuitesWithExitCode [exerciseNameTests]
```

In this example, the test file imports, in line 2, a module named `ExerciseName`.
The test `first test` calls a funcion `ExerciseName.someFun` with arguments `someArg1` and `someArg2`.
This `ExerciseName` before `someFun` is a namespace, defined in the module with the same name, i.e., `ExerciseName`.
This means you have to create a file named `ExerciseName.lean` that looks like this:

```lean
namespace ExerciseName

def someFun (someArg1 : Type1) (someArg2 : Type2) : ReturnType :=
    ...

end ExerciseName
```

Note that tests usually call one or more function with a number of arguments.
All of them are expected to be defined in the solution module, within a namespace with the same name as the module.

Each argument and the return value for each function has some type.
This might be one of the basic types in Lean (for example, `Nat`, `List Int` or `Option String`), or a user-defined type.

You will find a file with the correct name already in place in the same folder as the test module.
This file should have a _stub_ with most initial informations, so that you can use it as a starting point for your solution.

Just keep in mind that this stub is there just for you to get started. 
Feel free to change it completely if you think it is the right thing to do.

## Using packages

Lean projects using Lake may always import the standard library `Std`, which contains additional data structures, I/O and system APIs, and other basic utilities.
This import should be at the beginning of the file:

```lean
import Std

def someMap : Std.HashMap Int Nat := ...
```

In this example, the type `HashMap` is qualified with `Std`, the namespace where it is defined.
All resources in the standard library are in the same namespace, `Std`.

It is also possible to open a module so that all its data structures and functions are available without this namespace qualification:

```lean
import Std

open Std

def someSet : TreeSet String := ...
```

External packages are not directly available and must be added as a dependency in `lakefile.toml`.

While working locally, you can use any package you like.
The online test runner, however, has access to only the standard library `Std`.
