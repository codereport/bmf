---
title: "From List Calculus to Array Calculi"
subtitle: "Bird's Algebraic Laws, the Theory of Lists, the Algebra of Programming, and the MoA/SaC Lineage"
author: "Compiled from Bird, Meertens, Gibbons, Mullin, and Scholz"
date: "March 2026"
geometry: margin=1in
fontsize: 11pt
documentclass: article
toc: true
toc-depth: 2
header-includes:
  - \usepackage{booktabs}
  - \usepackage{longtable}
  - \usepackage{enumitem}
  - \usepackage{amsmath,amssymb}
  - \usepackage{array}
  - \usepackage{mathtools}
  - \setlength{\parskip}{0.5em}
  - \setlength{\parindent}{0em}
---

\newpage

# Introduction

This document is a deep-dive survey of a connected family of ideas:

- Richard Bird's algebraic laws for program calculation.
- The list calculus of *An Introduction to the Theory of Lists*.
- The notational and methodological shift from early Bird--Meertens
  "Squiggol" to the relational style of *The Algebra of Programming*.
- Bird's lesser-known extension of the same program-calculation story from
  lists to arrays in the 1988 lectures.
- The parallel but distinct array-calculus line running from APL through
  Lenore Mullin's *Mathematics of Arrays* (MoA) and psi-calculus to
  Sven-Bodo Scholz's SaC.

The central claim of this survey is that these are not identical traditions,
but they are close neighbors. Bird's list work and Mullin's array work share
an algebraic ambition: begin with a clear specification, identify a small set
of structural operators, and derive efficient implementations by equational
reasoning. They diverge in what they take to be the primary structure of data.
Bird starts from inductive structure and recursion patterns such as map, fold,
scan, and homomorphism. Mullin starts from shape, indexing, and layout-neutral
array transformations.

Accordingly, this paper separates four layers that are often conflated:

1. **Bird's list calculus**: a calculus of list combinators and algebraic
   laws.
2. **Classic Squiggol/BMF notation**: the historical notation used in the
   mid-1980s list monographs.
3. **The Algebra of Programming (AoP)**: a later relational and categorical
   reformulation that is in the same lineage but not written in the old list
   notation.
4. **Array calculi**: a broader family including APL, Bird's own array
   lectures, and the MoA/psi-calculus/SaC line.

The practical payoff of disentangling these layers is conceptual clarity. It
explains why a page from *The Theory of Lists* looks APL-like, why a page from
*The Algebra of Programming* does not, why Bird can still be said to have an
"array calculus" in PRG-69, and why MoA and SaC should be understood as
related but separate descendants of the same algebraic impulse.

\bigskip

---

# 1. Genealogy in One Page

## The Short Historical Arc

The shortest accurate genealogy runs as follows:

1. **APL (Iverson)** contributed the compact array-oriented operator style,
   including slash for reduction and backslash for scan.
2. **Meertens and Bird** adapted the APL taste for concise operators to
   transformational programming over lists and other datatypes.
3. **Bird's list monographs** made the algebraic laws explicit: promotion,
   accumulation, Horner's Rule, homomorphism, duality, and fusion.
4. **Bird's 1988 lectures** generalized the story to arrays and trees.
5. **Bird and de Moor's AoP** shifted to relational and categorical notation
   for more general optimization problems.
6. **Mullin's MoA and psi-calculus** developed a different array-centered
   algebra based on shape and indexing.
7. **SaC** pursued a practical functional array language with compiler
   optimizations and explicitly cited MoA and psi-reduction in early work.

## What Is Shared

Across these lines, the shared themes are:

- whole-program transformation by algebraic law;
- compact notation as a "tool of thought";
- elimination of intermediate structures;
- concern with parallelism and structural decomposition;
- preference for datatype-generic or dimension-generic operators over
  ad hoc recursion.

## What Differs

The crucial differences are structural:

- **List calculus** reasons over an inductive datatype with constructors,
  concatenation, and folds.
- **AoP** reasons relationally and categorically over far more general
  datatype structure.
- **MoA** reasons by shape vectors, index maps, and array layout semantics.
- **SaC** is a programming language and compiler framework, not merely a
  pen-and-paper calculus.

