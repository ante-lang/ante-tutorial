# Chapter 4: Control-Flow

Up until now, our programs have been executing in a straight
line from top to bottom - let's change that.

Control-flow is a general term describing the order of
exection of a program. Right now we only have functions,
statements (roughly each line of a function), and expressions
(each thing that returns a value like `2 * 3`). Different
control-flow constructs let us skip over expressions or
repeat them many times.

## If

This one's simple. You can write `if <condition> then <a> else <b>` and
Ante will only execute `a` if `condition` is true. If it's false,
Ante executes `b` instead.

> [Example 4-1](./ex4-01.an)

```ante
main () =
    if 3 > 2 then
        println "3 is indeed greater than 2"
    else
        println "I must have failed math"
```

> Output: 3 is indeed greater than 2

The code after the `then` and before the `else` is called the
"then clause," and the code indented after the "else" is called
the "else clause." The expression as a whole is called an
"if expression."

Ifs are expressions because they result in a value just like
`1` or `2 * x` do. They evaluate to their then clause if their
condition is true, and the evaluate to their else clause otherwise.
Using this, we can rewrite example 4-01 into the following:

> [Example 4-02](./ex4-02.an)

```ante
main () =
    // You can get creative with the formatting too
    result = if 3 > 2
        then "3 is indeed greater than 2"
        else "I must have failed math"

    println result
```

> Output: 3 is indeed greater than 2

Ifs are extremely useful and probably the most common control-flow
construct you'll see. You can even omit the `else` clause if you
don't need one. What value does it evaluate to if you omit the else
clause? We can still take the value of the then-clause if
our condition is true, but there's no else-clause value any more if
it isn't. Because of this, if an else-clause is omitted, an `if` will
always result in the `Unit` value `()`.

> [Example 4-03](./ex4-03.an)

```ante
main () =
    result = if 1 != 2 then
        println "1 is not equal to 2"

    println result
```

> Output:
> 1 is not equal to 2
> ()

## Recursion (recursion.. recursion..)

Now here's a super powerful one... but with great power...
comes great responsibility.

Remember how we can call functions? It turns out, we can also
call the function we're currently in. This is called recursion:

> [Example 4-04](./ex4-04.an)

```ante
main () =
    println "woah"
    main ()
```

Before you run this program, try to guess what it'll do.

Let's work it out. So we start at the top of `main` and print out
"woah", ok, good so far. Then we call `main` which... prints out
"woah" again and calls `main` which prints "woah" again and - ok,
this runs forever. Make sure to stop this program if you ran it
either by hitting "Stop" on the website playground or Ctrl+c / Cmd+c
if you're running it directly.

This is the "great responsibility" part. If you're not careful,
recursion will keep going forever. We need to separate out a
_base case_ from our _recursive case_ if we want to prevent this.
We can do this with `if`:

> [Example 4-05](./ex4-05.an)

```ante
main () =
    countdown 3

countdown x =
    if x > 0 then
        print "${x} "
        countdown (x - 1)
```

> Output: 3 2 1

The `"${}"` syntax you see is _string interpolation_. It's a way of
formatting our integer `x` into a string. In this case so that we
print out `x` followed by a space each time.

Our `countdown` function does not run forever since it stops when
its argument reaches zero, and its argument decreases by `1` on each
recursive call.

When using recursion there is the concept of a "tail call." If a
recursive call is the very last thing in a function (like it is for
both `countdown` in example 4-05 and `main` in example 4-04), the recursion
will be able to be done more efficiently. Often this won't be noticeable,
but if you recur many times (usually on the order of thousands) in a
non-tail recursive call, your program will terminate with a stack
overflow.

> [Example 4-06](./ex4-06.an)

```ante
main () = assert_eq 13 (fib 7)

fib x =
    if x <= 1 then x
    else fib (x - 1) + fib (x - 2)
```

