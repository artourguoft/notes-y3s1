# <u>Geometry of Linear Programming</u>
Let $\mathbf{a}$ be some **nonzero** vector in $\mathbb{R}^n$ representing the coefficients of a linear equation, and let $s$ be some scalar: 
- **Hyperplane:** the set $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}=s\}$ defines a hyperplane; the set of points $\mathbf{x}$ that satisfies the equation equaling $s$
	- Hyperplanes are necessarily subspaces (linear or affine), so the dimension $n$ here suggests the ambient space is $\mathbb{R}^{m}$ where $n=m-1$, but note by definition of a subspace they are $m-1$ dimensional objects in $m$ dimensional space; they are not the space $\mathbb{R}^{m-1}$ itself
	- The vector $\mathbf{a}$ is **perpendicular to the hyperplane** itself; consider $\mathbf{x}_{1},\mathbf{x}_{2}$ in the hyperplane, then $\mathbf{a}^{\top}\mathbf{x}_{1}=\mathbf{a}^{\top}\mathbf{x}_{2}$ from which $\mathbf{a}^{\top}(\mathbf{x}_{1}-\mathbf{x}_{2})=0$
	- Examples:
		- In $\mathbb{R}$ a hyperplane is a **point** 
		- In $\mathbb{R}^2$ a hyperplane is a **line** where with $a_{1},a_{2},s\in \mathbb{R}$ and $\mathbf{x}\in \mathbb{R}^2$, the line is $a_{1}x_{1}+a_{2}x_{2}=s$ or $\mathbf{a}^{\top}\mathbf{x}=s$
			- For a **horizontal line**, $a_{1}=0$ since $x_{1}$ is the $x$-axis, and all points with $x_{2}=\frac{s}{a_{2}}$ are solutions
			- For a **vertical line**, $a_{2}=0$ since $x_{2}$ is the $y$-axis, and all points with $x_{1}=\frac{s}{a_{1}}$ are solutions
		- In $\mathbb{R}^3$ a hyperplane is a **plane** where with $a_{1},a_{2},a_{3},s\in \mathbb{R}$ and $\mathbf{x}\in \mathbb{R}^3$, the plane is $a_{1}x_{1}+a_{2}x_{2}+a_{3}x_{3}=s$ or $\mathbf{a}^{\top}\mathbf{x}=s$ 
			- For a **horizontal plane**, $a_{1},a_{2}=0$ since $x_{1},x_{2}$ are the $x$ and $y$ axes, and all points with $x_{3}=\frac{s}{a_{3}}$ are solutions
- **Halfspace:** the set $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}\geq s\}$ defines a halfspace; the set of points $\mathbf{x}$ that satisfies the inequality being $\geq s$
	- Note, this is a **closed halfspace**, the other half of which is the set $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}< s\}$
	- We also define an **open halfspace** as the set $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}> s\}$, and the other half of which is $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}\leq s\}$
	- The boundary of its corresponding halfspaces is a hyperplane; for closed halfspaces this boundary is also contained in the halfspace
	- Note, halfspaces open in the **opposite direction** of $\mathbf{a}$ when in $\leq$ form (and vice versa for $\geq$)
  
We can also define a **line** by any two distinct points $\mathbf{x}_{1}\neq\mathbf{x}_{2}$ on the line, as the set $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{x}=\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}\text{ where }\lambda \in \mathbb{R}\}$
- Note $\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}=\mathbf{x}_{2}+\lambda(\mathbf{x}_{1}-\mathbf{x}_{2})$, so the whole line is all scalar multiples of the line segment connecting the two points
- With a modification to the range of $\lambda$ above to $\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{x}=\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}\text{ where }\lambda \in [0,1]\}$, we now have $\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}$ by definition being a weighted average of $\mathbf{x}_{1},\mathbf{x}_{2}$ and thus representing points along $\mathbf{x}_{2}-\mathbf{x}_{1}$ which is **only the line segment connecting** the two points
  
A set $S\subset \mathbb{R}^n$ is a **convex set** if for all $\mathbf{x}_{1}\neq\mathbf{x}_{2}\in S$ and any $\lambda \in[0,1]$, we have $\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}\in S$
- Thus the geometric interpretation is that a set is convex if any segment connecting any two of its elements is also contained entirely in the set
- Some important conclusions regarding interplay between convexity and linearity, along with their proofs (with previous assumptions on $\mathbf{x}_{1},\mathbf{x}_{2}$ and $\lambda$):
	- Trivially, **lines** are convex directly from the definition with two distinct points, and more generally:
	- **Hyperplanes** are convex sets:
		- Define a hyperplane $H:=\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}=s\}$ and let $\mathbf{x}_{1},\mathbf{x}_{2}\in H$; then $\lambda (\mathbf{a}^{\top}\mathbf{x}_{1})+(1-\lambda)(\mathbf{a}^{\top}\mathbf{x}_{2})=\lambda (s)+(1-\lambda)(s)=s$ as needed, by assumptions on $\mathbf{x}_{1},\mathbf{x}_{2}$ and on $\lambda$
	- **Halfspaces** are convex sets:
		- Define a closed halfspace $H:=\{ \mathbf{x}\in \mathbb{R}^n :\mathbf{a}^{\top}\mathbf{x}\geq s\}$ and let $\mathbf{x}_{1},\mathbf{x}_{2}\in H$; then $\lambda (\mathbf{a}^{\top}\mathbf{x}_{1})+(1-\lambda)(\mathbf{a}^{\top}\mathbf{x}_{2})\geq\lambda (s)+(1-\lambda)(s)=s$ as needed, by assumptions on $\mathbf{x}_{1},\mathbf{x}_{2}$ and on $\lambda$ (and by direction of inequality being preserved since both $\lambda,1-\lambda\geq 0$)
			- Same proofs follow for the other side of the halfspace, and for open halfspaces
	- The **intersection of convex sets** is convex:
		- Define convex sets $S_{1},\dots,S_{k}\in \mathbb{R}^n$ and let $\mathbf{x}_{1},\mathbf{x}_{2}\in \bigcap_{i=1}^kS_{i}$; then since each $S_{i}$ is convex, for all $i$ we have $\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}\in S_{i}$ which is directly the definition of $\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}\in \bigcap_{i=1}^kS_{i}$
	- The **set of solutions** $\mathbf{x}$ to a system of linear equalities is convex:
		- Define $S:=\{ \mathbf{x}\in \mathbb{R}^n: \mathbf{A}\mathbf{x}=\mathbf{b}\}$ where $\mathbf{A}\in \mathbb{R}^{m\times n}$ and $\mathbf{b}\in \mathbb{R}^m$; let $\mathbf{x}_{1},\mathbf{x}_{2}\in S$, then $\lambda(\mathbf{x}_{1})+(1-\lambda)(\mathbf{x}_{2})\in \mathbb{R}^n$ from which $\mathbf{A}\cdot(\lambda(\mathbf{x}_{1})+(1-\lambda)(\mathbf{x}_{2}))=\lambda\mathbf{A}\mathbf{x}_{1}+(1-\lambda)\mathbf{A}\mathbf{x}_{2}=\lambda \mathbf{b}+(1-\lambda)\mathbf{b}=\mathbf{b}$ as needed
		- This also applies to sets of solutions to systems of linear inequalities, with a similar proof

