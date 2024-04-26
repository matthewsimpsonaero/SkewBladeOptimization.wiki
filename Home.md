# Skew Blade Optimization Guide

This wiki provides detailed instructions on conducting skew blade optimization for future research in turbine technology. Follow the steps outlined below to execute the optimization process effectively using the provided MATLAB scripts.

## File Structure of the Repo

The structure of the files in the repo are as follows

- **[@Airfoil](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/%40Airfoil)**: Contains the airfoil generaton code to generate the airfoil shape from the NACA 4/5 series values to provide to XFOIL
- **[@Xfoil](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/%40XFOIL)**: Contains the matlab scripts that run Xfoil
- **[Archive](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Archive)**: Contains old scripts used for debugging and methodology planning
- **[Code Outputs](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Code%20Outputs)**: Contains output files from `Blade_optimizer.m`
- **[Genetic Algorithm Functions](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Genetic%20Algorithm%20Functions)**: Contains functions for use in the genetic algorithm such as `Generate_Inital_Population.m` and `Generate_Offspring.m` 
- **[How To Images](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/How%20To%20Images)**: Contains images used in this WIKI
- **[Images](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Images)**: Contains images used in the generation of the AIAA Paper
- **[Initalization Functions](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Initalization%20Functions)**: Contains functions for use in `Blade_optimizer.m` such as `Plot_Reynolds_Number.m` and `Generate_Chord_Plot.m`
- **[Paper Scripts](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Paper%20Scripts)**: Contains scripts used in generating figures for the AIAA Paper
- **[Pitch Optimization Functions](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Pitch%20Optimization%20Functions)**: Contains functions used in `QBlade_Pitch_Optimizer.m` such as `plotObjectiveFunction.m`
- **[QBlade Simulations](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/QBlade%20Simulations)**: Contains QBlade project files for the experimental turbines
- **[Twist Optimization (1200 Airfoils/ 20 Deg/ 30 Deg)](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Twist%20Optimization%2020%20Deg)**: Contains QBlade outputs for use in `QBlade_Pitch_Optimizer.m`
- **[XFOIL](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/XFOIL)**: Local Version of XFOIL

## Getting Started with `Blade_optimizer.m` (Airfoil Selector)

This script calculates the Reynolds and Mach numbers and employs a Genetic Algorithm for optimization. Begin by setting the input parameters:

### Input Parameters
- **V_inf**: Inflow velocity of the wind tunnel (m/s).
- **Blade_length**: Length of the blade from base to tip (meters). Exclude any securement apparatus in the hub.
- **Skew_angle**: Angle of flow direction relative to a perpendicular line from the turbine disc face (degrees).
- **n**: Number of elements the turbine blade is discretized into.
- **Hub_radius**: Radius of the blade securement hub.

### Fluid Characteristics
Modify these variables to adjust the simulation's fluid properties. This could most likely be modified to allow for liquids:
- **Temp**: Temperature of the inflow (Celsius).
- **Atmos_pressure**: Static pressure of the inflow (pascals).
- **Dynaic_viscosity**: Dynamic viscosity of the inflow fluid.
- **Gamma**: Ratio of specific heats for Mach number determination.
- **Molar_mass**: Molar mass of the fluid (grams/mole).

### Genetic Algorithm Parameters
Set these parameters to initialize the genetic algorithm:
- **Starting_population**: Number of initial airfoils.
- **Num_generations**: Number of generations for optimization.
- **Num_parents**: Row vector of selected parents per generation.
- **Num_offspring**: Row vector of offspring per generation.
- **carryover**: Number of top-performing parents carried over to the next generation.

### Running the Optimization
Define the above parameters in the script, and execute it to optimize the airfoils at each blade element. 

The code will use the derived equations to determine `V_X` `V_Y` and the `Velocity_Direction` using the following formulas:

```matlab
% Calculation of the tangential and radial velocity components
% See AIAA Paper equations 3 and 4
V_Y(i,1:360) = V_inf * cosd(skew_angle) - omega * (Element_location(i) + hub_radius) * sind(skew_angle) * sind(theta) * cosd(skew_angle); 
% See AIAA Paper equations 2 and 6
V_X(i,1:360) = V_inf * sind(skew_angle) * sind(theta) + omega * (Element_location(i) + hub_radius); 
% Calculation of the velocity direction. See slide 13 of conference presentation
Velocity_Direction(i,1:360) = atan2d(V_Y(i,1:360), V_X(i,1:360)); 
```

The Reynolds number and Mach number are found using:

```matlab
Average_Velocity(i) = mean(sqrt(V_X(i,:).^2+V_Y(i,:).^2));
Average_Mach(i) = mean(sqrt(V_X(i,:).^2+V_Y(i,:).^2) ./ sqrt(gamma_air*(R*1000/molar_mass_air)*(air_temp+273.15)));
```

The script produces two output files:
- **Generational_Best.txt**: Best-performing airfoil per generation. [View Example](https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/Code%20Outputs/Integration%20CL%20Over%20CD%201200%20Airfoils/Generational_Best.txt)
- **Results.txt**: Final selected airfoil for each element. [View Example](https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/Code%20Outputs/Integration%20CL%20Over%20CD%201200%20Airfoils/results_final.txt)

### Example Outputs
<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/SeenVelocity.png?raw=true" width="30%" />
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/Chord.png?raw=true" width="30%" />
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/phi.png?raw=true" width="30%" />
</p>


