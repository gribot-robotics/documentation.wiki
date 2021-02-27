# Specifications

The mower specification are the following:

1. Weight: 25Kg (+- 20%).
2. Delimitation of the surface to be treated by GPS RTK (Real Time Kinematic), to avoid the installation of a wire.
3. Working speed: 1,8 km/h, that is 0,5 m/s. This seems to be a reasonable speed for a small vehicle on an irregular surface.
4. Travel speed: 1,8 km/h (see comment above).
5. Ground clearance (chassis to ground distance) min 10cm, to allow movement on an uneven surface.

# Propulsion sizing

## Maximum resistance to advancement

### Wheel resistance to driving

The forward speed resistance is one of the parameters required to calculate the propulsion power of a
wheeled vehicle. The two main parameters that influence the resistance to advancement are:

* The wheel forward resistance.
* The slope to be crossed.

According to [wikipedia](https://en.wikipedia.org/wiki/Rolling_resistance), rolling resistance calculations can be simplified if the vehicle does not move fast, which is our case. Not having found the rolling resistance coefficient for a tire on grass, we take the sand coefficient, 0.3, which is probably higher than that of grass. However, since the robot will move on uneven ground, which is not very similar to grass, his hypothesis leaves us a little margin.

The relation between the rotational speed and wheel radius is given by:

<img src="https://render.githubusercontent.com/render/math?math=V=2 \pi r \omega">

where:

V: speed in m/s

r: wheel radius in m

<img src="https://render.githubusercontent.com/render/math?math=\omega">: rotational speed in rad/s

The rotational speed can be calculated from the linear speed as follows:

<img src="https://render.githubusercontent.com/render/math?math=\omega = \frac{V}{r}">

or, in our case:

<img src="https://render.githubusercontent.com/render/math?math=\omega = \frac{0.5}{0.15} = 3.33 rad/s = 1.05 t/s = 63 t/min">

