# Chapter 1: Introduction

Welcome to this tutorial! This is intended to be an introduction
to the Ante programming language targetted toward a beginner
programmer. What this means is this tutorial will have explanations
not just about Ante itself, but also about general programming
topics where relevant, such as two's complement representation
for integers. This tutorial may not necessarily go into great detail
on these topics, so feel free to supplement it with other research.

This tutorial also contains recommendations on general coding
style and the use of tooling. By the end of this tutorial, a
reader should be able to write their own projects in Ante,
and write idiomatic, efficient code.

This tutorial is organized into several chapters, each covering
a large portion of the language. The ordering of chapters is
intended to teach users to write clean code with immutable types
first, then teach mutability, ownership, and borrowing later on
as an optimization method.

> Ante as a language is still very immature and is subject to change.
> This tutorial will be kept up to date to the best of my ability
> with changes in the language.

## What is Ante?

Ante is a functional programming language with an emphasis
on efficiency and readability. It has some unique features
covered later in this tutorial:

- Effects and effect handlers
- Ownership and borrowing
- Safe, shared mutability
- `shared` types

## Required tooling and setup

There are two ways to run Ante: locally, and in your browser.
Running in your browser can be done simply by going to the
language playground on Ante's website: https://antelang.org/playground/.
This is the easiest method when testing small examples, and it
always has the latest version of the compiler, but it does not
scale to projects with multiple files.

The other way is to set up the compiler locally. For this,
you'll need a few things:

1. The compiler itsef
2. The language server to provide you feedback as you're writing
3. A text editor

1 and 2 can be downloaded by going to Ante's github at
https://github.com/jfecher/ante and following the instructions
there to install the compiler locally. If you're having trouble
with LLVM, install the compiler without it by passing the
`--no-default-features` to cargo when building the compiler.

You'll also want to install the language server `ante-ls` locally.
You can build and install it by navigating to its subfolder in the
ante repository you downloaded.

From there you just need a text editor, and the world is your
oyster! Many options available but a popular one with an Ante
plugin is Visual Studio Code. Make sure to install the Ante plugin
from the marketplace. It needs a path to the `ante-ls` binary
you installed earlier if it isn't on your `$PATH`.

From there, you're ready to go!
