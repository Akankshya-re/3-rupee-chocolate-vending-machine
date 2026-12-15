# Innovus MMMC setup notes

- Import synthesized `vm_netlist.v`.
- Add the workshop technology and cell LEF files.
- Define VDD and VSS as power and ground nets.
- Create `MAX_LIB` with `slow.lib` and `MIN_LIB` with `fast.lib`.
- Create RC corner `RC` using the captable and QRC `.tch` collateral; workshop temperature: 125°C.
- Create `MAX_DELAY` = `MAX_LIB` + `RC` and `MIN_DELAY` = `MIN_LIB` + `RC`.
- Create a constraint mode using `vm_output_constraints.sdc`.
- Create `WC` using `MAX_DELAY` and `BC` using `MIN_DELAY`.
- Assign WC for setup and BC for hold analysis.
- Save the workshop configuration (`default.view`, `default.global`) where appropriate.

This is setup documentation, not proof of completed floorplanning, power planning, placement, CTS, routing, or GDSII export.
