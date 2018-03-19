# The Basics
All the functions you'll need in OoT work around an object containing all the information about the planet and the star (even though the object is just called "planet"...)

## Input parameters
So to get started we need to input our system parameters

    import OoT.oot as oot
    import numpy as np
    import matplotlib.pylot as plt

    planet=oot.planet()
    
    # A sun like star
    planet.M=1 # in solar masses
    planet.R=1 # in solar radii

    # A Jupiter like planet
    planet.Mp=0.001   # in solar (default), Jupiter or Earth masses
    planet.Rp=0.1     # in solar (default), Jupiter or Earth radii

    # A Mercury like eccentricity, on an orbit a quarter of the size
    planet.a=20       # in solar radii (default) or AU
    planet.e=0.2  

    # Viewed from an oblique angle in the equatorial plane (thus a transit would be visible)
    planet.vTheta=np.pi/2   # zenith angle (from the north pole) in radians
    planet.vPhi=np.pi/4     # azimuthal angle (from periapse) in radians

Other parameters you can set (or leave as the default values shown here)
    
    planet.tp=0 # time at moment of periapse, in days (default) years or seconds
    planet.Ag=0.1 # geometric albedo
    planet.beta=1 # parameter governing stellar response to tides

## Calculating light curves

At this point, we can find the period

    period=oot.findPeriod(planet)

and define a series of times at which to calculate the profiles

    ts=np.linspace(-period/2,period/2,1000)

We can then calculate the fractional change in the stars light (delta)

    delta=oot.deltaSum(ts,planet)

which is the sum of the effect of tides, beaming and reflections. We could also find the individual contribution of tides beaming and reflections to this signal

    tides=oot.deltaTides(ts,planet)
    beaming=oot.deltaBeam(ts,planet)
    reflections=oot.deltaReflect(ts,planet)

and voila! (the rest is just to make the plot)

    deltaPlot=plt.gca()
    deltaPlot.plot(ts,1e6*delta,c='k',lw=4)
    deltaPlot.plot(ts,1e6*tides,c='darkred',lw=3)
    deltaPlot.plot(ts,1e6*beaming,c='red',lw=3)
    deltaPlot.plot(ts,1e6*reflections,c='orange',lw=3)
    deltaPlot.set_xlabel('time, relative to periapse (days)')
    deltaPlot.set_ylabel(r'$\delta$ (ppm)')
    plt.show()

![example plot in repo](https://github.com/zpenoyre/OoT/blob/master/examplePlot.png)

## Calculating radial velocities

In much the same way we can find the radial velocities due to the barycentric motion of the star:

    vOrbit=oot.vOrbit(ts,planet)

or the velocity caused by tides:

    vTide=oot.vTide(ts,planet)

or just find the sum:

    vSum=oot.vSum(ts,planet)