Let $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$ be vectors in $\mathbb{R}^n$ and let $a_{1},\dots,a_{k}\in \mathbb{R}_{\geq 0}$ and $\sum_{i=1}^ka_{i}=1$: 
- **Convex Combination:** the vector sum $\sum_{i=1}^ka_{i}\mathbf{x}_{i}$ is a convex combination of the vectors $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$
- **Convex Hull:** the set of **all** (ie. all permutations of $a_{i}$) such convex combinations $\{\mathbf{x}\in \mathbb{R}^n: \mathbf{x}=\sum_{i=1}^ka_{i}\mathbf{x}_{i}\wedge a_{1},\dots,a_{k}\in \mathbb{R}_{\geq 0}\wedge \sum_{i=1}^ka_{i}=1\}$ is the **convex hull** of the vectors $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$
	- The convex hull of the vectors $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$ is the **smallest convex set containing** all of $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$, which means that any convex set which contains $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$ must contain the convex hull; and that adding more vectors to $\mathbf{x}_{1},\dots,\mathbf{x}_{k}$ will **never** make the convex hull **smaller** (although interior points can be redundant)
- **Convex Polytope:** a convex hull of **finitely** many vectors
	- Convex polytopes are convex by definition, and they are also **bounded** meaning there exists a constants such that every component of every element of the polytope is less than or equal to the corresponding constant; in $\mathbb{R}^2$ and $\mathbb{R}^3$ this is easy to visualize as polytopes being bounded by some **rectangles** (although this applies to all dimensions!)
	- **Rectangle:** a rectangle in $\mathbb{R}^n$ is a set of the form $R:=\{ \mathbf{x}\in \mathbb{R}^n:a_{i}\leq x_{i}\leq b_{i}\text{ where }1\leq i\leq n \}$ meaning for each dimension there is a pair of constants bounding that component of every contained vector
		- Rectangles are convex polytopes; they are formed by all convex combinations of their finitely many vertices and they are bounded by definition
		- Formally we define a set $S\subseteq \mathbb{R}^n$ as **bounded** if it can be contained in a rectangle, and **unbounded** if it cannot be contained in any rectangle

**Polyhedron:** a set that can be described as $\bigcap_{i=1}^m \{ \mathbf{x}\in \mathbb{R}^n:\mathbf{a}_{i}^{\top}\mathbf{x}\leq b_{i}\}=\{ \mathbf{x}\in \mathbb{R}^n : \mathbf{A}\mathbf{x}\leq \mathbf{b}\}$ where $\mathbf{A}$ is an $m\times n$ matrix and $\mathbf{b}\in \mathbb{R}^m$
- So polyhedrons are **intersections of finitely many closed halfspaces** ($m$ halfspaces), and contain solutions to systems of $m$ linear inequalities
	- Recall, halfspaces are convex sets, and the intersection of convex sets is convex, therefore; **polyhedrons are convex sets** and we will refer to them as convex polyhedrons henceforth
- The simplest convex polyhedron is a single closed halfspace, so where $m=1$
- If a convex polyhedrons is **bounded** then by definition it is also a convex polytope defined by **all convex combinations of its finitely many extreme points** (more on extreme points later); it if its unbounded (ex. a single closed halfspace) then it is still a convex hull by definition but not a convex polytope
# <u>Linear Programming Problems</u>
**General Form:** find value(s) of $\mathbf{x}=x_{1},x_{2},\dots,x_{n}$ such that:
$$
\begin{aligned}
\text{max or min}\quad z=\mathbf{c}^{\top}\mathbf{x} \\
\mathbf{a}_{1}^{\top}\mathbf{x} \le b_{1} \\
\mathbf{a}_{2}^{\top}\mathbf{x} \ge b_{2} \\
\vdots \\
\mathbf{a}_{m}^{\top}\mathbf{x} = b_{m} \\
\mathbf{x} \ge \mathbf{0}
\end{aligned}
$$
Where each equality or inequality in the constraints chooses **any one** of the signs
- The **objective function** is the function to maximize or minimize
- The **constraints** are the set of the equalities or inequalities to be satisfied
- The **variables are all constrained** to be nonnegative as well, ie. $\mathbf{x}\geq 0$
- The objective function and constraints can also be expanded out into linear summations
	- The constraints can be compacted into $\mathbf{A}\mathbf{x}=\mathbf{b}$ if the sign is the same among all constraints (equality here), where $\mathbf{A}\in \mathbb{R}^{m\times n}$, $\mathbf{x}\in \mathbb{R}^n$ and $\mathbf{b}\in \mathbb{R}^m$
A vector that satisfies the constraints of an LPP is a **feasible solution**, the set of all feasible solutions is the **feasible set**, and the feasible solution that maximizes or minimizes the objective function as needed is the **optimal solution**
- The objective function is completely independent of the constraints and feasible set; there is not necessarily an intersection or any other relationship between them
	- The feasible set contains the optimal solution regardless of the objective function, but the optimal solution and value can change depending on the objective function

**Standard Form:**
$$
\begin{aligned}
\text{max}\quad z=\mathbf{c}^{\top}\mathbf{x} \\
\mathbf{A}\mathbf{x} \le \mathbf{b} \\
\mathbf{x} \ge \mathbf{0}
\end{aligned}
$$
**Canonical Form:**
$$
\begin{aligned}
\text{max}\quad z=\mathbf{c}^{\top}\mathbf{x} \\
\mathbf{A}\mathbf{x} = \mathbf{b} \\
\mathbf{x} \ge \mathbf{0}
\end{aligned}
$$
We do not have a standard or canonical form if we have an LPP where:
- The objective function is to be minimized
- The constraints vary between equalities, inequalities
- Some variables are not constrained to be nonnegative

