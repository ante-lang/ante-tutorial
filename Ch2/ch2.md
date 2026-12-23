# Chapter 2: Basics

## How code is organized and read

Programming is the process of writing code (text in a programming language) which instructs a
computer to do certain actions. We usually call the result a program, and running the program
is the computer reading the code and performing those actions.

For Ante specifically, programs consist of a collection of _definitions_ (a name and what that
name means), optionally organized into _modules_. Each module corresponds to a file on your
computer, and most larger programs consist of many such files, organized so people can find
what they're looking for more easily. From there, modules are collected into _libraries_
for others to use, or into an application to be run. Libraries aren't really direct concepts
in the programming lanugage, but are instead a term for other people's projects that they
make for others to use instead of starting from zero for every program.

If you create a project with `ante init` in a directory, it will create a project structure
resembling the following:

```ante
./MyProject
./MyProject/ante.toml
./MyProject/src/main.an
```

`MyProject` is the folder we were in when we called `ante init` on the command line,
`ante.toml` is a file ante created to identify the root of our
project, `src` is the folder all our source files (files with Ante source code in them)
go into, and `main.an` is our very first source file!

From here, we can create more source files under `src`, or nest them under more subfolders
like `src/my/new/dir/foo.an`. Each of these source files correspond to a "module" in Ante
lingo, though we'll go over modules more in-depth in [Chapter 5: Modules](../Ch5/ch5.md).
For now, it is enough to know that `src/main.an` is the only file we'll need to edit in
our text editor until then.

Speaking of `src/main.an`, let's open it:

> [Example 2-1](./ex2-1.an)

```ante
main () =
    println "Hello, World!"
```

Wow, stuff 😍!

This is a basic program, and we can run it by running `ante run` in the command-line
while in our project folder. You should see `Hello, World!` printed (displayed) in your terminal.

Again, we'll get into the details more later, but what is important here is we see
our first example of a definition: `main () = ...`, and it is a very special one!
`main` is the starting point of any program. When the computer goes to run some Ante code,
it looks for the main function and does what `main` tells it to do. In this case, it
prints a line (`println` hint, hint) to the terminal. Each line in a definition like `main`
is executed from top to bottom, so if we wanted we could copy and paste the last `println`
to the next line as well and have it print twice.

Recap: each program in Ante is organized into one or more _modules_ (files) which consist
of something called _definitions_. One special definition is called _main_, which is where
the computer starts running our program. The bodies of a definition are executed from top to bottom.

## Everyone's favorite: math!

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

## Comparisons and booleans

In addition to the basic arithmetic operators, there are also comparison operators: less-than (`<`),
greater-than (`>`), less-than or equal (`<=`), greater-than or equal (`>=`), is-equal-to (`==`), and
not-equal to (`!=`). Each of these operators return a _boolean_ result (`true` or `false`) for whether
the comparison you wrote is true or not. For example, `3 < 7` is `true`, `100 >= 42` is `false`,
`10 * 10 == 100` is `true`, and `42 * 69 != 1` is `true`.

Boolean values can only be `true` or `false` and have their own operators: `and`, `or`, and `not`.

- `a and b` is true if _both_ `a` and `b` are true
- `a or b` is true if _either_ `a` or `b` is true (or if both are true)
- `not a` is true only if `a` is false.

For example, `1 == 1 and 3 > 2` is `true`, `5 == 7 or 3 < 10` is `true`, and `not (true and false)` is also true.

The precedence of these operators is lower than arithmetic ones, so arithmetic gets grouped together
more tightly. `1 * 3 + 2 > 7 + 1 and 4 == 2` is the same as `(((1 * 3) + 2) > (7 + 1)) and (4 == 2)` for example.
Here's the whole precedence table of every operator so far, from highest precedence to lowest:

| Operator(s)          |
|----------------------|
| *, /                 |
| +, -                 |
| ==, !=, <, >, <=, >= |
| not                  |
| and                  |
| or                   |

Most comparison operators have the same precedence, but `and` has higher precedence than `or` so
`a and b or c and d` parses as `(a and b) or (c and d)`.

