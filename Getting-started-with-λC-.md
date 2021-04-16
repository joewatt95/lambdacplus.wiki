# Curry-Howard correspondence
λC+ is a proof assistant in which one expresses theorems and proofs by way of the Curry-Howard correspondence.
This correspondence provides a strong connection between intuitionistic logic and typed lambda calculi, thus enabling interactive
theorem proving.

To operate λC+, one needs to have some understanding of the Curry-Howard correspondence.
The set of lecture notes by Prof Pfenning, [[1] - [3]](#References), forms
a good introduction to intuitionistic logic and Curry-Howard.
For readers who are familiar with the subject matter at hand, it may still be worth going through these notes as the notation and terminology used here will be similar to those found there.
One thing to note is that we call destructors eliminators instead, to be more in line with most of the literature on typed lambda calculi.

# Proving via Curry-Howard
A simple proof in λC+ looks something like
```lean
theorem A_implies_A :
-- For any proposition A, A implies A itself.
forall (A : Prop), A -> A :=
-- A proof of this proposition is a function which takes a proposition A and
-- a proof of `A` and then returns a proof of `A`.
  fun (A : Prop) (a : A) => a
```

Note that lines beginning with `--` are treated as comments.
One may notice that the syntax looks very much like other ML-like languages like OCaml. In fact, much of the syntax was heavily inspired
by the [Lean theorem prover](https://leanprover.github.io/).

Here, `A_implies_A` is the name of the theorem, and `forall (A : Prop), A -> A` is the formal statement of the theorem we
are trying to prove. The part that comes after the `:=` is the proof of theorem.

Remember that by the Curry-Howard correspondence, `forall (A : Prop), A -> A` is actually a _type_.
The proof, ie `fun (A : Prop) (a : A) => a`, is an _expression_ of that type.
With this in mind, in order to check a proof for correctness, the λC+ interpreter checks if the expression given as the proof has the annotated type.
Since λC+ accepts the above proof, it means that the function expression `fun (A : Prop) (a : A) => a` indeed has the ascribed type of `forall (A : Prop), A -> A`.

If instead, we wrote
```lean
theorem this_doesnt_work :
forall (A : Prop) (B : Prop), A -> B -> A :=
  fun (A : Prop) (B : Prop) (a : A) (b : B) => b
```

we get a cryptic error message saying
```
Error encountered at line 3, col 3 to 49.
Type mismatch! While typechecking the underlined expression, 
'fun (A : Prop) (B : Prop) (a : A) (b : B) => b' was inferred to have type '(∏ (A : Type), (∏ (B : Type), (∏ (a : A), (∏ (b : B), B))))'. 
It was expected to be 'forall (A : Prop) (B : Prop), A -> B -> A'.
```

Notice that a proof of the theorem (ie type) `forall (A : Prop) (B : Prop), A -> B -> A` should actually be a function that returns a proof of
`A`, but we returned `b` which has type `B`, ie `b` is a proof of `B`.
While the details of this error aren't so important at this point, what's important to note is that if your proof of the stated
theorem is incorrect, you will get a typing error like this one.

# Syntactic sugar


# References
1. [Natural deduction](http://www.cs.cmu.edu/~fp/courses/15317-f17/lectures/02-natded.pdf)
2. [Proofs as programs](http://www.cs.cmu.edu/~fp/courses/15317-f17/lectures/03-pap.pdf)
3. [Quantification](http://www.cs.cmu.edu/~fp/courses/15317-f17/lectures/06-quant.pdf)