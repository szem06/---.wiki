
SATISFIABILITY 

with equivalent replacement



								 „You've got to accentuate the positive
								  Eliminate the negative
								  And latch on to the affirmative
								  Don't mess with Mr. In-Between”
								  Johnny Mercer


This is a short description of a polynomial SAT solver working with ER for those, who are familiar with the field of propositional logic and the usual notations. I'm working on a detailed version with definitions, proofs and examples as well.


Splitting
A split is an equivalent replacement, which doubles the size of the expression:
e <=> T⋀e <=> (Ai⋁¬Ai)⋀e <=> (Ai⋀e)⋁(¬Ai⋀e)

If e is a conjunctive normal form (CNF) and Ai is a variable (or atom) in it, then we can always use the absorption law and the unit propagation and get a simplified expression:
(Ai⋀e)⋁(¬Ai⋀e)<=>(Ai⋀e1)⋁(¬Ai⋀e2)  where e1 and e2 are free from Ai and ¬Ai. 

Since ei is a CNF, we can perform one more splitting and simplification:
(Ai⋀e1)⋁(¬Ai⋀e2)<=> T⋀((Ai⋀e1)⋁(¬Ai⋀e2)) <=> (Aj⋁¬Aj)⋀((Ai⋀e1)⋁(¬Ai⋀e2)) <=>
<=> ((Aj⋁¬Aj)⋀(Ai⋀e1))⋁((Aj⋁¬Aj)⋀(¬Ai⋀e2))<=> <=>(Aj⋀Ai⋀e11)⋁(¬Aj⋀Ai⋀e12)⋁(Aj⋀¬Ai⋀e21)⋁(¬Aj⋀¬Ai⋀e22)
where eij is free from Li and Lj,
and so on.

If eij=F, then we get a shorter expression, for example:
(Aj⋀Ai⋀e11)⋁(¬Aj⋀Ai⋀e12)⋁(Aj⋀¬Ai⋀e21)⋁(¬Aj⋀¬Ai⋀F)<=>
<=>(Aj⋀Ai⋀e11)⋁(¬Aj⋀Ai⋀e12)⋁(Aj⋀¬Ai⋀e21)⋁F<=>
<=>(Aj⋀Ai⋀e11)⋁(¬Aj⋀Ai⋀e12)⋁(Aj⋀¬Ai⋀e21).

If e has n variables, in the worst case after n-1 split we get a disjunctive normal form (DNF), I call it model-DNF or mDNF, which is equivalent to e, because of the transitivity of the equivalence. 
If this mDNF(e)=F, then e is unsatisfiable, otherwise it is satisfiable:
if mDNF(e)=Ai, then every I interpretation is a model of e, where I(Ai)=1,
if mDNF(e)=¬Ai, then every I interpretation is a model of e, where I(Ai)=0,
if mDNF(e)=L1⋀...⋀Ln then every I interpretation is a model of e, where 
I(Ai)=1 if Li=Ai and I(Aj)=0 if Li=¬Aj   1≤i,j≤n,
if mDNF(e)=m1⋁...⋁mn, then every I interpretation is a model of e, if it is a model of an mi 1≤i≤n.
Depending on the implementation, for a valid e expression with n variables mDNF(e)=T or it is a disjunction of 2^n direct subexpressions.


SAT solver based on equivalent replacement
mDNF algorithm:
1. e is a CNF with n variables
2. choose a disjunction from the CNF, take one of its variables, make a split with it on the whole expression, and simplify the resulting conjunctions
3. do we have a DNF yet?
3.a) if we do not, we have a CNF or a disjunction of some CNFs, so choose one of them and repeat from 2.
3.b) if we do, we have the mDNF, that is we can decide about satisfiability.

This mDNF algorithm can produce a huge expression after the first steps, but it certainly terminates after n-1 splits, that is in polynomial time.

Some equivalences, which can help with simplification:
e⋀e <=> e
e⋁e <=> e
e⋀¬e <=> F
e⋁¬e <=> T
e⋀F <=> F
e⋁T <=> T
e⋀T <=> e
e⋁F <=> e
e1⋀(e1⋁e2) <=> e1  		absorption law
e1⋀(¬e1⋁e2) <=> e1⋀e2  	unit propagation
(e1⋁e2)⋀(¬e1⋁e2) <=> e2
(e1⋁e2)⋀(¬e1⋁e2⋁e3) <=> (e1⋁e2)⋀(e2⋁e3)
(e1⋁e2)⋀(¬e1⋁e3)⋀(¬e2⋁e3) <=>(e1⋁e2)⋀e3
(e1⋁e2⋁...⋁en)⋀(¬e1⋁e0)⋀(¬e2⋁e0)⋀...⋀(¬en⋁e0) <=>(e1⋁e2⋁...⋁en)⋀e0

To begin the splitting with a frequent variable or with special disjunctions (if they are present in the expression) may also help to reduce the size of the expression.

Equivalences for splitting:

(e1⋁e2)⋀(¬e1⋁¬e2) <=>(e1⋀e2)⋁(¬e1⋀e2)
that is in this case we can split with two variables in one step, and instead of working with  three new  subexpressions it is enough to deal with one:
(e1⋁e2)⋀(¬e1⋁¬e2)⋀e <=>((e1⋀e2)⋁(¬e1⋀e2))⋀e<=>(e1⋀e2⋀e)⋁(¬e1⋀e2⋀e)

(e1⋁e2)⋀(e3⋁e4)⋀(¬e1⋁¬e3)⋀(¬e2⋁¬e4)<=>(e1⋀¬e2⋀¬e3⋀e4)⋁(¬e1⋀e2⋀e3⋀¬e4)
four variables in one step, and only one new expression in the case of these special subexpressions:
(e1⋁e2)⋀(e3⋁e4)⋀(¬e1⋁¬e3)⋀(¬e2⋁¬e4)⋀e<=>(e1⋀¬e2⋀¬e3⋀e4⋀e)⋁(¬e1⋀e2⋀e3⋀¬e4⋀e)
