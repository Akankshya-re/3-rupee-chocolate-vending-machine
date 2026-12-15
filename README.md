# 3-Rupee Chocolate Vending Machine — Cadence Semi-Custom IC Design Flow

## Project summary
Designed and functionally verified a Verilog HDL-based vending machine using Cadence Xcelium through compilation, elaboration, and waveform-based simulation. Performed RTL synthesis and technology mapping using Cadence Genus with a 90 nm standard-cell library, generating gate-level netlists and synthesis reports. Prepared SDC timing constraints and configured Cadence Innovus with MMMC analysis views, standard-cell libraries, LEF, and RC technology files for physical design implementation.
This project documents a workshop implementation of a small vending-machine digital design, described in Verilog HDL, and the Cadence semi-custom digital IC design workflow.

The workshop notes cover:
1. RTL functional simulation using NCLaunch / Xcelium.
2. Logic synthesis using Cadence Genus and a 90 nm standard-cell library.
3. Physical-design import and MMMC configuration using Cadence Innovus.

## Tools and technologies
- Verilog HDL
- Cadence NCLaunch / Xcelium
- Cadence Genus
- Cadence Innovus
- Tcl and SDC
- 90 nm standard-cell library and foundry LEF / RC technology data

## Repository structure

```text
3-rupee-vending-machine-cadence/
├── rtl/
│   └── vendingmachine.v                 
├── testbench/
│   └── testbench.v                     
├── constraints/
│   ├── vm_input_constraints.sdc         
│   └── vm_output_constraints.sdc        
├── synthesis/
│   ├── script.tcl                       
│   ├── vm_netlist.v                     
│   └── README.md
├── physical_design/
│   ├── README.md
│   └── innovus_setup_notes.md
├── images/
│   ├── genus_synthesis_flow.png
│   ├── innovus_mmmc_setup.png
│   ├── digital_physical_design_flow.png
│   └── workshop_evidence/
├── reports/
│   └── README.md
├── .gitignore
└── README.md
```

## 1. RTL functional simulation

The RTL design and testbench are compiled and elaborated in NCLaunch, then simulated using Xcelium. Relevant input and output signals are inspected in the waveform viewer.

A typical command-line run from a directory containing the sources is:

```bash
xrun rtl/vendingmachine.v testbench/testbench.v -access +rwc -gui
```

Adapt source paths and options to the actual lab environment.

## 2. Genus synthesis

The workshop synthesis sequence is:

```tcl
read_libs /path/to/90nm/slow.lib
read_hdl vendingmachine.v
elaborate
read_sdc vm_input_constraints.sdc

set_db syn_generic_effort medium
syn_generic

set_db syn_map_effort medium
syn_map

set_db syn_opt_effort medium
syn_opt

write_hdl > vm_netlist.v
write_sdc > vm_output_constraints.sdc

report_area > vm_area.rep
report_power > vm_power.rep
report_gates > vm_gates.rep
report_timing > vm_timing.rep

gui_show
```

The path to `slow.lib` is installation-specific. The original workshop script and filenames should be checked against the actual files before execution. Add your actual `script.tcl` to `synthesis/`.

### Main synthesis outputs
- `vm_netlist.v`: synthesised gate-level Verilog netlist.
- `vm_output_constraints.sdc`: exported timing constraints.
- `vm_area.rep`: area report.
- `vm_power.rep`: power report.
- `vm_gates.rep`: gate report.
- `vm_timing.rep`: timing report.

## 3. Innovus physical-design import and MMMC setup

The workshop's PD directory receives:
- `vm_netlist.v`
- `vm_output_constraints.sdc`

The Innovus import also uses foundry-provided LEF files and technology collateral. The described MMMC setup contains:

- Library set `MAX_LIB` using `slow.lib`.
- Library set `MIN_LIB` using `fast.lib`.
- RC corner `RC`, with the supplied captable and QRC `.tch` file; workshop temperature set to 125°C.
- Delay corner `MAX_DELAY` = `MAX_LIB` + `RC`.
- Delay corner `MIN_DELAY` = `MIN_LIB` + `RC`.
- Constraint mode using `vm_output_constraints.sdc`.
- Analysis view `WC` = constraint mode + `MAX_DELAY`.
- Analysis view `BC` = constraint mode + `MIN_DELAY`.
- Setup analysis view = `WC`.
- Hold analysis view = `BC`.

This documents MMMC setup. It does not by itself mean physical implementation has been run.

### Downstream physical-design stages
The workshop introduces the sequence:
1. Floorplanning
2. Power planning
3. Placement
4. Clock-tree synthesis
5. Routing
6. GDSII generation
Use the third bullet only to the extent that you personally completed and can explain the Innovus configuration. Do not claim placement, CTS, routing, or GDSII completion without evidence.
