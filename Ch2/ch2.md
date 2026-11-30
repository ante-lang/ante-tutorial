# Chapter 2: Basics

### How code is organized and read

Programming is the process of writing code (text in a programming language) which instructs a
computer to do certain actions. We usually call the result a program, and running the program
is the computer reading the code and performing those actions.

For Ante specifically, programs consist of a collection of _definitions_ (a name and what that
name means), optionally organized into _modules_. Each module corresponds to a file on your
computer, and most larger programs consist of many such files, organized so people can find
what they're looking for more easily.

If you create a project with `ante init` in a directory, it will create a project structure
resembling the following:

```ante
./MyProject
./MyProject/ante.toml
./MyProject/src/main.an
```

`MyProject` is the folder we were in when we called `ante init` on the command line,
`ante.toml` is a file ante created to identify the root (top-level directory) of our
project, `src` is the folder all our source files (files with Ante source code in them)
go into, and `main.an` is our very first source file!

From here, we can create more source files under `src`, or nest them under more subfolders
like `src/my/new/dir/foo.an`. Each of these source files correspond to a "module" in Ante
lingo, though we'll go over modules more in-depth in [Chapter 5, Modules](../Ch5/ch5.md).
For now, it is enough to know that `src/main.an` is the only file we'll need to edit in
our text editor until then.

Speaking of `src/main.an`, let's open it:

> [Example 2-1](./ex2-1.an)

```ante
main () =
    print_to_stdout do
    println "Hello, World!"
```

> The `print_to_stdout do` line is temporary and will be removed in future versions

Wow, stuff 😍!

This is a basic program, and we can run it by running `ante run` in the command-line
while in our project folder. You should see `Hello, World!` printed (displayed) in your terminal.

Again, we'll get into the details more later, but what is important here is we see
our first example of a definition: `main () = ...`, and it is a very special one!
`main` is the starting point of any program. When the computer goes to run some Ante code,
it looks for the main function and does what `main` tells it to do. In this case, it
prints a line (`println` hint, hint) to the terminal. Each line in a definition like `main`
is executed from top to bottom, so we could copy and paste the last `println` to the next
line as well and have it print twice.

Recap: each program in Ante is organized into one or more _modules_ (files) which consist
of something called _definitions_. One special definition is called _main_, which is where
the computer starts running our program. The bodies of a definition are executed from top to bottom.

### Everyone's favorite: math!

Let's start editing `main.an` and make our program do something else!
Quick! What's the easiest thing you can think of? Ok, I can't hear you very
well through this tutorial-boundary, but I'm assuming you said math, right?
You _did_ say math, right?

Jokes aside, math is one of the easiest things to start out with since it doesn't require
learning much more than most of us were taught in primary school. We can write expressions
like `3 * 6` or `36 / 12` and Ante will follow the precedence of each operation as well
(remember PEMDAS?). So `4 + 2 * 3` is `10`, not `18`. And `1 + 1 + 1 * 0` is `2`, not `0`.
And `423 * 57 + 31176 - 5342 * 4` is... umm... carry the one... actually, I have a much
better idea! Let's make the computer do it for us! To do this, let's tell the computer to
_print_ (display) the result of that expression:

> [Example 2-2](./ex2-2.an)

```ante
main () =
    print_to_stdout do
    println (423 * 57 + 31176 - 5342 * 4)
```

> The parenthesis are required so `println` knows it should print the result of the _whole_
> expression, not just `423`. Without them, the computer sees `(println 423) * 57 + 31176 - 5342 * 4`,
> which doesn't make much sense.

Running this via `ante run`, we get `33919`. Sounds correct.

Try out some more math expressions (expressions are the things without `=`, those are equalities)
and see the results printed! Ante supports addition (`+`), subtraction `-`, multiplication `*`, 
division (`/`), and this weird thing called modulus (`%`). There are some more exotic operators
later but these are the math-related ones. Oh yeah, that modulus `%` thing is essentially a remainder
operator. `5 % 3` is `2` for example, because when you divide `5 / 3` you have a remainder of `2`.
Technically speaking, it differs a bit from a pure remainder operator because of how it handles
negatives. With modulus, `-5 % 3` is `1` (think adding 3 until the result is positive), while with
remainder, it is `-2` because we can put one `3` evenly into `-5` but then get `-2` left over which
doesn't divide evenly. This difference comes up rarely but generally modulus is the more useful
of the two since you know the result will always be `0`, `1`, or `2` when doing `n % 3` for some `n`.

### Math lied to us (bit sizes, overflows)

Let's try some more math!
What is `1000 * 1000`: `1000000`!
`123456 * 654321`: `670592745`!
How about:

> [Example 2-3](./ex2-3.an)

```ante
main () =
    print_to_stdout do
    println (123456789 * 987654321)
```

Output: `Integer overflow`.

Wait a second. I don't know what the result should be, but I do know it shouldn't be two words
in English.

It turns out while numbers are magical, formless things in math, in the real world they require
space to write down, or for computers, to store them. Computers need to decide how big of a box
they're going to make to put something in ahead of time, and if the number grows beyond that box,
our program crashes with an integer overflow error!

Integers by default in Ante are "signed, 32-bit integers." This means a single integer takes up
32-bits in memory. The "signed" part means one of those bits is reserved for a positive/negative sign.
There are also unsigned integers that trade off not having that sign bit for being able to represent
(positive) numbers that are a bit bigger.

This tutorial won't actually get into detail on how integers are represented in binary (though it
is very interesting! Consider looking it up elsewhere! Magic phrase: two's complement), suffice to
say that if you ever see an `Integer overflow` error, your number got too big and you need to
either use smaller numbers or tell the computer to make a bigger box for the integer to begin with.

One way we can tell the computer to give more space for our integer is by using signed, 64-bit
integers instead. This gives each integer twice the amount of space, but the largest integer
we can represent with it is significantly higher! With signed, 32-bit arithmetic, the largest
integer we can represent is `2^31 - 1` (Ante doesn't have a pow/`^` operator, so this is just
math notation). It is `31` instead of `32` since one bit is reserved for the sign, and the `- 1`
is an artifact of the two's complement representation. Raise that to 64 bits though, and the
largest number is `2^63 - 1` - much better! Realistically, you will very rarely need to users
numbers larger than this. If you do, there are ways (look up "arbitrarily sized integers" or
"arbitrarily sized arithmetic"), but the tradeoff for these is that calculations take up
more space and are slower to execute.

### Variables

WIP

### Functions

WIP

### Finding existing functions - documentation!
