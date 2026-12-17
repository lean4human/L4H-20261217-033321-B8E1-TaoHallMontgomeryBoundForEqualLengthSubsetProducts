# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Tao’s Hall–Montgomery upper bound conjecture for sets whose equal subset products have equal lengths

## Original statement

    Let the Hall–Montgomery constant be
    
    $$c=1-\log(1+\sqrt{e})+2\int_{1}^{\sqrt{e}}\frac{\log t}{t+1}\,\mathrm{d}t.$$
    
    For every real $\varepsilon>0$, there is an integer $N_0\ge 1$ such that for every integer $N\ge N_0$ and every set $A\subseteq\{1,\ldots,N\}$ with property $P$, we have
    
    $$|A|\le (1-c+\varepsilon)N.$$

## Source or original work

    Terence Tao, Erdős Problem 786 discussion, post 4061, 2 February 2026. Post 4061, second paragraph, referring to the upper bound in the first paragraph and the exact constant in post 1223.

## Definitions and assumptions

    A set $A$ of positive integers has property $P$ if the following holds for all finite subsets $B,C\subseteq A$.
    
    $$\prod_{b\in B}b=\prod_{c\in C}c\ \Longrightarrow\ |B|=|C|.$$
    
    Each element can occur at most once within each product. The empty product is $1$, so the choice $B=\{1\}$ and $C=\varnothing$ forces $1\notin A$. For subsets of $\{2,\ldots,N\}$, restricting the test to nonempty subsets is equivalent, since a nonempty product is greater than $1$.
