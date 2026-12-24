# Chapter 3: Types

If you strayed at all from any of the examples and tried editing them for yourself,
you may have gotten messages like `error: main returns I32 but a Unit was expected`
or `error: Argument 2 has type String but I32 was expected` with `I32`, `Unit`, and
`String` all highlighted in blue. What are these blue things? And how does the
compiler know what is expected or not? Well, the blue things are _types_, and as
for the rest, let's get into it.

## What are these "type" things?

_Types_ are how Ante (and many programming languages) classify different kinds of
values. It does this because not all values are compatible in all situations.
For example, we can add two integers perfectly fine: `3 + 2`, but it doesn't
make sense to add an integer and a boolean: `3 + true`. Such an expression has
no good meaning at runtime, so the compiler issues an error instead letting you
know to fix the mistake.

Languages differ in when exactly these errors are issued. Some languagees like
Python are _dynamically typed_, which means these type errors are only issued
at runtime when the program is run, and even then they're only issued if the
problem line actually gets executed. Ante on the other hand, is an example of
a _statically typed_ language where all types are checked for you as the program
is compiled, before it is run. This helps catch any mistakes earlier and makes
making large changes to your program easier since you can be confident all your
changes at least type check.

## Primitive types

Anyways, Ante has many types. Here's a handy table of some basic ones:

- Signed integers:
  - `I8`: 8-bit signed integer, e.g. `0i8`. Min: `-128`, Max: `127`
  - `I16`: 16-bit signed integer, e.g. `12_i16`. Min: `-32_768`, Max: `32_767`
  - `I32`: 32-bit signed integer, e.g. `42`. Min: `-2_147_483_648`, Max: `2_147_483_647`
    - `I32` is the default integer kind if none is specified or required. E.g. if we say `3`, it is usually an `i32` unless we need something else like in `4u8 + 3`, in which case the `3` is a `U8` to match the number it is added to.
  - `I64`: 64-bit signed integer, e.g. `2_i64`. Min: `-9_223_372_036_854_775_808`, Max: `9_223_372_036_854_775_807`
  - `Isz`: pointer-sized signed integer. This is 64-bits on 64-bit systems, 32-bits on 32-bit ones, etc.
- Unsigned integers:
  - `U8`: 8-bit unsigned integer, e.g. `0u8`. Min: `0`, Max: `255`
  - `U16`: 16-bit unsigned integer, e.g. `12_i16`. Min: `0`, Max: `65535`
  - `U32`: 32-bit unsigned integer, e.g. `42`. Min: `0`, Max: `4_294_967_295`
  - `U64`: 64-bit unsigned integer, e.g. `2_i64`. Min: `0`, Max: `18_446_744_073_709_551_615`
  - `Usz`: pointer-sized unsigned integer. This is 64-bits on 64-bit systems, 32-bits on 32-bit ones, etc.

The odd maximum integers for each type and minimums for signed integers is just
due to how many you can fit into a given number of bits. The maximum value of
unsigned integers is always `2^bit_size - 1` because there are `2^bit_size` possible
values you can represent in that many bits, and one of them is `0` so we subtract one
to get the range `0, 1, 2, ..` instead of `1, 2, 3, ..`. Signed integers are similar
but one bit is reserved for the sign bit (positive or negative), so their maximum
is one power of 2 lower: `2^(bit_size - 1) - 1`. Their minimum is always a negative
power of two: `-2^(bit_size - 1)`. We don't need the final `- 1` because we already
saved a space for the zero value from the positive range.

Anyways, there are more types than just integers:
- Floating-point numbers:
  - `F32`: 32-bit floating point, e.g. `-12.78`, `0.0`, `0.1_f32`
  - `F64`: 64-bit floating point, e.g. `-5000000000.12`, `3.7_f64`, `7.2`
    - `F64` is the default floating point type if you don't specify `f32` at the end or the context doesn't require a specific one. It gives some more precision over `F32` so it is usually the one you want anyway unless you have a specific need for something smaller.