In the classic fibonacci function above, we see an example where
there are two recursive calls, and neither call is tail-recursive.
In this case, the two recursive calls end up being much more of
an issue than the lack of tail recursion since we end up repeating
a lot of work:

With an `x` value of:
- `1` we have 1 total `fib` call
- `2` we have 3 total calls (the initial + 2 recursive calls)
- `3` we have 5 total calls
- `4` we have 9 total calls
- `5` we have 15 total calls

In other words, the growth in the number of calls is exponential.
This is usually something you want to avoid while writing code
since it makes it very slow to compute any large answer
like `fib 50`.

## Loop and recur

We can often find ourselves in situations where a local recursive
function is helpful:

> [Example 4-07](./ex4-07.an)

```ante
main () =
    factorial x =
        if x == 1 then 1
        else x * factorial (x - 1)

    result = factorial 5
    assert_eq result 120
```

We can simplify the above example using Ante's `loop`/`recur` sugar.
`loop` in Ante is sugar for an immediately-invoked helper function.
`loop` takes the place of the function's name, and `recur` takes the
place of any recursive calls. We can specify each
`(parameter = argument)` pair afterward, spearated by a space.
If we leave out the `= argument` and parenthesis, it will look for
an existing variable in scope with the same name and use that as the
argument. Here's `factorial` rewritten:

> [Example 4-08](./ex4-08.an)

```ante
main () =
    result = loop (x = 5) ->
        if x == 1 then 1
        else x * recur (x - 1)

    assert_eq result 120
```

And here's an example showcasing using an existing variable in scope:

> [Example 4-09](./ex4-09.an)

```ante
main () =
    x = 5
    result = loop x ->
        if x == 1 then 1
        else x * recur (x - 1)

    assert_eq result 120
    assert_eq x 5
```

Note that although we can reference `x` without it being a parameter,
we need to have it as a parameter to the loop function so that we
can decrease it by 1 on each iteration. `x`'s value after the loop
is unchanged as usual.

## While loops

Less powerful, but more succinct than general recursion are
`while` loops. These have the form: `while <condition> do <body>`
and repeat the expression in their body while the given condition
is true. It is easy to write a `while` loop which runs forever:

> [Example 4-10](./ex4-10.an)

```ante
main () =
    while true do
        println "Hello!"
```

Writing one which terminates however requires either _effects_
or _mutation_ which are both covered later.

For now, I'll mention a trick to creating what is often called
a do-while loop which always runs the body at least once before
checking the condition. Some other languages require separate
features for this, but in Ante since you can start a block expression
nearly anywhere, you can just inline the body into the _condition_
of the while loop, and put the actual condition after:

> [Example 4-11](./ex4-11.an)

```ante
main () =
    while
        println "Hello!"
        false
    do ()
```

> Output: Hello!

We print `Hello!` before we finish evaluating the condition to `false`
and the loop stops. This rarely matters but it is a neat trick
to learn for when it does.

## For loops

For loops are perhaps the most common kind of loop in Ante.
They are in the form `for <pattern> in <stream> do <body>`
and iterate over a _stream_ of things. Streams will be covered
in more detail later, but for now you can think of them as
a collection of multiple items, rather than a single item.
For example, `1 .. 5` is a range of numbers from 1 to 5, but
excluding 5. In other words: `1, 2, 3, 4`.

Patterns will be covered in more detail in the next section,
but for now the `pattern` of a `for` loop is a variable
holding the current item in the stream.

> [Example 4-12](./ex4-12.an)

```ante
main () =
    for i in 0..3 do
        println i
```

> Output:
> 0
> 1
> 2

`for` loops may seem underwhelming now, but streams are very
pervasive in Ante so they'll only grow in usefulness as we
learn more about streams later on.

## Pattern matching

Finally, our last control-flow construct is _pattern matching_.
This can be done with a `match` expression, which is kind of
like a super-charged `if` expression.

`match` expressions are used to match a single value to a
matching _pattern_. Patterns can be one of several things:
an integer, a boolean, a name, or a _constructor_, possibly
with recursive patterns.

