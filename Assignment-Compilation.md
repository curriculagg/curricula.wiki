At a high level, the assignment compilation process takes an assignment and its included problems and does a transposition, aggregating the following components from the assignment each problem into single artifacts:

- **Instructions**: all `README.md` files in the assignment or its component problems is formatted into a single page of instructions.
  The `assets/` folders in the assignment and problems are merged into a single directory (be careful of overwritten resources, we don't have a good solution for this right now).
  This `README.md` composite and `assets/` directory are placed in an `instructions/` directory in the output destination.
  For example, if you compile an assignment `hw1` to `artifacts/hw1`, this step will create `artifacts/hw1/instructions/README.md` and `artifacts/hw1/instructions/assets/`.

- **Resources**: the resources directory from each problem will be copied to a `resources/` directory in the output destination and renamed to the problem `short`, which defaults to the name of its containing folder.
  Resources specified in the assignment will be copied to the root level of this `resources/` artifact.

- **Solution**: the solution is compiled pretty much the exact same way as the resources, the only difference being that the `README.md` from the assignment and each problem is first extracted and aggregated into a composite `README.md` in the `grading/` artifact.
  This functionality is intended to be used to create a "cheatsheet" for the assignment so that course staff can skim the solution structure without having to complete the assignment themselves.

- **Grading**: grading is aggregated the same way as the solution.
  The composite `README.md` from the `grading/` directories in the assignment and problem is intended to be used as a rubric for manual grading.
  An `index.json` is also generated for the `grading/` artifact.
  This file details the composite metadata of the assignment and its problems, and is used by the automated grader.

## Using the Compiler

Command-line access to the compiler is provided via the `curricula-shell` module, and makes compiling an assignment as simple as the following invocation:

```shell
curricula compile hw1/
```

More details are provided on the `curricula-shell` [repository page](https://github.com/csci104/curricula-shell).