- `Bool`: `true` and `false`
- `Unit`: `()`
- Functions: `fn a -> b`
  - Functions are perhaps the most important type since most of type checking is built on
    checking a given _argument type_ matches a function's _parameter type_. The _argument type_
    is the type of value (argument) you pass to the function when you call it, while the
    _parameter type_ is the type that function requires (`a` in the annotation above). This
    is how the compiler knows what type is expected: it looks at the function you're calling to see what it requires.
    Replace the `a` in the function type with its parameter type, and `b` with what it returns.
    There can also be multiple parameters. For example, `fn I32 I32 -> I32` is a function that
    takes two 32-bit signed integers, and returns another - like `+` (yes, operators are functions!).
  - Closures: `fn a => b`
    - Functions that capture and use outside values are called _closures_. We'll go over these more
    later, but for now know that they have a fat arrow `=>` instead of the regular one `->` to stand
    in for the extra environment they capture.

> You may also see closures as `fn a [env] -> b`. This is a temporary syntax in the compiler
> used to name the environment type. This will eventually be removed.

## Type annotations

In addition to _static types_, Ante has _type inference_ so that you don't always need
to specify the types of things - the compiler can often figure it out for you. This is
how we've been getting by so far:

> [Example 3-1](./ex3-01.an)

```ante
foo x =
    println (x + 2u8)
```

The program above infers that `x` must be a `U8` since it is added to `2u8`, and
that `foo` must return a `Unit`, since that is what `println` returns. That means
`foo` must have type `fn U8 -> Unit`.

Sometimes though, we may want to manually annotate what type something should be.
There are many reasons we may want to do this but the most common one is that if
we write something incorrectly, the compiler may give us a clearer error message
instead of a confusing one, or inferring something to be a type we did not intend.

We can write a type annotation with `: <type>`. We can put it around parameters,
variables, functions, or arbitrary expressions:

> [Example 3-2](./ex3-02.an)

```ante
// We need `can Print` to print, but you can ignore it for now
foo2 (x: U8): Unit can Print =
    x2: U8 = x
    println (x2 : U8 + 2u8) : Unit
```

The example above may be a bit overboard. Often it is better to strike a balance
instead of specifying every possible type (well, we still could have gone even further
and specified `(println: fn U8 -> Unit)` above). It is best practice to leave out
types when they are obvious - which usually includes most local variables and
expression results. Specifying types on top-level functions is often a good idea
however, as it may improve error messages elsewhere. Rewritten with this new
style in mind we get:

> [Example 3-3](./ex3-03.an)

```ante
foo2 (x: U8): Unit can Print =
    x2 = x
    println (x2 + 2)
```

Much better.

I should note though, that this is just a suggestion. There are reasons to
write more annotations, e.g. they may help with learning or error messages in
some cases, and there are reasons to write fewer as well, e.g. when writing a
quick, small program like most of the examples in this tutorial.

## You can make your own!

We've just been going over some basic types so far, but did I mention you can make your
own types? In addition to function definitions, there are also _type definitions_ to
define a new type. The syntax for these is: `type <Name> <args> = <body>` where `<Name>`
must start with a capital letter, `<args>` is an optional list of type variables in case
you want to make a generic type, and `<body>` is what the type holds.

## Types with multiple things

The first kind of type you can define are ones that can hold possibly multiple things
at once. These are often called _struct types_ or _record types_. Let's define a type
`Person` and have every person have a name and an age:

> [Example 3-4](./ex3-04.an)

```ante
type Person =
    // name and age are called "fields" of this type
    name: String
    age: U8

main () =
    // We can construct values of a type by calling its
    // name as a function. Each argument must be given in order:
    bob = Person "Bob" 42

    // Alternatively, we can use "named constructor" syntax to
    // specify arguments by name in any order:
    alice = Person with name = "Alice", age = 96

    tejas = Person with
        name = "Tejas"  // No comma separator if indentation is used
        age = 25

    // We can access each field with `.`:
    assert_eq alice.name "Alice"
    assert_eq (bob.age + tejas.age) 67
```

