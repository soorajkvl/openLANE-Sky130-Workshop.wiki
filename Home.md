Welcome to the openLANE-Sky130-Workshop wiki!

Below is the openLANE flow (RTL2GDSII):

![OpenLANE Flow](https://github.com/efabless/openlane/blob/master/doc/openlane.flow.1.png)

Working directory and available folders:

![Working Directory](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Working_dir_openLANE_PDK.JPG)

Note that PDK is the process design kit, this is very important in the open source design environment. The PDK folder contains delay,minimum length and  foundry capabilities of process across PVT corners.In this workshop, the directory is:

![OpenLANE Working directory](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Working_dir_openLANE.JPG)  

Before start the OpenLANE, important to make sure the file ./designs/[design]/config.tcl available and updated as per need.

Config file:

![config.tcl](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/COFIG_TCL.JPG)

Below is the command to start openLANE:

![OpenLANE Intro](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/OpenLANE_Intro.JPG)

Adding Package openLANE 0.9:

![OpenLANE Package](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/OpenLANE_Package.JPG)

It is important to prepare the design after invoke the package. The current design is picorv32a.so we need to issue prep -design picorv32a which will merge all the LEF and also complete padding:

![preparing](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/preparing.JPG)

After preparing, we need to perform synthesis. The Mapping and static timing analysis also performed in the Synthesis stage.below are the open source tools used for each tasks:

**Synthesis**

1. yosys - Performs RTL synthesis
2. abc - Performs technology mapping
3. OpenSTA - Performs static timing analysis on the resulting net-list to generate timing reports

**_run_synthesis_** is the command for start synthesis. Synthesis takes a few minutes(according to the depth of design), below is the result summary:
![Synthesis](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/picorv32a_synthesis_result.JPG) 

Important is flop ratio. the **flop ratio = Total number of flip-flops / Total number of Cells**

Here,the total number of D flip-flop = 1634 and total number of Cells = 17323 and the ratio = 0.094

All the runs available in working_dir/openLANE/design/picorv32a/runs directory names as date.