## Math lied to us (bit sizes, overflows)

Let's try some more math!
What is `1000 * 1000`: `1000000`! We can also use underscores as separators, so that is `1_000_000`, one
million! Typically underscore separators are used in place of commas (or periods, depending on your region)
to separate each group of 3 digits. Now let's try: `123456 * 654321`: `670_592_745`!
How about:

> [Example 2-3](./ex2-3.an)

```ante
main () =
    println (123_456_789 * 987_654_321)
```

Output: `Integer overflow`.

Wait a second. I don't know what the result should be, but I do know it shouldn't be two words
in English.

It turns out while numbers are magical, formless things in math, in the real world they require
space to write down, or for computers, to store them. Computers need to decide how big of a box
they're going to make to put something in ahead of time, and if the number grows beyond that box,
our program crashes with an integer overflow error!

> Integer overflow errors only occur when running the compiler in debug mode. In release mode,
> the compiler tries to make faster code which skips these checks, and does wrapping arithmetic instead.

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
numbers larger than this. If you do, there are ways (look up "arbitrary precision arithmetic"),
but the tradeoff for these is that calculations take up more space and are slower to execute.

> Which kind of integer you use is inferred from context. If you want to select a different kind
> though, you can use a suffix. `4_i64` is 4, but as a 64-bit signed integer. `123i8` is 123, but
> as a signed, 8-bit integer. The sizes available are 8-bit, 16-bit, 32-bit, and 64-bit. You can
> also use unsigned integers: `42_u32`. You typically only need to include a suffix on one integer
> and the rest of your expression will be inferred to all use the same type: `32_u64 * 10000 / 2 * 67`.

### Floats

Notably, if you try to do something like `7 / 2` you'll see the result printed out is `3`, not
`3.5`. This is because numbers in Ante (and most programming languages) are only integers by default.
If we want decimal answers, we need to use floats, which we can do by explicitly adding a `.0` on
each integer: `7.0 / 2.0` now gives `3.5` as expected.

You can also give floats type suffixes like you can with integers. In the case of floats, there
are only two: `f32` for 32-bit floats, and `f64` for 64-bit floats. Float literals without any
suffixes are again inferred from their context, or `f64` by default.

This tutorial won't go into how exactly floats are represented in binary, but feel free to look
it up elsewhere if you're curious! Instead, I want to highlight that _floats have some quirks_.
Specifically, let's try `0.1 + 0.2`:

> [Example 2-4](./ex2-4.an)

```ante
main () =
    println (0.57 * 100.0)
```

The output should be `57`, right? Well...:

Output: `56.9999`

Yikes. It turns out, some numbers that look clean in base 10 are irrational in binary (base 2).
For floats this means some arithmetic isn't always as clean as expected since we lose precision
when later digits are cut off to fit in the 64 bits the computer has given for our float to fit in.

This leads to confusing situations like:

> [Example 2-4](./ex2-4.an)

```ante
main () =
    println (0.1 + 0.2 == 0.3)
```

Printing `false`.