However, we can show that **any general form LPP has an equivalent standard form**:
- Every minimization objective can be turned into a maximization objective, by observing that $\min\sum_{i=1}^nc_{i}x_{i}=-\max(-\sum_{i=1}^nc_{i}x_{i})$
- Any $\geq$ inequality $a_{1}x_{1}+a_{2}x_{2}+\dots+a_{n}x_{n}\geq b$ can simply be negated to get $-a_{1}x_{1}-a_{2}x_{2}-\dots-a_{n}x_{n}\leq -b$
- Any equality can be written as two inequalities, ie. $\sum_{i=1}^na_{i}x_{i}=b$ can be written in the constraints as $\sum_{i=1}^na_{i}x_{i}\geq b$ and $\sum_{i=1}^na_{i}x_{i}\leq b$ together
- If any variable $x_{i}$ is unconstrained, define it as $x_{i}=x_{i}^+ -x_{i}^-$ since any real number can be defined as the difference of two nonnegative reals, set $x_{i}^+,x_{i}^- \geq 0$, and update the variable constraints, all affected inequalities, and the objective function with this new expression

Any LPP also has an **equivalent canonical form**:
- In each inequality in the constraints we can introduce a **slack variable** $x_{n+j}$ where $j\in[1,m]$ per inequality, turning them into equalities and making the system of equations in up to $n+m$ unknowns, and introducing additional nonnegativity constraints (on each slack variable)
	- Note, all **slack variables must also be constrained to be nonnegative**; ie. to $x_{n+j}\geq 0$
		- Thus, slack variables have coefficient  $1$ while **surplus variables** have coefficient $-1$
	- The resulting coefficient matrix $\mathbf{A}$ is in $\mathbb{R}^{m\times(n+m)}$
	- The resulting objective function becomes $f:\mathbb{R}^{m\times(n+m)}\to \mathbb{R}$ where the coefficients of the slack variables are $0$ (but **still count for the dimension** of the domain!)

If any variable $x_{j}$ in inside an **absolute value** function, introduce $|x_{j}|=x_{j}^++x_{j}^-$ with $x_{j}^+,x_{j}^- \geq 0$ and replace across the LPP
- In these cases $x_{j}$ will necessarily be free; if it was constrained to begin with, the absolute value would be immediately resolved


**Convex Function:** a function $f:S\subseteq \mathbb{R}^n\to \mathbb{R}$ defined on a convex set $S$ is a convex function if for all $\mathbf{x}_{1},\mathbf{x}_{2}\in S$ and $\lambda \in[0,1]$ we have $f(\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2})\leq \lambda f(\mathbf{x}_{1})+(1-\lambda)f(\mathbf{x}_{2})$
- Then consider that a standard **linear function** $f:\mathbb{R}^n\to \mathbb{R}$ of the form $f(\mathbf{x})=\mathbf{a}^{\top}\mathbf{x}$ is convex, directly from the definition above
- Let $f_{1},f_{2},\dots,f_{k}:\mathbb{R}^n\to \mathbb{R}$ be convex linear or affine functions, and let $g$ be a **piecewise linear convex function** defined over various intervals by these functions, then:
	- Then the function $z=\max(f_{1},f_{2},\dots,f_{k})$ is **also a convex function**, and **minimizing** said function is the same as solving a **standard LPP where each function is a constraint**
		- Each function must satisfy $f_{i}=\mathbf{a}_{i}^{\top}\mathbf{x}\leq z$ by definition at the solution(s), so each constraint is $\mathbf{a}_{i}^{\top}\mathbf{x}-z\leq 0$ (or $\leq$ some number, for affine $f_{i}$)
		- The objective is to negate the minimization of $\max(-z)$, ie. find the smallest value that the maximum of all the functions hits
		- Note $z$ is a new variable here, so we must also constrain $z=z^+ -z^-$ where $z^+,z^- \geq 0$ and replace $z$ above with this
	- Note, this theorem also applies for nonlinear $f_{1},f_{2},\dots,f_{k}:\mathbb{R}^n\to \mathbb{R}$, but
	- Also note that piecewise linear convex functions can **approximate any convex function**
# <u>Extreme Point Theorem</u>
The set of all points that satisfies the constraints on an LPP is the **intersection of closed halfspaces and hyperplanes**; recall, both are convex sets and the intersection of convex sets is convex, thus the **feasible set is convex** if it is nonempty
- Specifically, nonempty **feasible sets are convex polyhedrons** defined by all convex combinations of their **finitely many extreme points**, and if the polyhedron is **bounded** then the feasible set is a **convex polytope**

**Extreme Point:** a point $\mathbf{u}$ in a convex set $S\subseteq \mathbb{R}^n$ is an extreme point iff it is **not an interior point of any line segment** contained fully in $S$
- The geometric intuition; you cannot draw a line segment that is entirely contained in $S$, in which an extreme point is contained in the interior
- Formally a point $\mathbf{u}$ is an extreme point if $\neg \exists \mathbf{x}_{1}\neq\mathbf{x}_{2}\in S,\mathbf{u}=\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}$ for any $\lambda \in(0,1)$, ie. $\mathbf{u}$ is **not** a convex combination of **other points** in $S$ 
- Ex. the unit sphere encasing the unit ball $\{ \mathbf{x}\in \mathbb{R}^3:||\mathbf{x}||\leq 1\}$ is made entirely of extreme points of the ball

**Extreme Point Theorem:** let $S\subseteq \mathbb{R}^n$ be the feasible set of a general LPP
1. **If** $S$ is nonempty and **bounded** (is a convex polytope), **then** an optimal solution exists and occurs at an extreme point
2. **If** $S$ is nonempty and **not bounded** (is a convex polyhedron) and **if** an optimal solution exists, **then** an optimal solution occurs at an extreme point
3. **If** an optimal solution **does not exist**, **then** $S$ is either empty **or** unbounded

Consider why **optimal solutions do not occur at interior points**:
- Let $\mathbf{x}^*\in\{ \mathbf{x}\in \mathbb{R}^n: \mathbf{A}\mathbf{x}\leq\mathbf{b}\}$ be an interior point of this feasible set, that is $\mathbf{A}\mathbf{x}^*<\mathbf{b}$; then by definition of interior points we can perturb $\mathbf{x}^*$ by a chosen direction vector $\mathbf{d}\in \mathbb{R}^n$ scaled by $\epsilon>0$ while remaining in the feasible set, such that $\mathbf{x}^{**}=\mathbf{x}^*+\epsilon \mathbf{d}$ further reduces or increases the objective function
# <u>Basic Solutions</u>
Consider a **canonical** LPP $\mathbf{A}\mathbf{x}=\mathbf{b}$ where $\mathbf{A}\in \mathbb{R}^{m\times n}$, $\mathbf{x}\in \mathbb{R}^n$ and $\mathbf{b}\in \mathbb{R}^m$
- Assume $m\leq n$, and assume that $\text{rank}(\mathbf{A})=m$; that is $\mathbf{A}$ contains at least one set of $m$ **linearly independent columns**
	- If we cannot assume $\text{rank}(\mathbf{A})=m$, then do row-reduction of $\mathbf{A}$ to determine $\text{rank}(\mathbf{A})$ first
