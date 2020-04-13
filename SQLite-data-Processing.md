All scripts are in the [scripts](https://github.com/PNHP/COA_Tools/tree/master/scripts) folder.

* `00_PathsAndSettings.r` - This is a script full of parameters called before each script that keeps everything in sync.
* `0_COAdb_creator.r` - 
* `1_insertSGCN.r` - 
* `2_insertCountyMuni.r` - 
* `2a_insertNaturalBoundaries.r` - 
* `3_ActionsCleanup.r` - 
* `4_habitats.r` - 
* `5_ProtectedLandAgencies.r` - 
* `6_Threats.r` - 
* `6a_COA_species_populator v.5 table dissolve Occurrence.py` - 
* `7_SGCNbyPU.r` - 
* `8_Indexes.r` - Note that index generation isn't being handled automatically by the script at this time due to bugginess, but the SQL commands are here for copying over to the sql browser.