In spite of this, floats are still useful for many applications (do you care if the `sin` of some
angle is `0.0000000001` off?), but if you need exactness (e.g. you're working in the financial industry),
it is best to avoid them when possible.

## Variables

Although we can keep cramming our expressions onto one line, this quickly gets unwieldy.
We can break this up by defining _variables_ equal to the result of some expression.
The syntax for defining a variable is `<name> = <expression>` where `<name>` is any single
word as long as it starts with a lowercase later. It can contain 0-9 or underscores as well,
but names starting with capital letters are reserved for other things in Ante.

> [Example 2-5](./ex2-5.an)

```ante
main () =
    x = 6 * 6
    println (x / 2)
```

Output: `18`

Most programs get quite large so variables are extremely common to see, and you'll likely
end up seeing several of them even in very simple definitions.

When we define variables on a prior line, we can use them in any line after in `main`, even
in other variable definitions:

> [Example 2-6](./ex2-6.an)

```ante
main () =
    seven = 7
    one_hundred = seven * 10 + 30
    println (one_hundred - seven == 93)
```

Output: `93`

Unlike many other programming languages (but like math), variables cannot (by default) be
_mutated_. This is a fancy term meaning they essentially cannot be changed after you define
them. You _can_ opt-into mutation, but this is generally only needed for optimization, we'll
get to it much later in [Chapter 12: Mutability](../Ch12/ch12.md).

By the way, attempting to use a variable that you haven't defined gives you a _compiler error_:

> [Example 2-7](./ex2-7.an)

```ante
main () =
    println fourty_two
```

Output: 

```
Ch2/ex2-7.an:2:13
1 | main () =
2 |     println fourty_two      // error: `fourty_two` not found in scope
```

When the compiler gives an error, it prints part of our program to the terminal and annotates
it with what went wrong. For Ante, this happens before the program even runs. This is very useful for
larger programs where it may take us a long time until the computer executes the erroring line, or
we may never get to that part at all if it is hidden away somewhere. For Ante though, these errors
are all checked for statically and reported beforehand. In this case, the compiler is telling us that
the name `fourty_two` wasn't found "in scope." This means `fourty_two` wasn't defined anywhere it looked.
That makes sense, since we didn't define it after all. If we add a `fourty_two = 42` line before the
`println`, the error goes away and it prints `42` as expected.

## Functions

We've gone over _integers_, _booleans_, and _floats_ so far, and the next data type to introduce
is _functions_. These things are so important they named a whole paradigm after them: _functional
programming_. You can imagine in Ante, as a functional language, these are pretty important. Well,
they're important in all languages, and functional programming is about more than just functions,
etc., etc., enough pedentry, what are functions?

Functions are those things from math that take one or more _arguments_ and return a _result_.
Remember `f(x) = x * 2` from algebra? Functions in Ante are written similarly, but without
the parenthesis:

```ante
double x = x * 2
```

In programming, we also usually give functions more descriptive names than just `f`.
This helps us remember what they do later or without looking at the function's body
to see what it does. What does `double` do? It doubles an integer!

We can define functions with multiple arguments too, as well as functions with
multiple _statements_ (essentially multiple lines) in their body by indenting them:

```ante
/// Returns hours*60*60 + minutes*60 + seconds
total_seconds hours minutes seconds =
    total_minutes = hours * 60 + minutes
    total_minutes * 60 + seconds
```

The line starting with `///` above the function definition is a _documentation comment_.
These are comments written above a definition that document what that definition is for
others to hopefully understand it better. There are also regular comments written with
just two slashes: `// I am a comment`. Both of these continue to the end of the line,
so if you see a comment, there's no more code until the next line. An exception to this
is _multi-line comments_ which start with `/*` and end with `*/`. Between those two
delimiters you can write just about anything, newlines included, and the comment goes
on however many lines until the ending `*/` is found. `/* hello! I am a multi-line comment. *`

Ok, back to functions. 
Functions are neat because once we write them once, we can call them as many times as
we want with different input values. To call a function, write the function's name then
each argument separated by a space:

> [Example 2-8](./ex2-8.an)

```ante
main () =
    // We want the entire `total_seconds` call to be an argument to `println`
    // so we need to surround it with parenthesis.
    println (total_seconds 0 1 5)

    // Calls `total_seconds 1 5 7`
    result2 = total_seconds 1 (3 + 2) (10 - 3)
    println result

/// Returns hours*60*60 + minutes*60 + seconds
total_seconds hours minutes seconds =
    total_minutes = hours * 60 + minutes
    total_minutes * 60 + seconds
```

> From this point on, to save space, snippets will only include relevant portions of code.
> Follow the example's link above to see the full source code.

Output:

```
65
3907
```

You may also notice we were able to call `total_seconds` in `main`, even though it is defined
after `main` is. You can actually define things in any order, as long as they're not within
another function. If we changed the example above to the following, for example, we'd get
an error:

> [Example 2-9](./ex2-9.an)

```ante
main () =
    println (total_seconds 0 1 5)

    total_seconds hours minutes seconds =
        total_minutes = hours * 60 + minutes
        total_minutes * 60 + seconds
```

Output:

```
Ch2/ex2-9.an:2:14
1 | main () =
  |     // error: `total_seconds` not found in scope
2 |     println (total_seconds 0 1 5)

... [other errors omitted] ...
```

This is because functions are executed top to bottom, but outside of functions the compiler
can collect all the names that are defined at top-level since nothing is actually being
executed yet. This is to make organizing code easier. Languages which do not do this require
users to forward-declare names they want to use ahead of time, but this isn't necessary
in Ante.

## Declaration order

We can declare functions in any order we want, but convention says we should declare them
in a _top-down order_. In a top-down order, the entry-point function to the program or
some algorithm is usually at the very top of a module, and any helper functions that it
uses are below it. When declared this way, a programmer is able to find the general
architecture of a module more easily without needing to skip past many small but
unrelated helper functions first.

## The unit value

What is the `()` after `main`? This is called the unit value. Since all functions must have
at least one argument, it is convention to use this value when we want to define a function
which doesn't really need any arguments, like `main`. If we left off the `()`, we'd be
defining an ordinary variable, not a function. There's no need to worry about efficiency with
`()` either. It belongs to the `Unit` type, which is a zero-sized type. If that last sentence
means nothing to you, no worries. Just know that it is guaranteed to be optimized out by the compiler.

We use the unit value `()` both when defining a function like `main () = ...`, but also when
calling one. For example, if we wanted to call `main`, we'd write `main ()`. It's not typically
useful to call `main` itself, but there'll be other functions later on whose argument is the
unit value.

## Finding existing functions - libraries and the prelude!

"These function things are cool and all, but I feel like I'm starting from nothing over
here, do I gotta do everything myself?" - I hear you asking.

Well, worry not! Ante provides a library, the _standard library_, full of premade functions
(and a bunch of other things), all ready to use! Just about every program will use libraries
to get a jump start and avoid reinventing the wheel each time. The _standard library_ is just
the library provided by Ante itself. It is special in that it is automatically included in every
program.

Within the standard library, there is _the prelude_. This is a special part of the standard library
which is automatically imported into every file (we'll cover imports later in
[Chapter 5: Modules](../Ch5/ch5.md), but for now it just means we can refer to things in the prelude
by name instead of by full path).

To see what functions are in the prelude, let's navigate to its documentation
[here](https://antelang.org/docs/stdlib/prelude/#functions). There are a lot of new language concepts
here, so try to avoid getting overwhelmed. If you scroll around, we can find some useful functions:

- `println` - we've been using this already!
- `print` - `println`'s brother which prints to the screen but doesn't end the line afterward.
If you call `print` multiple times in a row like `print 1; print 2` it will print `12`!
- `;` - that weird thing I just used above! It is used to separate two statements on the same line!
And yes, operators are functions too!
- `+`, `-`, `*`, `/`, `%`: Our operators! Yep, these are all just functions too! Technically, each
of these belong to traits, but we'll get to those later!
- `max` (and `min`): Returns the larger (or smaller for `min`) number! `max 1 100` is `100`.
- `%%`: A convenience operator meaning `x % y == 0`, in other words, `x %% y` returns true
if `x` _evenly divides_ `y` with no remainder. So `18 %% 2` is `true` but `11 %% 4` is `false`.

... and many more! Try playing around with these! Exploring libraries like this is a very important
part of programming. You don't want to reimplement what has already been done for you! Typically,
developers may search the libraries they're using to see if what they're looking for already exists,
or google something like "max of two numbers in python." Unfortunately, Ante is very niche so googling
things likely won't work very well. So make sure to check the standard library's documentation, as well
as any other library you're using!

The standard library is much larger than just the prelude though. There's also the `Std.C` module
for example, which includes some utilities from the C programming language. That module can be found
by finding it on the "Contents" section on the left side of the page, or by navigating
to it directly [here](https://antelang.org/docs/stdlib/c/).