- **Any** set of $m$ linearly independent columns of $\mathbf{A}$ forms a **basis** for $\mathbb{R}^m$ which is a basis matrix $\mathbf{B}\in\mathbb{R}^{m\times m}$, then for each $\mathbb{R}^{m}$ column in $\mathbf{B}$ the corresponding column index in $\mathbf{A}$ marks a **basic variable**, with the remaining $n-m$ columns of the original $\mathbf{A}$ marking **nonbasic variables**
	- The nonbasic $x$ values in $\mathbf{x}$ are then set to $0$, from which it follows that $\leq m$ **components of any basic solution can be positive** and **the rest must be** $0$
	- With these components of $\mathbf{x}$ set to $0$, $\mathbf{A}\mathbf{x}=\mathbf{b}$ becomes equivalent to $\mathbf{B}\mathbf{x}_{\mathbf{B}}=\mathbf{b}$ where $\mathbf{x}_{\mathbf{B}}\in \mathbb{R}^m$ with nonbasic components removed
		- This is a system of $m$ equations in $m$ unknowns and thus has a **unique solution** which we solve for by **row-reducing** $[\mathbf{B}|\mathbf{b}]$; this is called a **basic solution**
		- Alternatively we can express this as $\mathbf{x}_{\mathbf{B}}=\mathbf{B}^{-1}\mathbf{b}$ and row-reduce the right hand side; recall $\mathbf{x}_{\mathbf{B}}\in\mathbb{R}^m$, we have to **refill all nonbasic components with** $0$ to get the $\mathbb{R}^n$ equivalent
		- The number of **distinct** basic solutions is **upper bounded** by $\binom{n}{m}$; the number of choices of $m$ columns from $n$ (so $\mathbf{A}$ may have less linearly independent sets of $m$ columns than this)
		- Note, basic solutions are **not necessarily feasible solutions** because they do not account for the $\mathbf{x}\geq 0$ constraints; only a basic solution where **all basic components are nonnegative**, ie. $\mathbf{0}\leq \mathbf{x}_{\mathbf{B}}=\mathbf{B}^{-1}\mathbf{b}$, is called a **basic feasible solution** or BFS
			- Once **all BFSs** have been identified, **truncate** these vectors to remove any slack variables and compute the resulting solutions to determine the **optimal solution**
Note that this method can **only** be used for LPPs in **canonical** form, but **any optimal solution to the canonical form** found as described above **is an optimal solution to the equivalent standard form** (to which slack variables were introduced for canonical form)

Note, each basis matrix is $\mathbf{B}= [\mathbf{A}_{B(1)} \cdots \mathbf{A}_{B(m)}]$ where $B(1),B(2),\dots,B(m)$ return column indices of $\mathbf{A}$ corresponding to the basic variables chosen by this basis

**Every BFS is an extreme point** of the feasible set (and **every extreme point is a BFS**), whereas basic solutions that are infeasible are not extreme points since they are not in the feasible set at all
# <u>Active Constraints and Degeneracy</u>
**Active Constraint:** for a polyhedron $P\subseteq \mathbb{R}^n$ defined by some set of $m$ equalities and inequalities, if a point $\mathbf{x}^*\in \mathbb{R}^n$ satisfies $\mathbf{a}_{i}^\top\mathbf{x}^*=b_{i}$ for some $1\leq i\leq m$, then the $i$th constraint is **active at** $\mathbf{x}^*$
- Note the $n$ standard nonnegativity constraints are counted as separate individual constraints here, but similarly if $\mathbf{x}^*$ satisfies $x_{j}= 0$ for some $1\leq j\leq n$, then the $j$th constraint is active at $\mathbf{x}^*$
- It follows that if $n$ total constraints are active at $\mathbf{x}^*$ and they are linearly independent, then $\mathbf{x}^*$ solves the system of linear equations in $n$ unknowns defined by this set of equations
	- Recall from linear algebra that such a system has a unique solution iff these $n$ equations are linearly independent (coefficient vectors are not scalar multiples of each other)
	- With $<n$ active constraints, the associated $\mathbf{x}^*$ **cannot be a unique solution**
	- With $>n$ active constraints, **at least** $n$ of them must be linearly independent for a unique solution
		- If $>n$ constraints are active, refer to definition of degeneracy below

Let $\mathbf{x}^*\in P$ and $I=\{ i:\mathbf{a}_{i}^\top \mathbf{x}^*=b_{i}\}$, ie. the set of row indices of active constraints at $\mathbf{x}^*$, then the following statements are **equivalent**
- There exist $n$ active constraints in $\{ \mathbf{a}_{i}:i\in I \}$ which are linearly independent
- There exist $n$ active constraints in $\{ \mathbf{a}_{i}:i\in I \}$ which span $\mathbb{R}^n$
- $\mathbf{x}^*$ is the unique solution of the system of equations $\mathbf{a}_{i}^\top \mathbf{x}^*=b_{i}$ where $i\in I$
A point $\mathbf{x}\in P$ is a **BFS** if it meets **any/all of these conditions**
- This definition of BFS has the benefit of not requiring the feasible set to be defined in canonical form (recall definition of $P$)
- Intuitively, BFSs are extreme points and thus must be unique solutions rather than parameterized solutions (hyperplanes)


**Degeneracy:** a BFS (refer to definition above) $\mathbf{x}^*\in P$ is **degenerate** if $|I=\{ i:\mathbf{a}_{i}^\top \mathbf{x}^*=b_{i}\}|>n$, ie. if there are **more than** $n$ active constraints
- If $P$ is defined specifically in **canonical** form $P=\{ \mathbf{x}\in \mathbb{R}^n:\mathbf{A}\mathbf{x}=\mathbf{b}\wedge x_{1},x_{2},\dots x_{n}\geq 0 \}$ where $\mathbf{A}\in \mathbb{R}^{m\times n}$ and $\text{rank}(\mathbf{A})=m$, then there is a simple way to determine if BFS is degenerate:
	- Let $\mathbf{x}^*\in P$ be a BFS, then $\mathbf{x}^*$ is **degenerate iff any of the basic variables** of the BFS $\mathbf{x}^*$ are $0$
		- Each BFS has $m$ basic variables, and the other $n-m$ nonbasic variables are set to $0$
		- Then there are $m$ active constraints from $\mathbf{A}\mathbf{x}^*=\mathbf{b}$ by definition of BFS, and $n-m$ more active constraints from the nonnegativity constraints on the nonbasic variables, for a total of $m+(n-m)=n$
			- Thus, if **any basic variables are also** $0$, their nonnegativity constraints become active and immediately $|I|>n$ which is the definition of degeneracy