> [Example 4-13](./ex4-13.an)

```ante
main () =
    match 3
    | 1 -> println "3 is 1"
    | 4 -> println "3 is 4"
    | x -> println "actually, 3 is ${x}"
```

> Output: actually, 3 is 3

Each match pattern is separated with a `|` and the branch to
execute if it matches is to its right separated with a `->`.

Each pattern is checked in order so we check if `3` is `1`
first, and since it isn't we check if it's `4`, and since it isn't
we arrive at the final case. The final case is a _variable pattern_
and variable patterns match any value, binding that value to the
given name. So we get `x = 3` and run the println to get the
expected "actually, 3 is 3" result.

Match expressions are most commonly used for union types:

> [Example 4-14](./ex4-14.an)

```ante
main () =
    // Match expressions return the value of the matched branch
    result = match Some 42
        | Some 3 -> 100
        | None -> 200
        | Some 42 -> 300
        // `other` here matches any argument of `Some`
        | Some other -> other

    assert_eq result 300
```

This is due to another neat thing about pattern matching: if
we leave out a case, we'll get an error that we're missing
a case and the value may not be matched as a result. This helps
us avoid forgetting cases, particular for larger types.
Try it above by removing the final `Some other` case.

If we want to ignore that error, the tradition is to add a case
`| _ -> ()` at the end to match any value and do nothing.

Since constructor patterns can be arbitrarily nested, we can
match quite complex values:

> [Example 4-15](./ex4-15.an)

```ante
shared type Expr =
    | Var String
    | Int I32
    | Add Expr Expr
    | Mul Expr Expr

main () =
    expr = Expr.Add (Mul (Int 1) (Var "foo")) (Int 0)
    _ = simplify expr

simplify (expr: Expr) =
    match expr
    // Remove `+ 0` and keep simplifying the rest
    | Add e (Int 0)
    | Add (Int 0) e -> simplify e

    // Still need to cover the remainder of Adds without a `+0`!
    | Add l r -> Add (simplify l) (simplify r)

    // Remove `* 1` and keep simplifying the rest
    | Mul e (Int 1)
    | Mul (Int 1) e -> simplify e

    // Cover the remainder of multiplications that don't have a `*1`!
    | Mul l r -> Mul (simplify l) (simplify r)

    // And the remaining base cases leave `expr` unchanged
    | Var _ -> expr
    | Int _ -> expr
```

In `simplify` above we can match on multiple layers of the type
at once, matching `Add e (Int 0)` all at once. Also note that
we can combine multiple patterns with `|` (read as "or") so that
if an `Add` has a `Int 0` in either its first child `Expr` or second,
it goes to the same `simplify e` branch either way.

## Is

`match` can be cumbersome if you only want to check one pattern
against a value. Ante provides a `<expr> is <pattern>` sugar for
this case which returns `true` if the expression matches
the given pattern and binds any names in the pattern for the remainder
of the expression.

> [Example 4-16](./ex4-16.an)

```ante
is_zero expr =
    expr is Int 0

is_small expr =
    // `x` is in scope in any subsequent `and` clauses we write
    expr is Int x and x < 10
```

If used within an `if` expression, any variables bound will be
still defined within the then-clause:

> [Example 4-17](./ex4-17.an)

```ante
print_var expr =
    if expr is Var name then
        println name
```

You can also use `is` in the condition of a while-loop. `is` returns
`true` as long as the pattern matches, so the loop will keep running
as long as it still matches. Any variables bound in the pattern will
be in scope in the while body as well:

> [Example 4-18](./ex4-18.an)

```ante
main () =
    // `Vec`s and other mutable collections are covered in chapter 12
    print_backwards (Vec.of [4, 5, 6])

print_backwards (var numbers: Vec I32) =
    while pop numbers is Some elem do
        println elem
```

> Output:
> 6
> 5
> 4
