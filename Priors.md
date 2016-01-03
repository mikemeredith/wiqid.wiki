# Choice of priors in Quick and Dirty MCMC functions

Priors are fundamental to the Bayesian philosophy. Most of the functions in wiqid now allow the user to choose their own priors. For a few, they're still stuck with the priors I choose; that's one of the Dirty aspects of wiqid. Even when users can set their own priors, they will often use the defaults I provide. Hence a responsibility (a) to choose defensible priors as the defaults and (b) to tell the user what priors are used.

If all goes well, the data dominates and priors are unimportant. But with small data sets or highly-parameterized models, where parameters may be weakly identifiable if at all, the posterior is dominated by the prior.

## Telling the user what priors are used

Obviously, the prior specifications should be in the documentation, with explanations of why they were chosen (which will usually come down to a couple of references to the literature). Fine in theory, but what does a "Cauchy prior with centre 0 and scale 10" look like?

It's easy to produce MCMC chains corresponding to the priors (Kruscke 2011 p414) for functions which make use of JAGS; not so easy for those coded in R. Many of these functions now have an argument `doPriorsOnly` to generate MCMC chains from the priors. These chains could be compared with the posteriors to estimate prior/posterior overlap (Gimenez et al 2009).

## Choice of priors

The criteria for prior selection are (1) they work, (2) they are acceptable to skeptical biologists, and (3) they are minimally informative.

(1) The 'work' criterion involves issues of convergence and autocorrelation, over a range of different data sets.

Workable priors do not give wierd posteriors. For example, the broad Cauchy prior recommended by Gelman et al (2008) for logistic regression when transformed to a probability puts most weight close to 0 and 1; applied to _coupled_ logistic expressions (eg, for occupancy and detection), this gives bimodal posteriors with spikes at 0 or 1 as well as a hump where we would expect it. See Kéry & Schaub (2012) p.186.

(2) Acceptable priors will generally be more or less 'uniform', though on what scale is moot. For example, a Uniform(1, 1) prior for a relative frequency corresponds approximately to logit-normal prior with SD = 1.8. To be safe, I'll use the priors which appear in the literature and the standard text books, such as Kruschke (2011), Royle & Dorazio (2008), and Kéry and Schaub (2012).

(3) It would be nice to use reference priors _sensu_ Jeffreys or Jaynes, provided they work and are acceptable (see Zhu & Lu).

## References

Gelman, A., Jakulin, A., Pittau, M.G., & Su, Y.-S. (2008) A weakly informative default prior distribution for logistic and other regression models. _Annals of Applied Statistics_, 2, 1360-1383.

Gimenez, O., Morgan, B.J.T., & Brooks, S.P. (2009). Weak identifiability in models for mark-recapture-recovery data. In _Modeling demographic processes in marked populations_ (eds D.L. Thomson, E.G. Cooch & M.J. Conroy), pp. 1055-1068. Springer.

Kéry, M. & Schaub, M. (2012) _Bayesian population analysis using WinBUGS_ Academic Press.

Kruschke, J.K. (2011) _Doing Bayesian data analysis: a tutorial with R and BUGS_ Elsevier, Amsterdam etc.

Royle, J.A. & Dorazio, R.M. (2008) _Hierarchical modeling and inference in ecology_ Academic Press.

Zhu, M. & Lu, A.Y. (2004) The counter-intuitive non-informative prior for the Bernoulli family. _Journal of Statistics Education_, 12.