Degeneracy becomes important in the simplex method, because it implies a **change of basis** can occur without moving to a different BFS
# <u>Basic Directions</u>
**Feasible Direction:** for a feasible set represented by polyhedron $P\subseteq \mathbb{R}^n$ and $\mathbf{x}\in P$, a vector $\mathbf{v}\in \mathbb{R}^n$ is a feasible direction at $\mathbf{x}$ if $\exists\theta_{0}>0,\forall 0<\theta\leq\theta_{0},\mathbf{x}+\theta \mathbf{v}\in P$
- Intuitively, this means we can move some scalar amount in the direction $\mathbf{v}$ from $\mathbf{x}$ while **remaining in the feasible set**

**Basic Directions:** assume $P$ was in canonical form, ie. $P=\{ \mathbf{x}\in \mathbb{R}^n:\mathbf{A}\mathbf{x}=\mathbf{b}\wedge x_{1},x_{2},\dots x_{n}\geq 0 \}$, and let $\mathbf{x}^*\in P$ be a BFS, then for each **nonbasic variable** $j$ at this BFS, the $j$th **basic direction at** $\mathbf{x}^*$ is the vector $\mathbf{d}$ given by:
$$
\begin{cases}
d_j = 1 \\
d_i = 0 & \text{nonbasic vars }\neq j \\
\mathbf{d}_\mathbf{B} = -\mathbf{B}^{-1}\mathbf{A}_j & \text{basic vars}
\end{cases}
$$
Where $\mathbf{d}_{\mathbf{B}}=[d_{B(1)} \cdots d_{B(m)}]$ is the vector of components corresponding to column indices of **basic variables**
- It follows that **each BFS has** $n-m$ **basic directions** (assuming $\text{rank}(\mathbf{A})=m$)

Basic directions are needed to know where we can move from a BFS while remaining feasible (satisfying all equalities), which explains the construction of basic directions:
- $j$ is the nonbasic variable that we want to increase
- All other nonbasic variables remain unchanged
- The $\mathbf{d}_\mathbf{B} = -\mathbf{B}^{-1}\mathbf{A}_j$ captures how all the basic variables must change so that the constraints remain satisfied
	- This follows from us requiring $\mathbf{A}(\mathbf{x}+\theta \mathbf{d})=\mathbf{b}$ for feasibility, which implies $\mathbf{A}\mathbf{d}=\mathbf{B}\mathbf{d}_\mathbf{B} + \mathbf{A}_{j}=\mathbf{0}$, ie. we require that the changes in basic variables and the move $d_{j}=1$ in the $j$th nonbasic variable cancel out
	- This also means we can calculate remaining components ($\mathbf{d}_{\mathbf{B}}$) of $\mathbf{d}$ after setting $d_{j}=1$ and all other nonbasic $d_{i}=0$ by solving for those components in $\mathbf{A}\mathbf{d}=\mathbf{0}$ (useful when we have high dim $\mathbf{B}$)

Note, moving in a basic direction preserves the equality constraints $\mathbf{A}\mathbf{x}=\mathbf{b}$ but it **does not necessarily preserve the nonnegativity** constraints $\mathbf{x}\geq 0$, so to answer **which basic directions** at a given BFS $\mathbf{x}^*$ are **feasible directions**:
- If $\mathbf{x}^*$ is **not degenerate**; then **all** basic directions at this point are feasible directions
	- Recall, non-degenerate implies $\mathbf{x}_{\mathbf{B}}>\mathbf{0}$, thus even if there are components of $\mathbf{d}_{\mathbf{B}}$ which are negative, we can still move **some** small scalar amount in the corresponding basic direction while maintaining the nonnegativity constraints (and thus being a feasible direction)
- If $\mathbf{x}^*$ is **degenerate**; it is possible that some basic directions are not feasible directions
	- Recall, degenerate implies one or more basic variables are $0$ in $\mathbf{x}_{\mathbf{B}}$, thus if **any** component of $\mathbf{d}_{\mathbf{B}}$ is negative at **one or more of the basic variable indices** which are also $0$ in $\mathbf{x}_{\mathbf{B}}$, then that basic direction is not a feasible direction; some nonnegativity constraints will necessarily be breached
# <u>Reduced Cost</u>
**Reduced Cost:** for the $j$th basic direction $\mathbf{d}$ at a given BFS, the **rate of objective function change per step** (called reduced cost) in this direction is $\bar{c}_{j}=\mathbf{c}^\top\mathbf{d}=\mathbf{c}_{\mathbf{B}}^\top\mathbf{d}_{\mathbf{B}}+c_{j}=c_{j}-\mathbf{c}_{\mathbf{B}}^\top\mathbf{B}^{-1}\mathbf{A}_j$ where:
- $\mathbf{c}_{\mathbf{B}}^\top$ is the coefficients vector corresponding to the basic variables at this BFS
- $c_{j}$ is the coefficient corresponding to the nonbasic direction where $d_{j}=1$
- Intuitively, this is the coefficient of the variable corresponding to the $j$th nonbasic variable minus the mitigating sum of the basic coefficient changes to maintain feasibility
	- Ie. the change in the objective when $x_{j}$ increases by $1$ (and $\mathbf{x}_{\mathbf{B}}$ changes by whatever)
- The vector $\bar{\mathbf{c}}\in \mathbb{R}^{n-m}$ contains all reduced costs in all basic directions at the point

It follows that if we want to **maximize** our objective function, for a BFS $\mathbf{x}$ and its associated basis matrix $\mathbf{B}$ and reduced cost vector $\bar{\mathbf{c}}$, then we have $\bar{\mathbf{c}}\leq 0 \iff \mathbf{x}$ is the optimal solution
- Symmetrically to **minimize** our objective we want $\bar{\mathbf{c}}\geq 0$
# <u>Extreme Point Theorem Restated</u>
**Extreme Point Theorem:** a polyhedron $P\subseteq \mathbb{R}^n$ contains a line if there is a point $\mathbf{x}_{0}\in P$ and a direction vector $\mathbf{0}\neq \mathbf{d}\in \mathbb{R}^n$ such that $\mathbf{x}_{0}+t\mathbf{d}\in P$ for all $t\in R$

