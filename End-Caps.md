# Purpose
The end cap attaches to and seals the inner hull of the sub. It protects the electrical components inside from water but also allows them to connect to the sensors and devices outside the hull.

# Strategy
To achieve its sealing functionality the end cap is essentially one big plug bore. It has two O-rings on its diameter that come in contact with the inside diameter of the hull.
To interface between inner electrical components and outside devices the flat face of the end cap contains electrical "wet mate" connectors.

# Driven Dimensions
Because the end caps are designed to fit the hull, there are a number of dimensions that must pair with corresponding dimensions of the hull. They are:
1 The diameter of the plug
2 The plug length
3 O-ring and corresponding gland size
4 Fastening holes and locations

# Non-Driven Variables
The following is a list of variables that are not decided by the hull body:
## Material
The end caps are made of aluminum 6061, because it is highly dependable, easy to machine, and cheap.
## Thickness
The thickness of the flat plate (where the electrical connections will be) was designed to withstand the pressure at the very bottom of the competition pool, which is 38' deep. According to the NOAA “At sea level, the air that surrounds us presses down on our bodies at 14.5 pounds per square inch … For every 33 feet (10.06 meters) you go down, the pressure increases by 14.5 psi." Thus, the pressure at 38' deep was calculated according to the equation:  

    P = P0 + h * dP/dh  

Where P is the pressure experienced at some depth, h, and P0 is the initial pressure, or 14.5 psi. At 38' the pressure will be 31.2 psi. Accounting for a factor of safety of 3.5 (commonly used for pressure vessels) the pressure designed for was 109.2 psi, or 752.9 kPa.
    Then, assuming the end cap to be a circular plate, the thickness was calculated from the following equation listed on roymech.co.uk:  

    Sm = 3(3 + nu)Pr^2/(8t^2)  

Sm is the maximum stress, nu is Poisson’s ratio (0.35 for Al 6061), r is the radius of the plate, and t is the thickness. Note that this equation is in SI units. By setting Sm equal to the UTS of the Al used (35 ksi = 241 MPa) the thickness must be at least 5.94 mm or .234". Thus a quarter inch thickness will be used because its an easy dimension to read and machine.
    
## Electrical connections and their placement
With a limited knowledge about electrical connectors or where our electrical connections will be coming from and going to, the easiest placement to design was simply a grid that leaves enough space between connectors and the walls of the plug for easy installation and removal. The following list of electrical components must be accommodated:  

    2 large power connections (2 for batteries and one for a wall adapter, these are 2 pins each and need to support around 30 amps)
    3 10-pin connectors for the cameras.  
    1 8-pin connector for sensor pod data
    1 4 pin connector for sensor pod power and gpio
    6 3 pin connectors for motors
    1 8 pin connector for computer ethernet
    1 4 pin connector for kill switch  

## Safety precautions
Aside from the second O-ring, an extra safety measure was taken by adding an a Schrader air valve to the end cap that does not have electrical connections. This valve will allow the team to pressurize the inside of the hull, to impede water from entering the hull in the event of a leak.

## Handles
The handles are copies of the fastening extrusions, but without the fastening holes through them. Two of these have holes in them which were used to make machining the parts easier, they have no practical purpose now that the caps are made.