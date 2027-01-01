# The Critical Loss for Online Learning of Multivariate Smooth Functions

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/critical-smooth-online-learning.html) | [DOI](https://doi.org/10.5281/zenodo.25753624)

An adversary queries a function on the unit cube whose restriction to every axis-parallel line has derivative of $L^q$ norm at most one. We determine the minimax cumulative $p$-power prediction error up to constant factors for every dimension $d\ge2$, horizon and $p>0,q\ge1$. This resolves the multivariable finiteness questions of Geneson and Zhou. At the critical Lipschitz exponent $p=d$, the loss stays bounded in dimensions three and above, but grows as $\log\log T$ in the plane. We identify the obstruction in a proposed logarithmic lower bound for Lipschitz regression. When $q=d$ the critical loss grows as $(\log T)^{d-1}$. Below dimension, $1<q<d$, the critical exponent increases to $(d-1)q/(q-1)$ and is attained. The learner predicts with a minimum-energy interpolant. The lower bounds use bumps with separated projections and, in the plane, successive perturbations confined to regions where gradient capacity remains. For $q>1$ and all sufficiently large $p$, we obtain the exact value $\min(T,2\eta+1)d^p$ with up to $\eta$ false reports after allowing $2\eta+1$ free initial queries. For $p\ge1$, allowing $\eta$ arbitrary feedback corruptions after accounting for warm-up costs at most an additive order $\eta$ in the rate.

Research question: When is cumulative prediction error finite in online multivariable regression? For Lipschitz functions with loss exponent equal to dimension, the plane is exceptional among dimensions two and above.

Keywords: online learning, realizable regression, Sobolev spaces, minimax prediction, cumulative loss
