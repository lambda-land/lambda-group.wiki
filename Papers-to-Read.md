This page collects papers that we may want to read in future reading groups.

## Links to external lists:
 * [Classic papers in PL and logic](https://www.cs.cmu.edu/~crary/819-f09/)
 * [Great Works in PL (Curated by Benjamin Pierce)](http://www.cis.upenn.edu/~bcpierce/courses/670Fall04/GreatWorksInPL.shtml)
 * [Papers we love: a bunch of great CS papers on a range of topics](https://github.com/papers-we-love/papers-we-love)
 * [Classic Papers in PL and Logic (Curated by Karl Crary)](https://dblp.uni-trier.de/db/conf/pldi/pldi2004best.html)

## Conferences to check:
  * ICFP
  * PLDI
  * POPL
  * OOPLSA
  * GPCE

## Specific Papers mentioned in Reading Group
 *  [Cardelli, Wegner, Understanding Types, Data Abstraction, and Polymorphism](http://lucacardelli.name/Papers/OnUnderstanding.A4.pdf)
    - This came up in reading group in reference to explaining modules with lambda calculus
 * [Linear Types can change the world!](http://www.cs.ioc.ee/ewscs/2010/mycroft/linear-2up.pdf)
    - Came up in reading group on Linearity Monad as a suggested introduction to the concept of linear types.
 * A Phil Wadler paper on System F
    - Reason: Eric doesn't know System F (ed: lies!)

## Let's see how well you really understand folds:
 * [Bananas and Lenses](http://axiom-wiki.newsynthesis.org/public/refs/Meijer-db-utwente-40501F46.pdf)
    - Reason: This paper is a classic FP paper and lays the foundation for much of the lens library and Foldable, Traversable type classes in haskell
 * [Third Homomorphism Theorem](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.45.2247&rep=rep1&type=pdf)
    - Reason: A pre-requisite for bananas-lenses this paper describes a theorem that allows you to know when you have a monoid. Again, very important for folds.
 * [Third Homomorphism Thoerem For Trees](http://www.prg.nii.ac.jp/publications/2009/popl09.pdf)
    - Reason: This paper describes the third homomorphism theorem for trees and even relates that to Zippers! Speaking of which...

## Monads
 * Free/Freer monad ([Oleg has a paper](http://okmij.org/ftp/Haskell/extensible/) but we might need some simpler background first)
    - Reason: Understand the free monad design pattern for DSLs, get insight into the relationships between monads, monad transformers, effects, etc.

## Old FP Papers:

* ["Deforestation: Transforming programs to eliminate trees"](https://link.springer.com/content/pdf/10.1007/3-540-19027-9_23.pdf) by Philip Wadler

## Type Level Programming
  * [Faking it: Simulating Dependent types in Haskell](https://dl.acm.org/citation.cfm?id=968421)

## Dependent Type Theory Papers
  * [Syntax and Semantics of Quantitative Type Thoery](https://bentnib.org/quantitative-type-theory.pdf)
    - Reason: Idris2, named [Blowden](https://github.com/edwinb/Blodwen) type system is based on this paper.
  * [Truth of a Proposition, Evidence of a Judgment, Validity of a Proof](https://archive-pml.github.io/martin-lof/pdfs/Truth-of-a-Proposition-Evidence-of-a-Judgment-1987.pdf)
  * [An algorithm for type-checking dependent types](https://www.sciencedirect.com/science/article/pii/0167642395000216?via%3Dihub)
  * [Local Type Inference](https://dl.acm.org/citation.cfm?id=268967)
  * [On Sense and Reference" (Über Sinn und Bedeutung)](https://ssl.uh.edu/~garson/SenseandReference.pdf)
  * [Constructive mathematics and computer programming](https://www.cs.tufts.edu/~nr/cs257/archive/per-martin-lof/constructive-math.pdf)
  * [Elimination with a motive](http://www.e-pig.org/downloads/elim.pdf)
  * [Computation and Reasoning: A Type Theory for Computer Science](https://www.amazon.com/Computation-Reasoning-Computer-International-Monographs/dp/0198538359) This is a book

## Generic Programming
  * [True Sums of Products](http://edsko.net/pubs/TrueSumsOfProducts.pdf)

## Type Theory Papers
  * [A Syntactic Approach to Type Soundness](https://web.eecs.umich.edu/~weimerw/2008-615/reading/wright92syntactic.pdf)

## Domain Specific Languages
  * [Reflect on Your Mistakes!](https://davidchristiansen.dk/drafts/error-reflection-submission.pdf)

## Category Theory
  * [Computation Types from a Logical Perspective](https://pdfs.semanticscholar.org/32d5/e11089a968dbcaa87105daf9ea401c9f32cc.pdf)

## Other Papers

* ["Differential Symbolic Execution"](https://dl.acm.org/citation.cfm?id=1453131) by Suzette Person, Matthew B. Dwyer, Sebastian G. Elbaum, and Corina S. Pasareanu
 * [Theorems For Free](http://delivery.acm.org/10.1145/100000/99404/p347-wadler.pdf?ip=71.237.204.135&id=99404&acc=ACTIVE%20SERVICE&key=B63ACEF81C6334F5%2E3B580BAC801349E4%2EB0DB106CB80D9271%2E4D4702B0C3E38B35&CFID=849510487&CFTOKEN=53983170&__acm__=1515517042_f603e1c4a3be58f468b697b6d631a4c0)
 * [Theorems For Free For Free](http://homepages.inf.ed.ac.uk/wadler/papers/parablame/parablame.pdf)
 * [Zippers](https://www.st.cs.uni-saarland.de/edu/seminare/2005/advanced-fp/docs/huet-zipper.pdf)
    - Reason: Another classic, should be mandatory reading. This paper describes a functional structure known as a zipper that allows one to move up, down left or right in a tree elegantly and efficiently. Zippers also form the basic tree structure used in the programming language Clojure.
 * [The Marriage of Effects and Monads](http://homepages.inf.ed.ac.uk/wadler/papers/effectstocl/effectstocl.pdf)
    - Reason: This paper is _the_ paper that relates Monads to Effects where they were previously separate lines of research.
 * [Hoare's hints on programming language design](https://web.eecs.umich.edu/~bchandra/courses/papers/Hoare_Hints.pdf)
    - Reason: Hoare's always a good read, and this paper details, comments on, and recommends solutions to many problems we still deal with today in PL design.
 * [Notation as a Tool of Thought](http://www.eecg.toronto.edu/~jzhu/csc326/readings/iverson.pdf)
    - Reason: Seems interesting and is a Turing award speech, although rather long this could fit for a reprieve from more technically minded papers.
  * [Trouble Shared is Trouble Halved](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=50092DF88672406B8486DED088B3E9E1?doi=10.1.1.10.1217&rep=rep1&type=pdf)
    - Reason: A functional pearl that describes a tree with shared nodes called a _nexus_. This sounds a lot like a Tag tree with explicit sharing and without dimensions.
* [Deriving Via](https://www.kosmikus.org/DerivingVia/deriving-via-paper.pdf)
   - It's on GHC's new "deriving via" feature, which is a super elegant solution to making Haskell's type class deriving mechanism extensible, without requiring anything yucky like Template Haskell or generic programming.
* [Type Safe Observable Sharing in Haskell](http://ku-fpg.github.io/files/Gill-09-TypeSafeReification.pdf)
* [Ghosts of Departed Proofs](https://kataskeue.com/gdp.pdf)
* [Incorrectness Logic](https://dl.acm.org/doi/pdf/10.1145/3371078?download=true)
    - We typically design type systems around what is correct....but what if we designed around what is incorrect?
* [RustBelt: Securing the Foundations of the Rust Programming Language](https://plv.mpi-sws.org/rustbelt/popl18/paper.pdf)
    - From POPL 2018. This paper was mentioned during topics discussion Spring 2020 (and Rust is interesting).

## Must Reads
 * [On the expressive power of programming languages](https://dl.acm.org/doi/10.5555/138490.138493)
 * [Types as Abstract Interpretations](https://www.irif.fr/~mellies/mpri/mpri-ens/articles/cousot-types-as-abstract-interpretations.pdf)