## Significance

Once this genealogy is kept in view, many apparent contradictions disappear.
AoP is both "in the Bird--Meertens tradition" and "not written in classic
Squiggol". MoA is both "an array calculus" and "not Bird's list calculus
generalized". SaC is both "indebted to MoA" and "a separate language design
project with its own implementation agenda".

\newpage

---

# 2. Bird's List Calculus

**Primary source:** Richard Bird, *An Introduction to the Theory of Lists*
(PRG-56, 1986; Springer version 1987).

## What "List Calculus" Means Here

In Bird's setting, a calculus is not merely a notation. It is a package of:

- primitive list operators;
- equational definitions;
- algebraic laws that permit rewriting;
- standard derivation patterns for turning slow specifications into fast
  programs.

So "list calculus" here means an algebra of list operators in which proofs and
program derivations proceed by substitution of equals for equals.

The central operators are not arbitrary. They are chosen because they capture
recurring recursion schemes:

- concatenation;
- map;
- reduce/fold;
- filter;
- directed folds;
- accumulations/scans;
- prefixes, suffixes, and segments.

## Primitive Combinators

Bird's early list calculus revolves around a small set of combinators:

- `f*`: map `f` over a list;
- $\oplus/$: reduce a list using associative operator $\oplus$;
- $p \triangleleft$: filter by predicate `p`;
- directed reductions, corresponding to what later became `foldl` and `foldr`;
- directed accumulations, corresponding to what later became `scanl` and
  `scanr`;
- `inits`, `tails`, and `segs`.

This is one of the reasons the notation looks close to APL. The slash is not a
cosmetic flourish; it advertises the idea that aggregation is a structural
operator in its own right.

## Why It Counts as a Calculus

Bird explicitly wanted a system in which common derivation patterns could be
used the way one uses standard rules in integral calculus. The point was not
simply to define `map` and `fold`, but to establish reusable theorems such as:

- push a map through a concatenation;
- replace repeated reductions on overlapping prefixes with a single scan;
- identify when a function is a homomorphism;
- exploit distributivity to collapse a quadratic specification into a linear
  fold.

This is what separates the list calculus from mere functional programming
notation.

## The Bird--Meertens Connection

Jeremy Gibbons' *The School of Squiggol* is especially helpful here. He
describes BMF as a concise functional notation for equational derivation and
emphasizes that the notation was "wide-spectrum": some of it was close to
executable code, but some of it was designed as a higher-level notation for
calculation. That is exactly the role the list calculus plays in PRG-56.

## Significance

Bird's list calculus is the clearest locus of the early BMF ideal. It is the
place to look if one wants the most direct answer to questions like:

- What are the core laws?
- Why are slash and star used the way they are?
- What is meant by "scan lemma" or "promotion"?
- Why does the maximum segment sum derivation work?

\newpage

---

# 3. Bird's Core Algebraic Laws

Bird's later papers vary their notation, but the core laws remain remarkably
stable. This section gives the canonical list-level laws in modernized form,
together with the role each law plays.

## Map and Composition

### Map fusion

$$
\text{map}\;f \circ \text{map}\;g = \text{map}\;(f \circ g)
$$

This is the law that lets two full traversals collapse into one when the only
effect is elementwise transformation.

### Map promotion

$$
\text{map}\;f \circ \text{concat}
=
\text{concat} \circ \text{map}\;(\text{map}\;f)
$$

This is Bird's "promotion" idea in its most elementary form. A map over a
compound structure can be promoted into the components.

## Reduction and Homomorphism

### Reduce promotion

$$
\text{foldr}\;(\oplus)\;e \circ \text{concat}
=
\text{foldr}\;(\oplus)\;e \circ \text{map}\;(\text{foldr}\;(\oplus)\;e)
$$

This is the reduction counterpart of map promotion. It is the law that makes
divide-and-conquer and chunked evaluation algebraically visible.

### Homomorphism lemma

If `h` satisfies

$$
h(x \mathbin{+\!\!+} y) = h(x) \oplus h(y),
$$

then `h` can be factored as

$$
h = (\oplus/) \circ (f*)
$$

for a suitable `f`, and conversely every such factorization is a list
homomorphism.

