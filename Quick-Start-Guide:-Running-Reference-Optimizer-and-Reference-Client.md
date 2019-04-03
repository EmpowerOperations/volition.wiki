## Quick Start Guide

1. Start both Reference Optimizer and Reference Plugin
2. Register: Click on register on Plugin, you can also specify a name you want you plugin to be called.
    - To rename an existing plugin, input new name in the name textfield, and then click on rename
3. Setup your problem in reference plugin, you can:
    - Click on `Add` above input table to add a input parameter, you can change the name, lower bound and upper bound of the parameter from the table.
    - Click on `Add` above output table to add a output Parameter, change the name of the parameter from the table
    - To remove, selected a parameter from the table and click on `Remove`
4. Click on `sync` in reference plugin or `refresh` in reference optimizer to update plugin setting on Optimizer side.
5. Add an associated setup by clicking on `add setup` for the plugin, click on refresh will also update the associated setup to the plugin. 
    - you can remove the setup by clicking on `remove setup` under the plugin or click `remove` when a setup is selected 
6. Modify the optimizer specific setting in the Simulation Setup. This allows you to have:
    - Custom bound on input variable that optimizer will explore. To do so, `double click` on the bound, input new 
bound and press `Enter`. To discard change, press `Esc` or click away.
    - Timeout to limiting the running time of an evaluation
7. Click on `Start` Button to start
    - Optimizer should start sending input to Plugin to evaluate
    - Once plugin done evaluation, it will return result back to Optimizer and Iteration finished
    - Evaluation result will be added to Results
    - Such iteration will be repeated until `Stop Optimization` is clicked on either side.
8. Click on `Stop` to stop
9. Click on unregister from Reference Plugin to remove the node in Optimizer
    - You can also achieved this by clicking on delete on reference optimizer


