Welcome to the openLANE-Sky130-Workshop wiki!

Below is the openLANE flow (RTL2GDSII):

![OpenLANE Flow](https://github.com/efabless/openlane/blob/master/doc/openlane.flow.1.png)

Working directory and available folders:

![Working Directory](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Working_dir_openLANE_PDK.JPG)

Note that PDK is the process design kit, this is very important in the open source design environment. The PDK folder contains delay,minimum length and  foundry capabilities of process across PVT corners.In this workshop, the directory is:

![OpenLANE Working directory](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/Working_dir_openLANE.JPG)  

Below is the command to start openLANE

![OpenLANE Intro](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/OpenLANE_Intro.JPG)

Adding Package openLANE 0.9:

![OpenLANE Package](https://github.com/soorajkvl/openLANE-Sky130-Workshop/blob/main/OpenLANE_Package.JPG)


It is important to prepare the design after invoke the package. The current design is picorv32a.

 

**Synthesis**
1. yosys - Performs RTL synthesis
2. abc - Performs technology mapping
3. OpenSTA - Pefroms static timing analysis on the resulting netlist to generate timing reports