This law is the bridge between structural decomposition and parallel
computation: once a function is a homomorphism, chunking and recombination are
algebraically justified.

## Directed Folds and Duality

### Duality lemma

$$
\text{foldl}\;(\oplus)\;e
=
\text{foldr}\;(\widetilde{\oplus})\;e \circ \text{reverse}
$$

where

$$
a \;\widetilde{\oplus}\; b = b \oplus a.
$$

This law states that left and right reduction are not alien operators but
duals.

## Scans and Accumulations

### Accumulation lemma

$$
\text{scanl}\;(\oplus)\;e
=
\text{map}\;(\text{foldl}\;(\oplus)\;e) \circ \text{inits}
$$

This is one of Bird's most practically important insights. The left side is a
linear-time accumulation; the right side is a clear but naive specification in
terms of all prefixes and a fold per prefix.

The law is therefore both a specification theorem and an optimization theorem.

### Last-fold identity

$$
\text{last} \circ \text{scanl}\;(\oplus)\;e = \text{foldl}\;(\oplus)\;e
$$

The scan contains the fold result as its final element.

## Distributivity and Horner's Rule

### Horner's Rule

If $\otimes$ distributes backwards over $\oplus$, then nested reduce-over-tail
patterns can be collapsed into a single directed fold.

In Bird's list-calculus idiom this is the move that turns a "reduce each tail,
then reduce again" specification into a linear-time computation.

It is called Horner's Rule because the structure mirrors polynomial evaluation,
but Bird deploys it as a general derivation pattern rather than a one-off
numerical trick.

## Fusion

### Fold fusion

Bird's 1989 paper and later books make fold fusion explicit in ordinary
functional notation:

$$
f \circ \text{foldr}\;g\;a = \text{foldr}\;h\;b
$$

provided the usual side conditions hold.

This law removes intermediate results between a producer and a consumer. In
practical optimization folklore, it is one of the most reusable laws in the
entire tradition.

### Fold--scan fusion

Bird's 1989 paper also gives a representative law fusing a fold after a scan
into a single fold over a pair-valued state. This is the law that makes the
maximum segment sum derivation end not merely with a scan, but with an
intermediate-structure-free linear pass.

## Significance

These laws are the stable nucleus of Bird's program-calculation enterprise.
They are the reason later notation changes matter less than they first appear
to. Whether the symbols are APL-like, "squiggly", Miranda-like, Haskell-like,
or categorical, the same small body of structural facts keeps reappearing.

\newpage

---

# 4. Why the Laws Matter: Maximum Segment Sum

The most famous Bird derivation is the maximum segment sum (MSS) problem. In
its specification-first form:

$$
\text{mss} = \max/ \circ \text{sum}* \circ \text{segs}.
$$

Read literally, this says:

1. generate every segment of a list;
2. compute the sum of each segment;
3. take the maximum.

This is clear, but cubic if implemented naively.

## The Standard Derivation Pattern

Bird's derivation proceeds by chaining laws:

1. expand `segs` into `concat . map tails . inits`;
2. use map promotion and reduce promotion;
3. use Horner's Rule on the inner tail computation;
4. use the scan lemma to replace repeated work over prefixes;
5. optionally use fold--scan fusion to remove the intermediate scan result.

The magic is not one clever trick but a small disciplined vocabulary of
reusable laws.

## What the Example Demonstrates

The MSS example demonstrates three things at once:

- laws can turn clarity into efficiency without ad hoc invention;
- scans are not merely "prefix sums" but optimization devices;
- the calculus is useful because several laws compose.

This is why MSS became the BMF canon example. It is short enough to fit on a
few pages, but rich enough to exhibit promotion, accumulation, Horner, and
fusion in one derivation.

## Significance

If one wants the emotional center of the Bird tradition, MSS is it. Many
communities have a signature derivation that shows why the style is worth
learning; for BMF, MSS plays that role.

\newpage

---

# 5. Notation: APL, Squiggol, Miranda, Haskell

One of the most common sources of confusion in this area is the assumption that
notation and method move in lockstep. They do not. The method stays relatively
stable while the notation changes several times.

## APL Origins

