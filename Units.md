## Unit conversion

OoT's default units are Msun, Rsun and days (this includes the planet mass/radius and the semi-major axis).

If you'd rather use other units OoT can work in a number of unit systems, which you just have to specify before calculating anything:

To change the time units used:
 
     oot.setTimeUnits(unit)

where _unit_ can be 'days', 'years' or 'seconds'

To change the units the planet's mass and radius are measured in you can use:

     oot.setPlanetUnits(unit)

where _unit_ is 'solar', 'jupiter' or 'earth'.

Finally to change the measure of semi-major axis between solar radii and AU you can use

     oot.setOrbitUnit(unit)

where _unit_ is 'solar' or 'AU'.


Also note that all angles in OoT are given in radians and use the ISO convention (https://www.wikiwand.com/en/Spherical_coordinate_system)