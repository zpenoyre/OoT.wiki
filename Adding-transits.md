OoT does not directly model transits, but if you wish to we've made it as easy as possible to also use the excellent tool [batman](https://www.cfa.harvard.edu/~lkreidberg/batman/).

Oot contains a function to convert the parameters of a given system (stored in a _oot.planet_ object) to the parameters needed for a batman calculation (in the correct units).

     t0,per,rp,a,inc,ecc,w = oot.batman(planet)

These can then be fed into batman's _param_ object (see their website for details) and the effect of transits can be found.

NOTE: OoT returns _delta_, the small deviation of the light curve. This is a number close to 0. In contrast batman returns the flux, which is a number close to 1. For small delta it is approximately accurate to add these together to find the light curve, but for the true solution you can add 1 to the _delta_'s returned by OoT, then multiply by the flux from batman.

A useful trick, if you know the timing of the transit better than of periapse is to set

     planet.tp=tTransit+oot.findT(oot.findEtaPhi(-planet.vPhi,planet),planet)

where _tTransit_ is the time at the deepest point of the transit.