# Tests

To run the tests, make sure you have Lean 4 installed.
You can refer to the [installation][installation] page for more information.

From the exercise directory, run:

```bash
lake test
```

You can run the tests before you have replaced every `sorry`.
A test of a function or a theorem that still depends on a `sorry` fails with the message `Not finished yet`, and the other tests run as usual.

Under each test, `lake test` shows what your code printed while the test ran, for example with `dbg_trace`.
The online test runner also shows the output of your `#eval` commands with the tests of the functions they use.
An `#eval` of a function that still depends on a `sorry` is an error, so remove it until you have written the function.

[installation]: https://exercism.io/tracks/lean/installation
