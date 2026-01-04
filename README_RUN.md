# Run instructions — Sample.slx

Prerequisites
- MATLAB with Simulink (tested / produced with R2019a).

Quick start
1. Open MATLAB and change the current folder to the project root (where `Sample.slx` is located).

```matlab
cd('E:/PFC')
open_system('Sample.slx')
% To start simulation:
sim('Sample')
% Or, equivalently:
set_param('Sample','SimulationCommand','start')
```

2. Monitor scopes/plots in the Simulink window, or export simulation logs from the Simulation Data Inspector.

Notes
- The `slprj/` folder contains generated build/simulation artifacts and is listed in `.gitignore` to avoid committing generated files. Regenerating the folder is automatic when you run simulations or build the model in Simulink.
- If your model needs additional toolboxes, MATLAB will warn about missing library links when opening the model; please install the required toolboxes for R2019a.