Struct types are a very useful way to bundle data together when you
need many values at once that semantically represent something (like a person).

## Types that can be one of several things

In addition to types that can hold many things at once, Ante also supports
types that can hold _one of_ several things. Instead of holding both an
integer and a string, such a type may hold _either_ an integer or a string.
Each possible variant of the type must be named and separated with `|`.
These types are often called tagged-union types or sum types. We'll call
them union types here for short.

> [Example 3-5](./ex3-05.an)

```ante
// A shape is either a rectangle, triangle, or point
type Shape =
   // Names for each field (the two U32s) are optional
   | Rectangle U32 U32
   // But should be specified when non-obvious
   | Triangle (base: U32) (height: U32)
   | Point  // Variants do not even need to hold any data

main () =
    // We can construct values of a union type by calling the
    // specific variant we want as a function:
    square = Rectangle 5 5

    // We can use named constructor syntax as well, but only
    // on variants with named fields:
    triangle = Triangle with base = 3, height = 4

area shape =
    // Since we don't know what variant `shape` is, we can't use field
    // access to extract things like we can with structs. Instead, we
    // have to match on the possible variants to extract each field.
    // Pattern matching is covered in more detail in Chapter 4.
    match shape
    | Rectangle base width -> base * width
    | Triangle base height -> base * height / 2
    | Point -> 0
```

Sometimes, every variant may share a field. Instead of repeating the field
on every variant, you can write `with <field>: <Type>` afterward to add the 
field to every type:

> [Example 3-6](./ex3-06.an)

```ante
type Pet =
   | Dog (excitability: F64)
   | Cat (ambivalence: F64)
   with name: String, age: U8

main () =
    fido = Dog 0.95 "Fido" 2
    sir_pawsington = Cat with
        name = "Sir Pawsington, Esq. III"
        ambivalence = 0.99
        age = 7

    // You can access `with` fields with `.` without matching first:
    println fido.age
    println sir_pawsington.name
```

Sometimes, with larger types each `match` branch can get fairly large. It can be
helpful to break them up in that case, but what should the input of each function
be? We don't want to take the whole union since we'd have to re-match on it. It
turns out, each variant also has its own type we can use:

> [Example 3-7](./ex3-07.an)

```ante
type Shape =
   | Rectangle U32 U32
   | Triangle (base: U32) (height: U32)
   | Point

area shape =
    match shape
    | Rectangle ..r -> rectangle_area r
    | Triangle ..t -> triangle_area t
    | Point -> 0

// This is overkill for this small example, but it can be helpful to split up
// larger match expressions using this technique.
triangle_area (t: Shape.Triangle) = t.base * t.height / 2

// Each unnamed field is assigned a name starting from 0, counting up
rectangle_area (r: Shape.Rectangle) = r.0 * r.1
```

## Aliases

So far, we've been creating new types but sometimes we just want to give
another name to an existing one. The distinction matters when we write functions
accepting one type:

> [Example 3-8](./ex3-08.an)

```ante
type Age = n: U32

/// Create a new Age one greater than the previous
birthday (age: Age) =
    Age (age.n + 1)
```

If we call `birthday` with anything other than an `Age` we'd get a type error.
If we wanted `Age` to instead be usable as an integer without wrapping, we could
make it a _type alias_ instead:

> [Example 3-9](./ex3-09.an)

```ante
type Age = U32

/// We could also write `birthday (age: U32): U32`
birthday (age: Age): Age =
    age + 1

main () =
    a: Age = 3
    b: U32 = 42
    assert_eq (birthday a) 4
    assert_eq (birthday b) 43
```

## Type variables? How generic.