**Theorem KB2.6:** if $P$ has at least one extreme point $\iff$ $P$ does not contain a line
- Intuitively, lines extend infinitely in two directions so this follows; ex. a halfspace is a polyhedron that contains an infinite number of lines parallel to its boundary, and it does not have any extreme points
	- Consider why a halfspace cannot be put into standard or canonical form
	- The first quadrant is a polyhedron that does not contain any lines, and it does have an extreme point at the origin

**Theorem:** consider an LPP to min $\mathbf{c}^{\top}\mathbf{x}$ constrained by $\mathbf{x}\in P$ where $P$ is a polyhedron and suppose $P$ has at least one extreme point and that an optimal solution exists, then there is an optimal solution which is an extreme point
- Let $Q$ be the set of all optimal solutions
- Express $P$ in the form $P=\{ \mathbf{x}\in \mathbb{R}^n:\mathbf{A}\mathbf{x}\leq \mathbf{b} \}$
- Let $m$ be the minimum, then $Q=\{ \mathbf{x}\in \mathbb{R}^n:\mathbf{A}\mathbf{x}\leq \mathbf{b}\wedge \mathbf{c}^{\top}\mathbf{x}=m \}$ and $Q$ is a polyhedron
- Then if $P$ does not contain a line, then $Q\subseteq P$ cannot contain a line, and if $Q$ does not contain a line then it has extreme points
- Let $\mathbf{x}^*$ be an extreme point of $Q$, then we show that $\mathbf{x}^*$ is also an extreme point of $P$; proof by contradiction:
	- If it were not an extreme point of $P$, then we could write $\mathbf{x}^*=\lambda \mathbf{x}_{1}+(1-\lambda)\mathbf{x}_{2}\in P$ for some $\mathbf{x}^*\neq \mathbf{x}_{1}\neq \mathbf{x}_{2}\in P$ and $\lambda \in(0,1)$
	- We know $m=\mathbf{c}^{\top}\mathbf{x}^*=\lambda(\mathbf{c}^{\top}\mathbf{x}_{1})+(1-\lambda)(\mathbf{c}^{\top}\mathbf{x}_{2})$, but that implies $\mathbf{c}^{\top}\mathbf{x}_{1}=\mathbf{c}^{\top}\mathbf{x}_{2}=m$ which implies $\mathbf{x}_{1},\mathbf{x}_{2}\in Q$, which implies $\mathbf{x}^*$ is not an extreme point of $Q$ which contradicts our initial assumption!
This is different than the textbook statement which is incorrect!
# <u>Theta Ratios</u>
$\theta$**-ratios:** assume a maximization LPP in canonical form with all BFSs non-degenerate (so we know all basic directions are feasible directions)
- Assume a BFS $\mathbf{x}^*$ with $j$th basic direction $\mathbf{d}$ where $\bar{c}_{j}>0$, recall this means that $\mathbf{x}^*$ is not an optimal solution, so we want to move in this basic direction
- The $\theta$-ratio tells us **how far** we can go from $\mathbf{x}^*$ in the basic direction $\mathbf{d}$ while **remaining feasible**
- Recall, moving in direction $\mathbf{d}$ away from $\mathbf{x}^*$, the $x_{j}$ component changes while all other nonbasic components remain $0$
- We want to move in direction $\mathbf{x}^*+\theta \mathbf{d}$ as far as we can while remaining feasible; ie. find the scalar such that $\theta=\max\{t>0:\mathbf{x}^*+t\mathbf{d}\in P \}$, where the resulting cost change is $\mathbf{c}^\top\theta\mathbf{d}=\bar{c}_{j}\theta$
- Consider $\mathbf{A}\mathbf{x}^*=\mathbf{b}$ and $\mathbf{A}(\mathbf{x}^*+\theta \mathbf{d})=\mathbf{b}$, since we assumed non-degenerate $\mathbf{x}^*$ and basic direction $\mathbf{d}$
	- Then, the only way $\mathbf{x}^*+\theta \mathbf{d}$ can become infeasible is if one its components becomes negative; because recall moving along a basic direction does not necessarily maintain the nonnegativity constraints!
		- **Case 1:** where $\mathbf{d}_{\mathbf{B}}\geq \mathbf{0}$, then $\mathbf{x}^*+\theta \mathbf{d}\geq \mathbf{0}$ for all $\theta>0$, so $\theta=\infty$ since moving in this direction never becomes infeasible
		- **Case 2:** where $d_{i}<0$ for some component $i$ of $\mathbf{d}_{\mathbf{B}}$, then for each such component must check $x_{i}+\theta d_{i}\geq 0$ for feasibility; rearranging gives us $\theta\leq -\frac{x_{i}}{d_{i}}$ which must be satisfied for **all** such $i$
			- It follows that the maximum scalar $\theta$ of $\mathbf{d}$ that remains feasible is the minimum of these upper bounds; ie. $\theta=\min_{\{ i:d_{i}<0 \}}\{ -\frac{x_{i}}{d_{i}} \}$
# <u>Simplex Method</u>
**Adjacent:** two extreme points in a set of feasible solutions $S$ are adjacent they have **all but one** in common in their **selection of basic variables**; ie. the selection of nonzero components differs in two places

**Simplex Method:** a method that iterates from a given extreme point / BFS to an **adjacent** extreme point / BFS such that the value of the objective function increases or remains the same, and proceeds until either an optimal solution is identified or it is determined that the given problem has no finite optimal solution
- Start with an LPP in **canonical form**
- Assume $\mathbf{b}\geq 0$ (if not, will have to use the two-phase method, covered later)
- Set all non-slack variables as nonbasic variables, ie. set all non-slack components of $\mathbf{x}$ to $0$; then we are left with **all slack variables as basic variables**, ie. $x_{n+1}=b_{1},x_{n+2}=b_{2},\dots,x_{n+m}=b_{n}$
	- The columns representing the slack variables will always be linearly independent by their definition
	- Since $(n+m)-n=m\geq m$ this is a basic solution, and since $\mathbf{b}\geq 0$ this is a feasible solution, and thus this is a BFS
		- Use this BFS to determine an initial value $z_{0}$ for the objective function, then set up the tableau below
