All scripts for this section are in the `RangeMaps` subfolder for the scripts.

# Create the Data
This step summarizes sgcnXpu data from the sqlite databases and joins in with county and HUC boundaries within a geodatabase. This script copies a template geodatabase as well as the MXDs to the current update folder.  To use, simply run `1_RangeUnit creator.r`

# Create the MXDs
There's an automated step to this as well as a manual step. See below.
## Populate MXDs
This is a python script that takes a template mxd (one for county, one for HUC08) and loads the species data into it. To run, use the script `2_coa_rangemap_mxd.py` -- make sure to update the path name (python isn't set up to use the same variables like we in R).
## Manual Processing of the MXDs
Due to some ArcPy limitations that prevent some parts of the MXD creation process from being automated the following steps need to be done to create the final product.  This normally takes about 15 minutes to complete both MXDs.
1. Open the `SGCNCountyRangeMaps.mxd`
2. Select all the layers in a particular group (you can click on the first layer (eg. blandings turtle, hold down <shift>, and select the last (eg. wood turtle) to select all within a group. Holding down <ctrl>, click the little +/- sign next to the first one to collapse the symbology display. **Repeat for all groups.**
3. Select the 'SGCN County Range Maps' heading at the top of the TOC. Right-click and chose 'Collapse all layers' to minimize the list.
4. Right-click on the 'SGCN County Range Maps' heading again and select 'New Group Layer'.  Name this new group as 'Invertebrates'. Move the Bees, Beetles, Butterflies, Caddisflies, Cave Invertebrates, Craneflies, Crayfishes, Dragonflies and Damselflies, Freshwater Snails, Mayflies, Moths, Mussels, Spiders, Stoneflies, Terrestrial Snails, and True Bugs groups into this new group. _Make sure they are in alphabetical order_
5. Right-click on the 'SGCN County Range Maps' heading again and select 'New Group Layer'.  Name this new group as 'Reptiles'. Move the Lizards, Snakes, and Turtles groups into this new group. _Make sure they are in alphabetical order_
6. Right-click on the 'SGCN County Range Maps' heading again and select 'New Group Layer'.  Name this new group as 'Amphibians'. Move the Frogs and Salamander groups into this new group. _Make sure they are in alphabetical order_
7. Rearrange all the groups to the following order: All Taxa Groups, Birds, Mammals, Amphibians, Fishes, Reptiles, and Invertebrates.
8. Make sure all the high-level groups are turned off.
9. Save and close the mxd.

_Repeat for the SGCNWatershedRangeMaps.mxd_ layer.