APL contributed the most visible symbolic inheritance:

- `+/` for reduction by addition;
- $\times/$ for product;
- $+\backslash$ for scan;
- array-wide operators as first-class notation.

This is the direct ancestor of Bird's use of slash for reduce.

## The Squiggol Period

In the mid-1980s, Bird and Meertens used a more explicitly symbolic notation:

- `f*` for map;
- $\oplus/$ for symmetric reduce;
- directional arrows over slash for left and right folds;
- doubled slash with arrows for scans.

This is what people usually mean by "Squiggol notation". It is list-calculus
friendly, concise, and historically tied to the BMF era.

## The Retreat to Functional Syntax

By 1988 and 1989, Bird had largely retreated to a more accessible notation:

- `map`
- `foldl`
- `foldr`
- `scanl`
- `scanr`

Jeremy Gibbons' history explains this shift as part of a broader ebb and flow:
the squiggles were elegant for insiders, but increasingly off-putting for most
readers.

## Why AoP Looks Different

By the time of *The Algebra of Programming*, the notation had shifted again,
this time not just from "squiggles" to ordinary functional syntax, but from a
list-focused algebra of functions to a relational/categorical algebra over much
broader datatype structure.

So the important distinction is:

- early Bird list papers: same method and often squiggly notation;
- 1989 Bird paper: same method, ordinary functional notation;
- AoP: same broad lineage, but a different formal surface and a broader
  mathematical setting.

## Significance

The lesson is that "Bird's laws", "Squiggol", and "AoP notation" are not
synonyms. They overlap historically, but they are not coextensive.

\newpage

---

# 6. The Algebra of Programming Is in the Lineage, But It Is Not Early Squiggol

**Primary source:** Bird and de Moor, *The Algebra of Programming* (1996,
dated 1997).

## The Apparent Puzzle

Readers often meet the older list papers first, then open AoP and feel they
have landed in a different tradition altogether. That impression is
understandable. AoP pages are filled with:

- relational composition;
- `pair`, `zip`, `listr`, `outr`, `wrap`, `nil`;
- categorical operators and datatype functors;
- pointfree relational calculations rather than list-operator equations.

The appearance is different because the mathematical framework is different.

## What Changed

AoP makes three large moves:

1. from **functions** to **relations** as the base mathematical object;
2. from list-specific recursion operators to datatype-generic constructions
   such as catamorphisms and anamorphisms;
3. from derivations centered on scans and folds to a larger theory of greedy
   algorithms, dynamic programming, and optimization.

## What Did Not Change

AoP is still recognizably in the Bird--Meertens school in three senses:

- it is still about program derivation by equational law;
- it still values compact pointfree expression;
- it still generalizes the same basic insights about structural operators and
  fusion.

Jeremy Gibbons' history captures this exactly: AoP is presented as the
culmination of the BMF effort, but also as a point at which the community
began to lose enthusiasm for both the squiggly notation and the relational
complexity.

## Why the User-Level Impression Is Correct

So the right answer to the common observation "AoP isn't using Squiggol" is:
yes, that is correct. AoP is not written in the old list-calculus notation.
It is best understood as a **later generalization in the same research line**,
not as a mere reprint of the 1986 list theory in new typography.

## Significance

This distinction matters historically. It explains why there was no real "AoP
Haskell edition" and "AoP BMF edition". There was one AoP book, but it sat
between earlier list-calculus papers and later Haskell-oriented presentations
of similar algorithmic ideas.

\newpage

---

# 7. Bird's Own Array Generalization

**Primary source:** Bird, *Lectures on Constructive Functional Programming*
(PRG-69, 1988).

## A Frequently Overlooked Fact

Bird did not stop at lists. In the third lecture of PRG-69 he explicitly
extends the theory to arrays, and later lectures continue to arrays and then
trees.

This matters because it shows that the Bird line does contain its own array
story. It is just not the same thing as MoA.

## What Bird Generalizes

PRG-69 develops:

- array accumulations along different axes;
- orthogonal accumulation laws;
- an array analogue of Horner's Rule;
- segment problems for arrays;
- later extensions to trees.

The array move therefore mirrors the list story:

- identify structural operators;
- prove their laws;
- use them to derive efficient programs.