Let's try writing a function that doesn't use integers, floats, or booleans.
That means it can't do any math, so it's going to have to be pretty basic.
What about one that just returns whatever we give it?

> [Example 3-10](./ex3-10.an)

```ante
id x = x
```

What type should we give this function? If we say `(x: I32)`
then we can no longer pass in any other integer kinds, or floats, or booleans, etc.
Likewise, if we said `(x: Bool)` then that restricts us to only booleans.
Our `id` function should work with _any_ type though, after all, it should
just give us back whatever we give it. If we hover over `id` in our editor,
we can see that it actually has type `fn a -> a`. What is `a`?

`a` is a _type variable_. In much the same way we can have regular variables
holding values, we can have variables holding types (with some restrictions).
When we see `fn a -> a`, `a` is a stand-in for any possible type. We can
_instantiate_ `a` by setting it equal to a type, say `a = U32`, in which
case our function becomes `fn U32 -> U32`. We can instantiate it with anything,
even another function type: with `a = fn Bool -> Unit` we get `fn (fn Bool -> Unit) -> (fn Bool -> Unit)`.
This instantiation happens automatically whenever we call the function,
so without any extra work we can call `id` with any type:

> [Example 3-11](./ex3-11.an)

```ante
// If we wanted, we could annotate id's type explicitly as
// the following. Note that `t` can be any name as long as it starts with a lowercase character.
id (x: t): t = x

main () =
    println (id 5)
    println (id 42.7)
    println (id true)
    println (id ())
```

This feature is called _generics_ in many languages because you're writing functions
that are _generic_ over many types.

I want to finish by highlighting another advantage of type inference. If you don't know
what the type of a function should be, as we didn't with `id` originally, you can just
leave out its type and let the compiler infer it for you. This won't work if you have
an error in the function body, but it can be a useful tool if you get stuck! Note that
although we could specify `id (x: I32): I32 = x` as a valid type, and it'd only take in
signed, 32-bit integers, Ante infers the _most general type_ for us. In this case,
Ante infers `fn a -> a` since it is the most generic type.

## Generic type definitions

Remember the `<args>` part of the `type <Name> <args> = <body>` type definition syntax
from earlier? No example has used any so far, but this is where we'd put any generics
if we want our type to hold anything. For example, let's define a union that can be
either one thing, or two of the same thing:

> [Example 3-12](./ex3-12.an)

```ante
type OneOrTwo t =
   | One t
   | Two t t

main () =
    one_int = One 3
    two_strings = Two "foo" "bar"
```

A somewhat more useful type is `Maybe t`, which is defined in the Prelude.
A `Maybe t` is often used to represent an optional value such as a job,
which not every person may have:

> [Example 3-13](./ex3-13.an)

```ante
type Maybe t =
   | None
   | Some t

type Person =
    name: String
    age: U8
    job: Maybe String

main () =
    _ = Person "Jimothy" 32 None
    _ = Person "Nicolette" 28 (Some "electrician")
```

## Kinds

Just like values have types, types have _kinds_. There are many different types
but luckily there are only a few common _type kinds_:

- `type`: the common one. This includes `I8`, `U32`, `String`, `Maybe t`, `fn String => I8` etc.
- `U32`: A type-level integer often used for array lengths as in `Array 10 String` for an array of 10 strings.
- `effect`: an effect. Effects will be covered in more detail in Chapter 10, but they're the things that
  come after a function's optional `can` clause.
- places: These will also be covered in more detail in Chapter 11, but these are also a unique kind.

You can specify the kind of a type variable on a type definition using a kind annotation. As usual,
variables without an annotation will be inferred. If any kind would be valid (for example, if the
type variable is unused), it is defaulted to `type`.

> [Example 3-14](./ex3-14.an)

```ante
type MyType t (u: type) (e: effect) 'p =
    obj: t
    obj2: u
    function: fn Unit -> Unit can e
    temporary: ref 'p String
```

It is somewhat rare to have to specify a kind in practice.
