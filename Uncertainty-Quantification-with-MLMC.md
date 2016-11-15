This section will be dedicated to demonstrating how **Flooddrake** can be used with **Firedrake-mlmc** (available at https://github.com/firedrakeproject/firedrake-mlmc) to solve uncertainty quantification shallow water problems using multilevel Monte Carlo.

An uncertain flooding problem will be consider. The initial profile of the free-surface depth is shown below, with the topography of the land given by a white mesh, and flooded land shown in blue. The darker areas of the topography represent dips and bumps. The sides of the topography are tilted to create river banks. This can be seen by the 3D profile also below.

![Initial profile of single realisation of flooding problem](https://github.com/alsgregory/plots/blob/master/flooddrake/flood_plain_initial_profile.png)

![Initial surface profile of single realisation of flooding problem](https://github.com/alsgregory/plots/blob/master/flooddrake/flood_plain_initial_surface.png)

The state, with a log-normally distributed magnitude of rainfall (spatially uniform), is simulated over the time interval [0, 500]. Water flows down the bumpy river banks to flood the bottom of the river and create pools of water in the dips.

![Final profile of single realisation of flooding problem](https://github.com/alsgregory/plots/blob/master/flooddrake/flood_plain_end_profile.png)


A standard Monte Carlo simulation of this model could be carried out to approximate statistics of the random field solution to this problem. However, given the cubic rate of complexity cost growth with the increase in resolution of this problem (see below scaling plot), one finds that approximating these statistics with a high accuracy (low discretization bias / low variance) we would require an infeasible amount of computational effort.

![Complexity scaling of flooding problem](https://github.com/alsgregory/plots/blob/master/flooddrake/complexity_scaling_flooding_problem.png)

Thus we consider use of the multilevel Monte Carlo method to reduce the computational complexity of this uncertainty quantification.

![Asymptotic decay of sample statistics for state in flooding problem](https://github.com/alsgregory/plots/blob/master/flooddrake/asymptotic_stats_2d_flood_plain.png)

![Multilevel Monte Carlo speed up for estimating statistics for state in flooding problem](https://github.com/alsgregory/plots/blob/master/flooddrake/mlmc_speed_up_2d_flood_plain.png)