## What Stays List-Like

Even in the array lectures, Bird's mental model remains recognizably tied to
the program-calculation tradition of folds, scans, and segmentation. The
generalization proceeds from known structural recursion ideas rather than from
an indexing algebra.

This is the sharp difference from MoA:

- Bird's arrays are a **generalization of the functional derivation story**;
- Mullin's arrays are an **index-and-shape calculus from the ground up**.

## Why This Section Matters

People sometimes say there is no Bird-style array calculus because the famous
list papers are list-centric. That is too strong. PRG-69 shows that Bird did
indeed pursue arrays. But he pursued them in his own idiom: accumulations,
orthogonality, segmentation, and generalized Horner reasoning.

## Significance

Bird's array lectures are the missing bridge between the list calculus and the
broader question "is there an array calculus?" The answer is yes, but there
are multiple such calculi, and Bird's is only one member of the family.

\newpage

---

# 8. Array Calculi Beyond Bird

If one asks for an "array calculus" in the way one asks for Bird's "list
calculus", the answer is plural rather than singular. There are several.

## The APL Tradition

APL is the oldest and most visible ancestor:

- arrays are fundamental values rather than lists in disguise;
- rank and axes matter directly;
- operations such as reduce, scan, transpose, reshape, and catenate are
  primitive;
- notation is rank-polymorphic and whole-array oriented.

APL therefore functions as a practical array algebra long before most PL
research communities framed the issue in those terms.

## What an Array Calculus Has to Explain

Compared with list calculus, array calculus must address extra structure:

- shape vectors;
- rank and axes;
- indexing;
- permutation and transpose;
- reshape and layout;
- reduction along a selected axis;
- broadcasting or shape agreement;
- cell structure rather than merely head/tail decomposition.

This is why list-calculus laws do not simply "scale up" without change.

## The Broad PL Research Family

Modern array-language research often presents these ideas in typed or compiler
oriented forms:

- data-parallel calculi;
- second-order array combinators;
- rank-polymorphic calculi;
- shape-aware intermediate languages.

Historically, however, the two most relevant names for the present discussion
are still APL and MoA.

## Significance

The right comparison is therefore not "Bird's list calculus versus no array
calculus", but "Bird's list calculus versus a family of array calculi whose
primitive notions are shape, rank, and indexing rather than list induction."

\newpage

---

# 9. Mathematics of Arrays and the psi-Calculus

**Primary source:** Lenore M. Restifo Mullin, *A Mathematics of Arrays*
(PhD dissertation, Syracuse, 1988).

## The Core Idea

Mullin's thesis treats arrays in terms of:

- shape;
- indexing;
- symbolic verification of `n`-dimensional array expressions.

Its headline technical move is to use the indexing function psi as a basis
for defining array operations. In later MoA exposition, the psi-calculus is
described as a "calculus of indexing with shapes".

## The Structural Contrast with Bird

Bird's list calculus begins with constructors and reductions over inductive
structure. Mullin's MoA begins with the fact that arrays are indexed objects of
fixed shape. Put bluntly:

- Bird asks how to calculate with **recursion patterns**;
- Mullin asks how to calculate with **shape and indexing**.

This difference is not superficial. It changes the most natural laws.

In Bird:

- `scanl f e = map (foldl f e) . inits`

is archetypal.

In MoA:

- the central simplifications involve rewriting array expressions through
  shape/index identities and reducing them toward lower-level indexing forms.

## DNF and ONF

Later MoA descriptions often distinguish:

- a denotational form, where arrays are viewed abstractly via shapes and
  index-to-value functions;
- an operational form, where layout and machine realization are made explicit.

This is one of the reasons MoA appealed to high-performance and parallel
computing researchers: it offered a bridge from algebraic expression to
concrete layout-sensitive implementation.

## Why psi Matters

The importance of psi is not merely symbolic. It expresses the thesis that
array operations can be reduced to disciplined reasoning about indexed access
and shape transformation. In that sense, psi is for MoA what slash and star
are for Bird's early list calculus: a compact emblem of the core structural
move.

## Significance

