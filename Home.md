Welcome to the openLANE-Sky130-Workshop wiki!

Below is the openLANE flow (RTL2GDSII):

![OpenLANE Flow](https://github.com/efabless/openlane/blob/master/doc/openlane.flow.1.png)


**Synthesis**
1. yosys - Performs RTL synthesis
2. abc - Performs technology mapping
3. OpenSTA - Pefroms static timing analysis on the resulting netlist to generate timing reports


