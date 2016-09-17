Sa, 16:30, Clovis, [Egga Hartung](https://twitter.com/egga_de)

# SOLID Principles

[Flipchart](https://goo.gl/photos/5BmwFb1r2t9kvkcM8)

We talked briefly about the SOLID principles to write code that can be refactored more easily.

Mentioned while talking about SOLID principles: [Barbara Liskov](https://en.wikipedia.org/wiki/Barbara_Liskov)

# Racing Car Katas

[Flipchart](https://goo.gl/photos/HrSWsQEr44xz4JkV6)

A very good exercise to recognize and fix violations of SOLID principles are the Racing Car Katas.

# No Mouse

Known from coderetreats is the constraint "No Mouse". It forces developers to learn and assign important shortcuts in their IDE or text editor. Especially the refactoring tools allow to do refactorings in baby steps. When each refactoring is broken down into small, atomic steps the build never breaks. We can release the code at any time (for example when a bugfix needs to be shipped quickly). Also it minimizes the risk of resetting the refactoring because "everything is broken" (big bang refactorings).

# Parallel Change

[Flipchart](https://goo.gl/photos/rXkHDPB4yHFxFX8AA)

A very useful technique from the book [Refactoring to patterns](https://www.goodreads.com/book/show/85041.Refactoring_to_Patterns) is the [parallel change](http://martinfowler.com/bliki/ParallelChange.html). Where a seemingly breaking change is implemented without ever having a failing test.