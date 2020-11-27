Welcome to the openLANE-Sky130-Workshop wiki!

Below is the openLANE flow (RTL2GDSII):

![OpenLANE Flow](https://github.com/efabless/openlane/blob/master/doc/openlane.flow.1.png)

Working directory and available folders:

![Working Directory](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/Working_dir_openLANE_PDK.JPG)

Note that PDK is the process design kit, this is very important in the open source design environment. The PDK folder contains delay,minimum length and  foundry capabilities of process across PVT corners.In this workshop, the directory is:

![OpenLANE Working directory](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/Working_dir_openLANE.JPG)  

Before start the OpenLANE, important to make sure the file ./designs/[design]/config.tcl available and updated as per need.

Config file:

![config.tcl](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/COFIG_TCL.JPG)

Below is the command to start openLANE:

![OpenLANE Intro](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/OpenLANE_Intro.JPG)

Adding Package openLANE 0.9:

![OpenLANE Package](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/OpenLANE_Package.JPG)

It is important to prepare the design after invoke the package. The current design is picorv32a.so we need to issue prep -design picorv32a which will merge all the LEF and also complete padding:

![preparing](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/preparing.JPG)

After preparing, we need to perform synthesis. The Mapping and static timing analysis also performed in the Synthesis stage.below are the open source tools used for each tasks:

**Synthesis**

1. yosys - Performs RTL synthesis
2. abc - Performs technology mapping
3. OpenSTA - Performs static timing analysis on the resulting net-list to generate timing reports

**_run_synthesis_** is the command for start synthesis. Synthesis takes a few minutes(according to the depth of design), below is the result summary:
![Synthesis](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Snapshots/picorv32a_synthesis_result.JPG) 

Important is flop ratio. the **flop ratio = Total number of flip-flops / Total number of Cells**

Here,the total number of D flip-flop = 1634 and total number of Cells = 17323 and the ratio = 0.094

All the runs available in working_dir/openLANE/design/picorv32a/runs directory names as date.


**Floorplan and PDN:**

This is the first major step in getting your layout done, and this is the most important one.Your floorplan determines your chip quality. Floorplanning includes
* Define the size of your chip/block and Aspect ratio
* Defining the core area and IO core spacing
* Defining ports specified by top level engineer.
* Design a Floor Plan and Power Network with horizontal metal layer such that the total IR Drop must be less than 5% (VDD+VSS) of VDD to operate within the power budget.
* IO Placement/Pin placement
* Allocates power routing resources
* Place the hard macros (fly-line analysis) and reserve space for standard cells. 
* Defining Placement and Routing blockages blockages
* If we have multi height cells in the reference library separate placement rows have to be provided for two different unit tiles.
* Creating I/O Rings
* Creating the Pad Ring for the Chip
* Creating I/O Pin Rings for Blocks     

_**Tools:**_

1. init_fp - Defines the core area for the macro as well as the rows (used for placement) and the tracks (used for routing)
2. ioplacer - Places the macro input and output ports
3. pdn - Generates the power distribution network
4. tapcell - Inserts welltap and decap cells in the floorplan
                  
Floorplan config:

