# Programming Language Theories
## 領域的初始探索
### Introduciton


### Operational and Denotational Semantics
In order to formulate and discuss properties of a programming language,
the formal definition or interpretation that programming language must be given first.
The study of semantics precisely targets this problem.

There are (at least) two popular sorts of semantics: operational semantics and
denotational semantics. The operational semantics addresses the problem by giving
a reduction relation between terms that describes how a program should evaluate,
while the denotational semantics maps the given term to a mathematical object.

For example, given the language (inspired by [2])

```
e  ::=  z  |  s(e)
    |   e + e
```

One kind of operational semantics of `e` can be defined as

```
----- (zero)      zero is a number
z num


  n num
-------- (suc)    the successor of a number is a number
s(n) num


    e ~> e'
-------------
s(e) ~> s(e')


      e1 ~> e1'
--------------------- (+L)
e1 + e2  ~>  e1' + e2


-------------- (+z)
z + e2  ~>  e2


-------------------------- (+s)
s(e1) + e2  ~>  s(e1 + e2)
```

The denotational semantics might be given by a function `[[ _ ]] : e -> N`
that maps the given term into a natural number:

```
[[ _ ]]       : term -> N
[[ z ]]       = 0
[[ s(e) ]]    = 1 + [[ e ]]
[[ e1 + e2 ]] = [[ e1 ]] + [[ e2 ]]
```

More subtle issues will pop up when it comes to constructs like non-strict
semantics and recursive functions. For example, the following recursive program

```
f : N -> N
f(n) = if n = 0 then 1 else n * f(n-1)
```

does *not* directly give rise to a mathematical object

```
g : N -> N

         1,         if x = 0
g(x) = {
         x*g(x-1),  otherwise
```

for the meaning of `g(-1)` is unclear. Moreover, there might be multiple
functions satisfying the equation that `g` defines. Exactly which function
should `g` refer to is ambiguous.

**References**

1. [Semantics (computer science)](http://en.wikipedia.org/wiki/Semantics_(computer_science)).

1. Robert Harper. *Practical Foundations for Programming Languages*. Cambridge University Press.

### Types and Logic
On the one hand, operational semantics and denotational semantics concerns
the *dynamic* behavior of a programming language. On the other hand, type
system concerns the *static* behavior of a programming language [1].
[2] describes type systems as "a tractable syntactic method for proving the
absence of certain program behaviors by classifying phrases according to
the kinds of values they compute."

Type systems are often expected to be *sound* with respect to the dynamic
semantics, thus eliminating certain run time errors. From another
perspective, it is also possible to view type systems as *abstract values* [4],
even obtaining type systems via abstract interpretation, thus guarentee its
correctness.

In the 1960s, Howard made explicit the so called Curry-Howard Correspondence [3]
that related type systems of programming languages to natural deduction proof
systems. Along the line of Brouwer–Heyting–Kolmogorov interpretation, type systems
is used as proof systems where types correspond to propositions and terms
correspond to proofs. One such system is the dependent type system [5].

For example, let us extend the above language with lambda functions.

```
e  ::=  z  |  s(e)
    |   e + e
    |   x
    |   λx. e
    |   e e            ;  function application
```

Its (small step) operational semantics is extended to

```
    e1 ~> e1'
----------------- (app-L)
e1 e2  ~>  e1' e2


------------------------- (app)
(λx. e1) e2  ~>  e1[e2/x]
```

One possible type system classifies function types and numbers.
The types are

```
t  ::=  α | N         ; type variable, natural numbers
    |   t -> t        ; function. `->` associates to the right
```

with typing rules

```
----------
Γ |- z : N


Γ |- e : N
-------------
Γ |- s(e) : N


Γ |- e1 : N      Γ |- e2 : N
----------------------------
      Γ |- e1 + e2 : N


 x:t is in Γ
------------
 Γ |- x : t


  Γ, x:t1 |- e : t2
---------------------
Γ |- λx.e : t1 -> t2


Γ |- e1 : t1 -> t2      Γ |- e2 : t1
------------------------------------
          Γ |- e1 e2 : t2
```

If we suppress terms in typing rules and leave only types, the
result is an intuinistic (proof) deduction system for propositional
logic. This is one manifestation of the Curry-Howard correspondence.

**References**

1. Robert Harper. *Practical Foundations for Programming Languages*. Cambridge University Press.

1. Benjamin C. Pierce. *Types and Programming Languages*. The MIT Press

1. [Curry-Howard Correspondence](http://en.wikipedia.org/wiki/Curry%E2%80%93Howard_correspondence).

1. Oleg Kiselyov and Chung-chieh Shan. [Interpreting types as abstract values](http://okmij.org/ftp/Haskell/AlgorithmsH.html#teval). FLOLAC 2008 lecture.

1. [Dependent type](http://en.wikipedia.org/wiki/Dependent_type).

### Language Implementation
#### Stacking Features
#### Program Transformation: Continuation Passing Style
#### Abstract Machines
