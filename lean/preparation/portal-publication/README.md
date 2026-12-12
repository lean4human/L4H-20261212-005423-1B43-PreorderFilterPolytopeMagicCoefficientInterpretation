# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Combinatorial interpretation of magic coefficients for preorder-filter polytopes with unit principal weights

## Original statement

    For every preorder $\tau$ on $[n]=\{1,\ldots,n\}$ and every family of nonnegative integer weights $(v_J)_{J\in\mathcal F(\tau)}$, extend the combinatorial interpretation for preorder polytopes to $Q_\tau(\mathbf 1,\mathbf v)$. In the magic expansion
    $$
    \operatorname{Ehr}(Q_\tau(\mathbf 1,\mathbf v),t)
     = \sum_{i=0}^n c_i\,t^i(1+t)^{n-i},
    $$
    give a direct, natural combinatorial interpretation of $n!\,c_i$ for every $0\le i\le n$. The construction should recover its interpretation for $Q_\tau$ when all the additional weights are zero.

## Source or original work

    Warut Thawinrak, Preorder-Filter Polytopes: Lattice-Point Enumeration, Magic Positivity, and Beyond, preprint of December eighth, twenty twenty-six. Section Six, Problem Six dot Four, the extension to preorder-filter polytopes, page twenty-five.

## Definitions and assumptions

    Write $\preceq_\tau$ for the reflexive and transitive relation, $U(x)=\{y:x\preceq_\tau y\}$ for the principal filter of $x$, and $\mathcal F(\tau)$ for the nonempty upward-closed subsets. Put $\Delta_I^0=\operatorname{conv}(\{0\}\cup\{e_j:j\in I\})$. The Minkowski sum is
    $$
    Q_\tau(\mathbf 1,\mathbf v)=\sum_{x\in[n]}\Delta_{U(x)}^0+
      \sum_{J\in\mathcal F(\tau)}v_J\Delta_J^0 .
    $$
    The principal and additional summands have separate indices even when their filters coincide. The principal sum contains the origin and all coordinate unit vectors, so the dimension is $n$. For each integer $t\ge 0$, the Ehrhart value counts the lattice points in the dilate.
    
    The Lean target verifies the counting identity for the following extension of the labelled-block model.
    
    - Choose a set $H\subseteq[n]$ of principal block names, with block size $k_x+1$ for each $x\in H$ and $k_x\ge1$. For every additional filter $J$, allow a block of size $a_J\ge0$. Distribute the $n$ labels into these named blocks and an ordered list of unused labels.
    - For all $A\subseteq H$ and $\mathcal B\subseteq\mathcal F(\tau)$, the sizes must satisfy
    $$
    \sum_{x\in A}k_x+\sum_{J\in\mathcal B}a_J
     \ \le\
     \left|\left(\bigcup_{x\in A} U(x)\ \cup\!
                     \bigcup_{J\in\mathcal B}J\right)\setminus H\right|.
    $$
    - In a principal block, set aside its least label, distinguish one of the other labels, and permute the rest. Give each cycle $C$ of that permutation a mark in $\{0,\ldots,|C|\}$. In an additional block for $J$, permute all labels and give each cycle $C$ a mark in $\{1,\ldots,|C|\}$ and a color in $\{1,\ldots,v_J\}$. At weight zero the additional block is empty.
    - The statistic is $|H|$ plus the sum of all cycle marks. If $N_i$ counts the objects with statistic $i$, the target asserts
    $$
    n!\,\bigl|tQ_\tau(\mathbf 1,\mathbf v)\cap\mathbb Z^n\bigr|
     = \sum_{i=0}^n N_i\,t^i(1+t)^{n-i}
     \qquad(t\in\mathbb Z_{\ge0}).
    $$
    These evaluations identify each $N_i$ with $n!\,c_i$.