MoA is one of the strongest candidates for a genuine "array calculus" in the
same broad intellectual sense as Bird's list calculus: a compact structural
theory, explicit transformation laws, and a path from clear array
specifications to efficient implementation.

\newpage

---

# 10. SaC and Shape-Invariant Array Programming

**Primary sources:** Sven-Bodo Scholz's early SaC papers from the 1990s and
the later JFP article *Single Assignment C* (2003).

## What SaC Is

SaC is a strict functional language with syntax close to C and arrays as its
dominant data structure. It aims to combine:

- high-level array programming;
- efficient compilation;
- dimension-invariant or shape-invariant operators;
- fusion-like elimination of intermediate arrays.

SaC is thus not just an array calculus but a vehicle for implementing one.

## The Important Connection to MoA

An early Scholz paper from 1994 makes the connection quite plainly. When
discussing the elimination of intermediate arrays, Scholz writes that this kind
of optimization has a mathematical basis in the *Mathematics of Arrays*
(`Mul88`, `MT94`), "where it is called psi-reduction."

That sentence is important because it establishes, in a primary-ish SaC source,
that:

- MoA predates SaC;
- psi-reduction was recognized as relevant to array optimization;
- the SaC line explicitly cites Mullin's work rather than silently duplicating
  it.

## What SaC Adds

SaC contributes a different emphasis:

- language design with familiar C-like syntax;
- with-loops for shape-invariant array construction and transformation;
- compiler technology for loop fusion, scalarization, and intermediate-array
  elimination;
- practical performance claims against Fortran and Sisal.

So if MoA is a mathematically explicit array calculus, SaC is closer to a
programmable and compilable array language informed by such theory.

## Where SaC Sits Relative to Bird

SaC is much closer in surface spirit to APL-descended array languages than to
Bird's list calculus. Yet it shares with Bird the transformational ambition:
high-level structure should remain visible long enough for algebraic or
compiler transformations to remove unnecessary overhead.

## Significance

SaC belongs in this survey because it demonstrates that the algebraic
array-programming dream did not stop at notation or theorem proving. It became
part of a language-and-compiler agenda.

\newpage

---

# 11. Attribution and the Mullin/SaC Question

This is the section that requires the most caution.

## What Can Be Said Confidently

The public record accessible here supports the following:

- Mullin's dissertation on *A Mathematics of Arrays* dates from 1988.
- Mullin's later writing explicitly presents MoA and the psi-calculus as a
  mature framework for shape/index-based array reasoning.
- Early SaC papers cite Mullin's work and explicitly mention psi-reduction
  as the mathematical basis of a class of array optimizations.

## What Cannot Be Established Here

I did **not** find a reliable public source establishing:

- a formal plagiarism finding;
- a public statement from Mullin that I can cite with confidence as a settled
  accusation;
- a documented institutional judgment that ideas were stolen.

## The Careful Historical Reading

The safest conclusion is therefore this:

- there is a real technical lineage from MoA into the surrounding array
  optimization discussion that SaC inhabits;
- SaC did not emerge in a vacuum and did explicitly acknowledge MoA in early
  work;
- stronger claims about "idea stealing" belong to the realm of disputed
  recollection unless supported by more direct documentary evidence.

## Why This Distinction Matters

In intellectual history, attribution disputes often become noisier than the
technical work itself. The correct scholarly response is not to suppress the
question, but to distinguish clearly between:

- technical dependence,
- acknowledged influence,
- insufficient citation,
- and proven plagiarism or theft.

The material consulted here supports the first two much more clearly than the
last two.

## Significance

This cautious framing is not evasive. It is a way of keeping the historical
record usable. The Bird/MoA/SaC comparison is already rich without inflating
what the current evidence can bear.

\newpage

---

# 12. Comparative Synthesis

The following table gives the shortest comparative summary of the four
traditions discussed here.