# Getting Started with `QBlade_Pitch_Optimizer.m` (Twist Selection)

This document provides detailed instructions for using the `QBlade_Pitch_Optimizer.m` script to model the axial and tangential induction factors and the angle of attack of the blades as the turbine azimuth sweep is traversed.

## QBlade Setup
- **Load Airfoils**: Based on the airfoils and number of elements selected from `Blade_optimizer.m`, load all candidate airfoils into QBlade using the NACA airfoil generator.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/AirfoilGenerator.PNG?raw=true" width="70%" />
</p>

- **Enter Reynolds and Mach Numbers**: Input the Reynolds number and Mach number for each element using the `Average_Velocity` and `Average_Mach` from `Blade_optimizer.m`.
- **XFOIL Analysis**: Execute the local XFOIL analysis for the airfoils.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/QBladeXfoil.PNG?raw=true" width="60%" />
</p>

- **Generate Viterna Polars**: Use the extrapolate function to generate the Viterna polars of the airfoils.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/Polars.PNG" width="60%" />
</p>

- **Blade Definition**: Configure the blade properties in QBlade.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/BladeDef.PNG" width="60%" />
</p>

- **Optimization for Betz Twist**: Navigate to optimize settings, enter the optimal TSR from the `TSR` variable in `Blade_optimizer.m`, select Betz under Opt Twist, choose None in Opt Chord, and press Optimize.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/Optimizer.PNG" width="60%" />
</p>

- **Turbine and Simulation Settings**: Define the turbine settings, select the appropriate wake type, set up the turbine simulation, and adjust the global rotation Z to match the `Skew_Angle` from `Blade_optimizer.m`. Configure the Windspeed using `V_inf` from `Blade_optimizer.m`, enter the `TSR` variable, set the Azimuth step to 1 degree, and set the number of timesteps to 720.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/TurbineDef.PNG" width="60%" />
</p>

- **Run Simulation and Analyze Data**: Start the simulation, then in the graph view, select the Reynolds number at blade 1 to display.

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/GraphView.PNG" width="60%" />
</p>

### Data Extraction and Management
- **Set Plot Blade Section**: Begin by setting the Plot Blade Section to 0%. Right-click on the plot and select "Copy data" to copy the data to the clipboard.
- **Create File Structure**: Organize your data following a predefined structure similar to [this example](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Twist%20Optimization%2020%20Deg). For each element folder, create [TXT files](https://github.com/matthewsimpsonaero/SkewBladeOptimization/tree/main/Twist%20Optimization%2020%20Deg/Element%200) as necessary.
- **Paste Data**: Insert the copied data into the appropriate TXT files. Repeat this process for the Angle of Attack, Axial Induction, and Tangential Induction for blade 1.
- **Iterate for Each Element**: Continue this process for each blade element. Adjust the Plot Blade Section in increments matching the element distribution (e.g., 0%, 10%, 20%, etc.) for a blade with n number of elements.

## Configuration of `QBlade_Pitch_Optimizer.m`
To configure the script properly for your data and simulation environment, follow these steps:
- Enter the path to the folder with each elements data to replace the line: 
```matlab
addpath(genpath('./Twist Optimization 20 Deg')) 
```
- Enter the element number that is being run
- Enter the airfoil code for that element from QBlade
- Enter the `Average_Mach`of the element from `Blade_optimizer.m`
- Enter the `LamdaR` of the element from `Blade_optimizer.m`
- Enter the Betz pitch value from the QBlade optimization 

The code will run a fine Xfoil on the airfoil and then generate a Viterna Extrapolation of the data:

<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/CL.png?raw=true" width="40%" />
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/CD.png?raw=true" width="40%" />
</p>

The Objecitve function will then run sweeping across candidate pitch values, summing the total contribution of each angle of azimuth across the 0-360 degree sweep using ghe Novel twist function:

```matlab
for i = 1:length(pitch_range)
sum_across_azimtuh = 0;
for theta = 1:360
phi_function_deg = @(theta_deg) interp1(theta_deg_vec, phi_vector_deg, theta_deg, 'spline');
alpha_deg = phi_function_deg(theta) - candidate_pitches(i);
Cd_val = interp1(alpha_data_deg, Cd_data, alpha_deg, 'spline', 'extrap');
Cl_val = interp1(alpha_data_deg, Cl_data, alpha_deg, 'spline', 'extrap');
termlambda_r^3 * a_prime(theta+1) * (1 - a(theta+1)) * (1 - ((Cd_val / Cl_val) * cotd(phi_function_deg(theta))));
sum_across_azimtuh = sum_across_azimtuh + term;
end
totalObjectiveFunction(i) = sum_across_azimuth
end

[val,idx] = max(totalObjectiveFunction);
best_pitch = pitch_range(idx);
```

The following output will be generated along with the point of maximum objective function value, which coorisponds to the best pitch for that element. Repeat this process for each element until a new pitch distrobution for the blade has been determined. It may also be benifical to implment a best fit curve through the data to remove any simulation irregularities and smooth the pitch curve.

### Example Output
<p align="center">
  <img src="https://github.com/matthewsimpsonaero/SkewBladeOptimization/blob/main/How%20To%20Images/ObjectiveFunction.png?raw=true" width="50%" />
</p>