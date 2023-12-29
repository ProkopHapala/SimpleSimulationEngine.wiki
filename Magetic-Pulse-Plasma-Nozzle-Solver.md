We can use the assumption that conductor with approx. infinite conductivity can perfectly shied all time-varying magnetic field (this assumption is correct if change of magnetic field is fast enough with respect to the decay of [eddy-currents](https://en.wikipedia.org/wiki/Eddy_current) due to resistivity). The conductor (e.g. metallic sheet off the nozzle, as well as plasma sheet such as surface layer of the expanding plasma ball) will operate as [Faraday cage](https://en.wikipedia.org/wiki/Faraday_cage). 

In such case we can neglect the dynamics of magnetic field and consider just stationary boundary conditions that magnetic field $B$ behind the conductor stay unchanged. In order to fullfill this condition there is current induced in the conductor. This current will compensate (shield) the change of magnetic field behind the Faraday cage walls, but it will also induce additional field in the un-shiedlded area, which may be considerably enhanced. See picture.
    
![Pulse_Magnetic_Nozzle](https://github.com/ProkopHapala/SimpleSimulationEngine/assets/3408568/814d9bcf-fb65-4d53-ae2a-7fea4df8fd8c)

* [Magnet Formulas](https://tiggerntatie.github.io/emagnet-py/index.html)
* [On-Axis Field Due to a Current Loop](https://tiggerntatie.github.io/emagnet-py/solenoids/current_loop.html)
* [Off-Axis Field of a Current Loop](https://tiggerntatie.github.io/emagnet-py/offaxis/off_axis_loop.html)
  * [online calculater](https://tiggerntatie.github.io/emagnet/offaxis/iloopcalculator.htm)
  * [numerical approx. of eliptical function E(k)](https://github.com/stdlib-js/math-base-special-ellipe)
  * [numerical approx. of eliptical function K(k)](https://github.com/stdlib-js/math-base-special-ellipk)