| Tradition | Primary structure | Signature operators | Optimization story | Typical notation |
| --- | --- | --- | --- | --- |
| Bird list calculus | inductive lists | map, reduce, fold, scan, segments | promotion, accumulation, Horner, fusion | `f*`, $\oplus/$, later `map`/`foldl` |
| Classic BMF / Squiggol | same as above, widened to derivational notation | directed folds/scans, homomorphisms | pen-and-paper derivation | symbolic "squiggles" |
| AoP | relations and datatype functors | catamorphisms, anamorphisms, relational combinators | generic program derivation, greedy/DP theorems | relational pointfree notation |
| MoA / psi-calculus | shapes and indexing | psi, shape operations, index reduction | reduce array expressions toward efficient indexed forms | shape/index algebra |
| SaC | functional array language with compiler support | arrays, with-loops, shape-invariant operators | remove intermediate arrays by compiler transformation | C-like functional syntax |

## The Deep Structural Difference

The deepest difference is not syntax but the unit of reasoning:

- Bird reasons by **structural decomposition of recursive data**.
- Mullin reasons by **indexed access to fixed-shape objects**.
- AoP abstracts upward into **relational and categorical structure**.
- SaC descends downward into a **language and compiler implementation**.

## The Family Resemblance

Despite the differences, they share a family resemblance:

- concise structural operators;
- derivation over ad hoc coding;
- laws before low-level implementation;
- concern with intermediate structure elimination;
- compatibility with parallel and high-performance thinking.

## Significance

This is why these traditions are best studied together. They illuminate
different answers to the same large question: how can data-structure-sensitive
algebra guide program construction?

\newpage

---

# 13. Recommended Reading Order

For a reader coming to the area fresh, the following order is much more
illuminating than publication order alone:

## First Pass

1. Bird, *Algebraic Identities for Program Calculation* (1989).
2. Bird, *An Introduction to the Theory of Lists* (1986).
3. Gibbons, *The School of Squiggol* (2020).

This gives the laws, the full calculus, and the historical frame.

## Second Pass

4. Bird, *Lectures on Constructive Functional Programming* (1988), especially
   the array lecture.
5. Bird and de Moor, *The Algebra of Programming* (1996/1997).

This shows both the expansion to arrays/trees and the later relational turn.

## Third Pass

6. Mullin, *A Mathematics of Arrays* (1988).
7. Later MoA/psi expositions.
8. Early SaC papers plus the 2003 JFP article.

This gives the separate array-calculus line and its implementation-oriented
descendant.

## Significance

Read in this order, the technical story becomes much easier to parse:

- first the laws,
- then the list calculus,
- then the notational history,
- then the array generalizations,
- then the separate MoA/SaC array lineage.

\newpage

---

# Conclusion

The phrase "Bird's algebraic laws" names a stable body of derivational laws
that first achieved their clearest list-level statement in the mid-1980s.
Those laws constitute a genuine list calculus: a compact algebra of list
combinators used to calculate programs by equational rewriting.

The phrase "Squiggol" names, more narrowly, the historical style in which much
of that work was first notated. It is therefore possible for a work to belong
to the Bird--Meertens tradition without looking squiggly on the page.

That is exactly what happens in *The Algebra of Programming*. AoP is a late and
powerful development of the same broad derivational tradition, but it is not a
return to the 1986 list syntax. It is relational, pointfree, and categorical.

On the array side, there is no single universally accepted "array calculus",
but there are several serious candidates. Bird's own 1988 lectures show one
path: generalize the fold/scan/segment story to arrays. Mullin's MoA and
psi-calculus show another: build the theory around shape and indexing from
the outset. SaC then carries part of this array-oriented ambition into a
practical functional language and compiler design.

Taken together, these works form not one straight line but a braided history.
The braid has recurring themes---concise structural notation, equational
transformation, elimination of intermediate structures, and performance derived
from laws---but its strands do not collapse into a single notation or a single
formal system. Understanding that distinction is the key to reading the
literature without confusion.

\newpage

---

# Appendix A: Notation Crosswalk

| Idea | APL / early array style | Bird list calculus | 1989 / Haskell-ish Bird | AoP style | MoA / SaC neighborhood |
| --- | --- | --- | --- | --- | --- |
| map | array-wise primitive or each-like forms | `f*` | `map f` | functorial / relational lifting | elementwise operation or with-loop |
| reduce | $+/$, $\times/$ | $\oplus/$ | `foldr`, `foldl` | catamorphism / relational fold forms | reduction along shape/axis |
| scan | $+\backslash$ | directed double-slash forms | `scanl`, `scanr` | no single iconic symbol | prefix accumulation over axis |
| concat / flatten | catenate / ravel-like operations | `*/` | `concat` | datatype/relational constructors | catenate along axis |
| homomorphism | implicit in array algebra | $(\oplus/) \circ (f*)$ | same, alphabetized | algebra / catamorphism laws | shape/index preserving composition |
| indexing | primitive bracket indexing | secondary role | secondary role | present but not central | central, via psi |

