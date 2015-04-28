# Programming Language Theories
## 領域的初始探索
### Introduciton


#### Operational and Denotational Semantics
In order to formulate and discuss properties of a programming language,
the formal definition or interpretation that programming language must be given first.
The study of semantics precisely targets this problem.

There are (at least) two popular types of semantics: operational semantics and
denotational semantics. The operational semantics addresses the problem by giving
a reduction relation between terms that describes how a program should evaluate,
while the denotational semantics maps the given term to a mathematical object.

For example, given the language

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

1. [Semantics (computer science)](http://en.wikipedia.org/wiki/Semantics_(computer_science))

1. Robert Harper. *Practical Foundations for Programming Languages*. Cambridge University Press.

### Types and Logic

### Language Implementation

### Interesting Language Constructs