$$
\begin{array}{c|ccccccccc|c}
\hline
& x_1 & x_2 & \cdots & x_{n} & x_{n+1} & x_{n+2} & \cdots & x_{n+m} & z & \\
\hline
x_{n+1} & a_{11} & a_{12} & \cdots & a_{1n} & 1 & 0 & \cdots & 0 & 0 & b_{1} \\
x_{n+2} & a_{21} & a_{22} & \cdots & a_{2n} & 0 & 1 & \cdots & 0 & 0 & b_{2}  \\ 
\vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\
x_{n+m} & a_{m1} & a_{m2} & \cdots & a_{mn} & 0 & 0 & \cdots & 1 & 0 & b_{m} \\
\hline
z & -c_{1} & -c_{2} & \cdots & -c_{n} & 0 & 0 & \cdots & 0 & 1 & 0 \\
\hline
\end{array}
$$
At this stage we have an initial BFS as determined above in the rightmost column, for which the objective function is:
$$
\begin{align}
z&=c_{1}x_{1}+c_{2}x_{2}+\dots+c_{n}x_{n}+0\cdot x_{n+1}+0\cdot x_{n+2}+\dots+0\cdot x_{n+m} \\
&=c_{1}\cdot 0+c_{2}\cdot 0+\dots+c_{n}\cdot 0+0\cdot b_{1}+0\cdot b_{2}+\dots+0\cdot b_{m} \\
&=0
\end{align}
$$
In a tableau, **basic variables** have the following property:
- Have a **nonzero coefficient** in only **one row**, and that coefficient is $1$, ie. the column containing the $1$ coefficient otherwise has only $0$s, thus the row placement of the $1$ identifies the $x_{n+j}=b_{j}$ relation

**Optimality Criterion:** if the **objective row** of a tableau has zero entries in the columns labeled by basic variables and **no negative entries** in the columns labeled by **nonbasic variables**, then the solution represented by the tableau is optimal
- Intuitively this is because we start with all nonbasic (non-slack) variables at values of $0$, but the basic variables (slack variables in this case) have coefficients of $0$; we can increase some nonbasic variables, decrease basic variables, and still remain feasible while increasing the objective
- From the definition of adjacent extreme point, it is clear that when we increase a single variable from zero to a positive value we must decrease another variable with a positive value to zero

**Entering Variable:** the nonbasic variable to be increased is called the entering variable, since in the next iteration it will become a basic variable; it will enter the set of basic variables
- The largest increase in $z$ per unit increase in a variable occurs for the **most negative coefficient in the objective row**; choose the nonbasic variable in that respective column
- If there are several possible entering variables (when the most negative entry in the objective row occurs in more than one column), choose any of them
- If the feasible set is bounded, there is a limit on the amount by which we can increase a variable
	- Because of this limit, it may turn out that a larger increase in $z$ may be achieved by **not increasing the variable with the most negative entry** in the objective row; however, we often ignore this and follow the rule above because of its **computational simplicity**
- **Pivotal Column:** the column of the entering variable

**Departing Variable:** the basic variable to be decrease to $0$ is called the departing variable, since in the next iteration it will become a nonbasic variable
- **Pivotal Row:** the row that is labeled with the departing variable
- To ensure we remain feasible, we can express the basic (slack) variables in terms of the nonbasic ones (with all nonbasic variables other than the chosen one set to $0$)
	- Together with the $\geq 0$ constraint on the chosen nonbasic variable, we can put upper bounds on the nonbasic variables relative to the slack variables, and choose the lesser upper bound (the first juncture at which either of the slack variables would become negative and thus not feasible)
	- This is facilitated easily by the tableau; $\theta$-**ratios** are the values in the rightmost column divided by the coefficients in the pivotal column in the respective rows
		- Choose the **smallest positive ratio** as the pivotal row (the pivotal column and pivotal row then together determine the **pivot**)
		- If all ratios are nonpositive, then there is **no finite optimal solution** so the Simplex ceases

**Pivoting:** each iteration of updating the tableau is similar to matrix row reduction
1. Locate the pivot coefficient at the intersection of the pivotal row and pivotal column
2. If the pivot is $k$, multiply the pivotal row by $\frac{1}{k}$ , making the **coefficient in the pivot position** equal to $1$
3. Add suitable multiples of the new pivotal row to all other rows (including the objective row!), so that **all other coefficients in the pivotal column** become $0$
4. In the updated tableau, replace the label on the pivotal row by the entering variable
Once there are **no negative coefficients remaining** in the objective function, the resulting basic variables indicate the optimal BFS and the value of the variables is in the rightmost column
- Any variables that were never pivotal columns remain nonbasic variables (values remain $0$)
- Recall if at any iteration we first encounter all $\theta$-ratios being nonpositive, the method stops early


1. Choose a non-basic variable to enter the basis.
2. Calculate its basic direction \(d\).
3. Determine how far we can move in that direction without violating non-negativity.
4. Move to the next BFS, if a positive step is possible.
==Inverse of matrix $B$ is matrix such that $BB^{-1}=I$ and $B^{-1}B=I$==
==Degeneracy becomes important in the simplex method, because it implies a **change of basis** can occur without moving to a different BFS
- Stalling: The simplex method performs a pivot without improving the objective function
- Cycling: In rare cases, the simplex method can return to a previously visited basis, potentially repeating indefinitely
# <u>Two-Phase Method</u>
Recall in Simplex, if initially $\mathbf{b}\not\geq \mathbf{0}$ then the initial basis of slack/surplus variables will not be a BFS because one of the components of this initial basic solution will be negative; we can resolve this issue with the two-phase method:
- First, **negate** any constraints where $b_{i}<0$ to ensure $\mathbf{b}\geq \mathbf{0}$, then intro surplus / slack variables to ensure **canonical form**, lastly intro **artificial variables** to any constraints where there is a surplus variable (which recall have $-1$ coefficients and thus $b_{i}\geq 0$ would result in non-BFS initial basis) 
- **Phase 1:** introduce **artificial variables** $y_{i}$ for each constraint where the coefficient in the initial basis $<0$, where each is constrained $y_{i}\geq 0$ for $i\in \{ 1,2,\dots,m \}$ and has $0$ coefficients in the objective function, so $\mathbf{y}\in \mathbb{R}^m$ and $\mathbf{y}\geq 0$
	- This makes the feasible set bigger (increases the dimension by 1)
	- A vector $\mathbf{x}$ is a BFS to the original LPP iff $[\mathbf{x}\;\mathbf{0}]^\top$, which is the original BFS with $y_{i}=0$ for all the artificial variables, is a BFS for the LPP with artificial variables
	- For the artificial LPP, choose the initial BFS $[\mathbf{0}\;\mathbf{b}]^\top$ which is the vector with all 0 except the components that are slack / surplus and artificial variables, all equalling to $\mathbf{b}$ 
		- Now this basis is a valid initial BFS for Simplex, notice it is not of the form $[\mathbf{x}\;\mathbf{0}]^\top$ so it is not a valid BFS for the original LPP yet
		- Auxiliary LPP: minimize $y_{1}+\dots+y_{m}$
			- If we can get this to $0$ then all artificial variables are $\mathbf{y}=\mathbf{0}$, and we get the desired form $[\mathbf{x}\;\mathbf{0}]^\top$
			- If the **auxiliary minimum** is $>0$ then there is **no BFS** to the original LPP
			- Then first set $\min(y_{1}+\dots+y_{m})$ to $-\max(-y_{1}-\dots-y_{m})$
				- **Re-express this objective function's artificial variables** in terms of all the relevant $x_{i}$ based on constraints; that objective function then goes into the auxiliary Simplex 
				- Simplex with initial basis being the artificial variables
				- When this simplex terminates we have a BFS of the form $[\mathbf{x}\;\mathbf{0}]^\top$, from which we get a valid initial basis $\mathbf{x}$ for the original LPP