\newpage

---

# Appendix B: Core Bird Laws in Modern Form

\begin{enumerate}[label=\textbf{L\arabic*.}]

\item \textbf{Map fusion}

$$
\text{map}\;f \circ \text{map}\;g = \text{map}\;(f \circ g)
$$

\item \textbf{Map promotion}

$$
\text{map}\;f \circ \text{concat}
=
\text{concat} \circ \text{map}\;(\text{map}\;f)
$$

\item \textbf{Reduce promotion}

$$
\text{foldr}\;(\oplus)\;e \circ \text{concat}
=
\text{foldr}\;(\oplus)\;e \circ \text{map}\;(\text{foldr}\;(\oplus)\;e)
$$

\item \textbf{Accumulation lemma}

$$
\text{scanl}\;(\oplus)\;e
=
\text{map}\;(\text{foldl}\;(\oplus)\;e) \circ \text{inits}
$$

\item \textbf{Last-fold identity}

$$
\text{last} \circ \text{scanl}\;(\oplus)\;e
=
\text{foldl}\;(\oplus)\;e
$$

\item \textbf{Homomorphism lemma}

$$
h = (\oplus/) \circ (f*)
\quad\iff\quad
h(x \mathbin{+\!\!+} y) = h(x) \oplus h(y)
$$

\item \textbf{Duality}

$$
\text{foldl}\;(\oplus)\;e
=
\text{foldr}\;(\widetilde{\oplus})\;e \circ \text{reverse}
$$

\item \textbf{Horner pattern}

Reduce-over-tails patterns that satisfy a backward distributivity side
condition can be collapsed to a single fold.

\item \textbf{Fold fusion}

$$
f \circ \text{foldr}\;g\;a = \text{foldr}\;h\;b
$$

subject to the usual side conditions.

\item \textbf{Fold--scan fusion}

A fold after a scan can often be fused into a single fold over an augmented
state space.

\end{enumerate}

\newpage

---

# References

- Richard S. Bird, "The Promotion and Accumulation Strategies in
  Transformational Programming," *ACM TOPLAS*, 1984, with addendum in 1985.
- Richard S. Bird, *An Introduction to the Theory of Lists*, PRG-56, 1986;
  Springer version 1987.
- Richard S. Bird, *A Calculus of Functions for Program Derivation*, PRG-64,
  1987.
- Richard S. Bird, *Lectures on Constructive Functional Programming*, PRG-69,
  1988.
- Richard S. Bird, "Algebraic Identities for Program Calculation,"
  *The Computer Journal*, 1989.
- Richard Bird and Oege de Moor, *The Algebra of Programming*, 1996/1997.
- Richard Bird, Oege de Moor, and Paul Hoogendijk, "Generic Functional
  Programming with Types and Relations," *Journal of Functional Programming*,
  1996.
- Jeremy Gibbons, "The School of Squiggol: A History of the Bird--Meertens
  Formalism," 2020.
- Lenore M. Restifo Mullin, *A Mathematics of Arrays*, PhD dissertation,
  Syracuse University, 1988.
- Lenore M. Mullin and James E. Raynolds, "Tensors and n-d Arrays: A
  Mathematics of Arrays (MoA), psi-Calculus and the Composition of Tensor and
  Array Operations," arXiv, 2009.
- Sven-Bodo Scholz, "Single Assignment C -- Functional Programming Using
  Imperative Style," 1994 workshop paper.
- Sven-Bodo Scholz, "On Defining Application-Specific High-Level Array
  Operations by Means of Shape-Invariant Programming Facilities," 1998.
- Sven-Bodo Scholz, "Single Assignment C: efficient support for high-level
  array operations in a functional setting," *Journal of Functional
  Programming*, 2003.
