## 1D Heat Conduction Using Explicit Finite Difference Method

This project explains how to solve the one dimensional heat conduction problem in a metal rod using a simple numerical method in MATLAB. The aim is to find how temperature changes along the length of the rod with time until it becomes stable.

The heat conduction problem is based on a standard equation that relates change in temperature with time and position. In this work, the equation is solved using the explicit finite difference method. In this approach, the change in temperature with time is approximated using values from the current time step, and the change in temperature with position is calculated using nearby points on the rod. This gives a simple formula that helps update the temperature step by step.

The rod length is taken as zero point seven five meters and it is divided into small sections using a fixed step size. A small time step is also used to ensure smooth and stable calculations. The thermal property of the material is assumed constant for simplicity. The left end of the rod is kept at one hundred degree Celsius and the right end is maintained at zero degree Celsius. Initially, the entire rod is assumed to be at zero temperature.

The solution starts by assigning initial values to all points on the rod. Then, using a loop, the temperature at each interior point is updated repeatedly using the finite difference formula. The boundary points remain fixed throughout the process. This iteration continues until the change in temperature between two consecutive steps becomes very small, which indicates that steady state has been reached.

The final result shows how temperature varies along the rod. As expected, the temperature gradually decreases from one hundred degree Celsius at the left end to zero degree Celsius at the right end. The final distribution becomes almost a straight line, which is typical for steady heat conduction in a rod with fixed end temperatures.

To run the program, open MATLAB and run the script file. The output will display a graph showing temperature variation along the rod length. This project helps in understanding how numerical methods can be used to solve heat transfer problems and gives a basic idea of temperature distribution in solid materials.