- **Phase 2:**
	- **Case 1:** if the Simplex above terminates with $\mathbf{y}=\mathbf{0}$
		- Remove the columns with the artificial variables and replace the cost row with the original cost
			- Ensure the original **objective row** now satisfies requirements of **all 0s in basic columns**, otherwise do more row reduction; this is a shortcut compared to just starting with the original tableau and the new basis
	- **Case 2:** if the Simplex above terminates with $\mathbf{y}\neq \mathbf{0}$; we ignore this case
- If objective functions ever have decimal coefficients, just multiply them by some magnitude of 10 and divide back in the end
# <u>Duality</u>
![[Screenshot 2026-12-03 at 4.36.57 PM.png|920]]
Note:
- The objective $\mathbf{p}^\top\mathbf{b}=\mathbf{b}^\top\mathbf{p}$ the latter of which may be more intuitive since the new variables in the dual are $\mathbf{p}$ and $\mathbf{b}$ is effectively the new cost
- The number of variables / single variable constraints in the dual is the number of rows in the primal matrix $\mathbf{A}$
- If single variable constraints in the primal are all the same sign (ie. one of the named forms) then:
	- $\mathbf{x}\geq \mathbf{0}\to \mathbf{A}^\top\mathbf{p}\leq \mathbf{c}$
	- $\mathbf{x}\leq \mathbf{0}\to \mathbf{A}^\top\mathbf{p}\geq \mathbf{c}$
	- $\mathbf{x}\text{ free}\to \mathbf{A}^\top\mathbf{p}= \mathbf{c}$
- The **dual of the dual** is the original primal


**Weak Duality:** for any feasible $\mathbf{x}$ to a primal problem and feasible $\mathbf{p}$ to its dual problem; $\mathbf{p}^\top\mathbf{b}\leq \mathbf{c}^\top\mathbf{x}$
- Proof:
	- ==A==
- **Corollary 1:** if both objective functions attain finite optima, then $\max(\mathbf{p}^\top\mathbf{b})\leq \min(\mathbf{c}^\top\mathbf{x})$
- **Corollary 2:** 
	- If $\mathbf{c}^\top\mathbf{x}=-\infty$ then the dual is infeasible; suppose dual is feasible, then $\mathbf{p}^\top\mathbf{b}\leq \mathbf{c}^\top\mathbf{x}=-\infty$ which is a contradiction
	- If $\mathbf{p}^\top\mathbf{b}=\infty$ then the primal is infeasible; suppose primal is feasible, then $\infty=\mathbf{p}^\top\mathbf{b}\leq \mathbf{c}^\top\mathbf{x}$ which is a contradiction
- **Corollary 3:** if $\mathbf{p}^\top\mathbf{b}= \mathbf{c}^\top\mathbf{x}$ then $\mathbf{x},\mathbf{p}$ are optimal solutions to the primal and dual problems respectively
	- Let $\mathbf{y}\neq \mathbf{x}$ be any primal BFS, then by weak duality $\mathbf{c}^\top\mathbf{x}=\mathbf{p}^\top\mathbf{b}\leq \mathbf{c}^\top\mathbf{y}$ by which $\mathbf{c}^\top\mathbf{x}\leq\mathbf{c}^\top\mathbf{y}$, meaning $\mathbf{x}$ is optimal since its a minimization
	- Let $\mathbf{q}\neq \mathbf{p}$ be any dual BFS, then by weak duality $\mathbf{q}^\top\mathbf{x}\leq\mathbf{c}^\top\mathbf{x}=\mathbf{p}^\top\mathbf{b}$ by which $\mathbf{q}^\top\mathbf{x}\leq\mathbf{p}^\top\mathbf{b}$, meaning $\mathbf{p}$ is optimal since its a maximization
- Note, weak duality applies to feasible solutions, not just BFS (ex. unbounded feasible sets)

**Strong Duality:** if an LPP has an optimal solution, so does its dual, and the respective optimal costs are equal
- Proof: ==a==
# <u>Complementary Slackness</u>
**Complementary Slackness:** let $\mathbf{x},\mathbf{p}$ be feasible solutions to the primal and dual respectively; then $\mathbf{x},\mathbf{p}$ are optimal solutions iff:
- For all $i\in \{ 1,\dots,m \}$ we have $p_{i}(\mathbf{a}_{i}^\top\mathbf{x}-b_{i})=0$, and
- For all $j\in \{ 1,\dots,n \}$ we have $(c_{j}-\mathbf{p}^\top\mathbf{A}_{j})x_{j}=0$

Proof:
- Let $u_{i}=p_{i}(\mathbf{a}_{i}^\top\mathbf{x}-b_{i})$ and $v_{j}=(c_{j}-\mathbf{p}^\top\mathbf{A}_{j})x_{j}$
- In weak duality we proved $u_{i},v_{j}\geq 0$ and $\mathbf{c}^\top\mathbf{x}-\mathbf{p}^\top\mathbf{b}=\sum u_{i}+\sum v_{j}$
	- Direction 1: assume $\mathbf{x},\mathbf{p}$ are optimal, then by strong duality $\mathbf{c}^\top\mathbf{x}=\mathbf{p}^\top\mathbf{b}$, but then $\sum u_{i}+\sum v_{j}=0$, which means $u_{i},v_{j}=0$ as needed
	- Direction 2: assume $u_{i},v_{j}=0$, then $\mathbf{c}^\top\mathbf{x}=\mathbf{p}^\top\mathbf{b}$ and by Corollary 3 of weak duality that means $\mathbf{x},\mathbf{p}$ are optimal

Application:
- ==A==