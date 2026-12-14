---
layout: project
title: Wind Turbine Blade Design
description: MAE 4272 wind turbine blade design, wind tunnel testing, and comparison with a performance model
technologies: [Wind tunnel testing, Performance modeling, Data analysis]
image: /assets/images/wind-turbine-power.svg
imagealt: "Line chart of shaft power versus wind speed. Simulated peak power is 0.641 W at 4 m/s, 1.252 W at 5 m/s, 2.165 W at 6 m/s, and 5.134 W at 8 m/s. Highest measured power is 0.074 W, 0.195 W, 0.487 W, and 2.046 W at the same speeds."
---

*Simulated peak shaft power versus the highest measured shaft power at each test wind speed. The 4 and 5 m/s sweeps did not bracket a peak, so those measured points are lower bounds on the achievable peak.*

For Cornell’s Fluids and Heat Transfer Laboratory, my team designed a small wind turbine blade and evaluated how much shaft power the rotor could deliver across a range of wind speeds. We used a performance model to estimate both peak power and the rotor speed at which it would occur. That gave us two predictions to check in the wind tunnel.

We tested the rotor at 4, 5, 6, and 8 m/s and varied the brake load to measure torque and rotor speed across operating points. I turned the measurements into shaft-power curves using torque times angular speed and compared them with the model. At 8 m/s, the highest measured power was 2.05 W at about 2,520 rpm, versus a simulated peak of 5.13 W at 1,505 rpm. The model overpredicted power and put the best operating point at too low a speed.

For the next iteration, I’d measure unloaded drivetrain losses and extend the brake sweeps at 4 and 5 m/s. Those tests would help separate mechanical losses from differences in blade performance and give us a stronger basis for ranking blade designs.
