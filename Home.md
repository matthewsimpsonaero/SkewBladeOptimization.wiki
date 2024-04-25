# Within this wiki are instructions on how to run the skew blade optimization for future work on turbine research.

## Blade_optimizer.m (Reynolds + Mach number determination and Genetic Algorithm)
To begin the process, the variables located within the "Input parameters" must be defined. These variables include:
> 1. V_inf, This is the inflow velocity of the wind tunnel in meters per second.
> 2. Blade_length, This is the length of the blade from the base to the tip in meters. Do not include any securement apparatus in the hub for this measurement.
> 3. Skew_angle, This is the angle of flow direction relative to a perpendicular line drawn from the turbine disc face in degrees. Where 0 degrees represents flow perpendicular to the turbine face (most efficient), and 90 degrees represents flow parallel to the turbine face (least efficient)
> 4. n, This is the number of elements the turbine blade will be discretized into. More elements will yield higher accuracy results, but with an increase in computational time
> 5. Hub_radius, This is the radius of the blade securement hub that dictates where the first element of the blade will begin.

Additional input variables may be modified to dictate the characteristics or type of fluid being used in the simulation:
> 1. Temp, Temperature of the inflow in Celsius.
> 2. Atmos_pressure, Static pressure of the inflow in pascals.
> 3. Dynaic_viscosity, The dynamic viscosity of the gas or liquid being used as an inflow fluid.
> 4. Gamma, Ratio of specific heats of the fluid used in mach number determination.
> 5. Molar_mass, The molar mass of the fluid in grams per mole.

The code works by using the derived elemental velocity magnitude and direction equations discussed in the AIAA paper to determine the average Reynolds and mach numbers of the incoming flow at each element.

To determine the optimal airfoils at each elemental Reynolds and Mach number, a genetic algorithm has been used. More information can be found within the AIAA paper. To run this algorithm, some input parameters must be defined:

> 1. Starting_population, The number of initial airfoils used to fill the possible domain.
> 2. Num_generations, The number of generations the GA will use to find the optimal airfoil.
> 3. Num_parents, The row vector of parents that will be selected for each generation. **This must be Num_generations-1 elements in length**
> 4. Num_offspring, The row vector of offspring that will be generated for each generation. **This must be Num_generations-1 elements in length**
> 5. carryover, The amount of best performing parents that will be carried over into the next generation. **This must be less than Num_parents**

Once these values are supplied. The algorithm will run for each blade element sequentially. During the execution, two files will be generated. Generational_Best.txt will contain the best-performing airfoil for each generation. Results.txt will contain the final airfoil selected for that element.

## QBlade_Pitch_Optimizer.m (Twist selection)

