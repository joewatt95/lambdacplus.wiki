<!--
Note that the types corresponding to the universal and existential quantifiers in [[3]](#References) are actually _dependent types_.
Universal quantification is often modeled by the dependent Pi type, which generalizes the simple function type.
For an introduction to dependent types, we highly recommend Lean's documentation, [[5]](#References).
It succinctly describes the Pi type, as well as the Sigma type, which we mention below.
-->
<!--
In summary, all types come with data constructors and eliminators. Eliminators are sometimes called destructors, as in articles linked above.
The typing rules for these constructors are given in the introduction rules, and these correspond to introduction rules for logical connectives
in intuitionistic natural deduction.
Analogously, eliminators are defined via elimination rules, which correspond to elimination rules in natural deduction.

For instance, the data constructor for the simple function type is the lambda abstraction, and its introduction rule corresponds to implication introduction. Its eliminator is function applications, and this corresponds to modus ponens.
-->

# Types in λC+ and their Curry-Howard interpretation
λC+ provides 4 main types, namely
- Pi
- Sigma
- Exists
- Sum

Their syntax is summarized in the table below, along with their Curry-Howard interpretation.

![types and curry howard interpretation](https://latex2image-output.s3.amazonaws.com/img-E7GGgrZ7.png)

## Pi type
This type behaves just like the universal quantifier as described in the section on "Proof Terms" in [[3]](#References).
Note that this type is actually a _dependent type_ since the type of the output varies with that of the input expression.
If the input variable does not occur free in the output type, then we recover the simple function type, which models implication.

Expressions of the Pi type are functions, so the constructor corresponds to the function abstraction and elimination
corresponds to function application.

Pi types can be introduced like so
```
Pi x : A, B

Pi (x : A), B

Pi (x : A) (y : B) ... (z : C), D
```
where the 3rd is treated as an abbreviation for `Pi (x : A), Pi (y : B), ..., Pi (z : C), D`.

In the event where the output type does not depend on the input type, we can write `A -> B` to abbreviate
`Pi (_ : A), B`. Since the Pi type models universal quantification, we may also write `forall` instead of `Pi`.
The unicode symbol `∀` can also be used.

### Constructor
The data constructor is precisely the lambda abstraction, which we may write as
```
fun x => E

lambda x => E

λ x => E
```
We can also annotate the input type like so `fun (x : T) => E`.

As in other ML-like languages, all functions in λC+ are unary and automatically curried, so
`fun x (y : T) z => E` is treated as an abbreviation for `fun x => fun (y : T) => fun z => E`.
Note that we are allowed to mix type annotated inputs together with those that aren't type annotated.

### Eliminator
The eliminator for the Pi type is function application, which is written as `f x` as in other functional languages. 

## Sigma type
This generalize the simple pair type as described in [[2]](#References) in a similar way to how the Pi type generalizes
the simple function type.

Sigma types can be constructed via
```
Sigma x : A, B

Sigma (x : A), B

Sigma (x : A) (y : B) ... (z : C), D
```

As with the Pi type, the last one is treated as an abbreviation for `Sigma (x : A), Sigma (y : B), ..., Sigma (z : C), D`.

Expressions of the Sigma type `Sigma (x : A), B` are pairs, `(E1, E2)`, with `E1 : A` and `E2 : B[x ↦ E1]`, where we use `E2 : B[x ↦ E1]` to mean
`B` but with all free occurrences of `x` replaced by `E1`.
Notice that unlike the simple pair type, the type of the 2nd component is allowed to depend on the value of the first.


<!--
Given a predicate `P` and a type `A`, we can model the subset `{x ∈ A | P(x)}` via `Sigma (x : A), P x`.
The idea is that the first component is a witness and the 2nd component is a proof that the witness satisfies the property `P`.
-->

If the type of the second component doesn't depend on the value of the first, we recover the simple pair type,
which we can write as `A * B` or `A /\ B`. Both are taken to abbreviate `Sigma (_ : A), B`.

### Constructor
As with ordinary pairs, Sigmas are constructed using the pair constructor
```
(E1, E2)
```

### Eliminator
There are 2 eliminators for a pair, namely the projections
```
fst E

snd E
```

## Existential type
These behave identically to the existential quantifier in the section on "Proof Terms" in [[3]](#References).
This is actually a dependent variation of existential types as described in chapter 24 of [[4]](#References).

The syntax for existential types is as follows
```
exists x : A, B

exists (x : A), B

exists (x : A) (y : B) ... (z : C), D
```

As with Pi and Sigma, the last one is treated as an abbreviation for `exists (x : A), exists (y : B), ..., exists (z : C), D`.
Unicode is supported, so one can write `∃` instead of `exists`.

### Constructor
Following [[3]](#References), the constructor is a pair, which we denote using curly braces:
```
{E1, E2}
```
to distinguish it from pairs of the Sigma type.

### Eliminator
Similarly, the eliminator is expressed using curly braces:
```
let {x, y} := E in E'
```

## Sum type
### Constructor

### Eliminator


# References
1. [Natural deduction](http://www.cs.cmu.edu/~fp/courses/15317-f17/lectures/02-natded.pdf)
2. [Proofs as programs](http://www.cs.cmu.edu/~fp/courses/15317-f17/lectures/03-pap.pdf)
3. [Quantification](http://www.cs.cmu.edu/~fp/courses/15317-f17/lectures/06-quant.pdf)
4. [Types and Programming Languages](https://www.cis.upenn.edu/~bcpierce/tapl/)
5. [Theorem Proving in Lean - Dependent types](https://leanprover.github.io/theorem_proving_in_lean/dependent_type_theory.html#dependent-types)


---
# Grammar

```
main := stmt+
stmt := def_stmt | axiom_stmt | check_stmt | eval_stmt | theorem_stmt

def_stmt := 'def' var_name '=' expr | def var_name ':' expr '=' expr
axiom_stmt := 'axiom' var_name ':' expr
check_stmt := 'check' expr
eval_stmt := 'eval' expr
theorem_stmt := 'theorem' var_name expr ':' expr


expr := raw_expr | '(' expr ')' | fun_expr | pi_expr | proof_term
raw_expr := expr expr | let_expr | sigma_expr | pair_expr | type | fst | snd | var_name | ascription | expr arrow expr | inl | inr | match_expr | sum_expr | exists_pair_expr

fun_expr := fun arg+ '=>' expr
pi_expr := pi arg_annotated+ ',' expr
proof_term :=
    'assume' arg+ ',' expr |
    'have' var_name ':' expr ',' 'from' expr ',' |
    'have' expr ',' 'from' expr ',' expr |
    'show' expr ',' 'from' expr
let_expr :=
    let var_name ':=' expr in expr |
    let var_name ':' expr ':=' expr in expr |
    let '{' var_name ',' var_name '}' ':=' expr in expr
sigma_expr := sigma '('? var_name ':' expr ')'? ',' expr
pair_expr := '(' expr ',' expr ')'
sum_expr := expr '+' expr
match_expr := match expr 'with' '|' inl var_name '=>' expr '|' var_name '=>' expr 'End'
exists_pair_expr := '{' expr ',' expr '}'

arg := var_name | arg_annotated
arg_annotated := '(' var_name ':' expr ')'
ascription := '(' expr ':' expr ')'
type := 'Type' | 'Kind'
arrow := '->'
fun := 'fun' | 'λ' 
pi := 'Pi' 
let := 'let'
in := 'in'
sigma := 'Sigma' | 'Exists'
fst := 'fst'
snd := 'snd'
inl := 'inl'
inr := 'inr'
match := 'match'

var_name := <string>
```

# Overview and features

## Top level statements

## Expressions
