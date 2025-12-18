This page is mainly a cheatsheet for myself to have the important information about librelane, IHP's PDK and other related stuff all in one place.

# Classic Flow
## Linting
1. [Verilator.Lint](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-verilator-lint)
2. [Checker.LintTimingCunstructs](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-checker-linttimingconstructs)
3. [Checker.LintErrors](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-checker-linterrors)
4. [Checker.LintWarnings
](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-checker-lintwarnings)

## Synthesis
5. [Yosys.JsonHeader](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-yosys-jsonheader)
6. [Yosys.Synthesis](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-yosys-synthesis)
7. [Checker.YosysUnmappedCells](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-checker-yosysunmappedcells)
8. [Checker.YosysSynthChecks](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-checker-yosyssynthchecks)
9. [Checker.NetlistAssignStatements](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-checker-netlistassignstatements)

## Static Timing Analysis (STA)
10. [OpenROAD.CheckSDCFiles](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-openroad-checksdcfiles)
11. [OpenROAD.CheckMacroInstances](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-openroad-checkmacroinstances)
12. [OpenROAD.STAPrePNR](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-openroad-staprepnr)

## Floorplanning
Floorplanning defines the layout and organization of I/O pads, macros, power/ground structures and more on the chip. The goal is to minimise wiring congestion, optimise placement and ensure efficient power distribution.

13. [OpenROAD.FLoorplan](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-openroad-floorplan)
14. [Odb.CheckMacroAntennaProperties](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-odb-checkmacroantennaproperties)

## Placement
15. [Odb.SetPowerConnections](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-odb-setpowerconnections)
16. [Odb.ManualMacroPlacement](https://librelane.readthedocs.io/en/latest/reference/step_config_vars.html#step-odb-manualmacroplacement)

## 

# Config File
## Example
```json
{
	"meta": 
	{
		"version": 3,
		"flow": "Chip",
		"substituting_steps": 
		{
			"Checker.IllegalOverlap": null,
			"KLayout.Antenna": null,
			"Checker.KLayoutAntenna": null
		}
	},
	"DESIGN_NAME": "chip_top",
	"VERILOG_FILES": 
	[
		"dir::../src/chip_top.sv",
		"dir::../src/chip_core.sv"
	],
	"PRIMARY_GDSII_STREAMOUT_TOOL": "klayout",
	"PAD_SOUTH": 
	[
		"clk_pad",
		"rst_n_pad",
		"bidirs\\[0\\].bidir_pad",
		"bidirs\\[1\\].bidir_pad",
		"bidirs\\[2\\].bidir_pad",
		"bidirs\\[3\\].bidir_pad",
		"bidirs\\[4\\].bidir_pad",
		"bidirs\\[5\\].bidir_pad",
		"bidirs\\[6\\].bidir_pad",
		"bidirs\\[7\\].bidir_pad"
	],
	"PAD_EAST": 
	[
		"analogs\\[0\\].analog_pad",
		"analogs\\[1\\].analog_pad",
		"analogs\\[2\\].analog_pad",
		"analogs\\[3\\].analog_pad",
		"analogs\\[4\\].analog_pad",
		"analogs\\[5\\].analog_pad",
		"analogs\\[6\\].analog_pad",
		"analogs\\[7\\].analog_pad",
		"vdd_pads\\[0\\].vdd_pad",
		"vss_pads\\[0\\].vss_pad"
	],
	"PAD_NORTH": 
	[
		"outputs\\[7\\].output_pad",
		"outputs\\[6\\].output_pad",
		"outputs\\[5\\].output_pad",
		"outputs\\[4\\].output_pad",
		"outputs\\[3\\].output_pad",
		"outputs\\[2\\].output_pad",
		"outputs\\[1\\].output_pad",
		"outputs\\[0\\].output_pad",
		"iovdd_pads\\[0\\].iovdd_pad",
		"iovss_pads\\[0\\].iovss_pad"
	],
	"PAD_WEST": 
	[
		"inputs\\[9\\].input_pad",
		"inputs\\[8\\].input_pad",
		"inputs\\[7\\].input_pad",
		"inputs\\[6\\].input_pad",
		"inputs\\[5\\].input_pad",
		"inputs\\[4\\].input_pad",
		"inputs\\[3\\].input_pad",
		"inputs\\[2\\].input_pad",
		"inputs\\[1\\].input_pad",
		"inputs\\[0\\].input_pad"
	],
	"PNR_SDC_FILE": "dir::chip_top.sdc",
	"SIGNOFF_SDC_FILE": "dir::chip_top.sdc",
	"FALLBACK_SDC": "dir::chip_top.sdc",
	"VDD_NETS": 
	[
		"VDD"
	],
	"GND_NETS": 
	[
		"VSS"
	],
	"CLOCK_PORT": "clk_PAD",
	"CLOCK_NET": "clk_pad/p2c",
	"CLOCK_PERIOD": 20,
	"FP_SIZING": "absolute",
	"DIE_AREA": 
	[
		0,
		0,
		1600,
		1600
	],
	"CORE_AREA": 
	[
		365,
		365,
		1235,
		1235
	],
	"PL_TARGET_DENSITY_PCT": 10,
	"GRT_ALLOW_CONGESTION": true,
	"PDN_CORE_RING": true,
	"PAD_BONDPAD_NAME": "bondpad_70x70_novias",
	"EXTRA_GDS": 
	[
		"dir::../ip/bondpad_70x70/gds/bondpad_70x70.gds",
		"dir::../ip/bondpad_70x70_novias/gds/bondpad_70x70_novias.gds"
	],
	"EXTRA_LEFS": 
	[
		"dir::../ip/bondpad_70x70/lef/bondpad_70x70.lef",
		"dir::../ip/bondpad_70x70_novias/lef/bondpad_70x70_novias.lef"
	],
	"IGNORE_DISCONNECTED_MODULES": 
	[
		"bondpad_70x70",
		"bondpad_70x70_novias"
	],
	"PDN_CORE_RING_VWIDTH": 15,
	"PDN_CORE_RING_HWIDTH": 15,
	"FP_PDN_CORE_RING_VSPACING": 5,
	"FP_PDN_CORE_RING_HSPACING": 5,
	"PDN_CORE_RING_CONNECT_TO_PADS": true,
	"PDN_ENABLE_PINS": false,
	"MAGIC_EXT_UNIQUE": "notopports"
}
```
## Meta
### version
### flow
### substituting_steps

## DESIGN_NAME
## VERILOG_FILES
## PRIMARY_GDSII_STREAMOUT_TOOL
## PAD_SOUTH
## PAD_EAST
## PAD_NORTH
## PAD_WEST
## PNR_SDC_FILE
## SIGNOFF_SDC_FILE
## FALLBACK_SDC
## VDD_NETS
## GND_NETS
## CLOCK_PORT
## CLOCK_NET
## CLOCK_PERIOD
## FP_SIZING
## DIE_AREA
## CORE_AREA
## PL_TARGET_DENSITY_PCT
## GRT_ALLOW_CONGESTION
## PDN_CORE_RING
## PAD_BONPAD_NAME
## EXTRA_GDS
## EXTRA_LEFS
## IGNORE_DISCONNECTED_MODULES
## PDN_CORE_RING_VWIDTH
## PDN_CORE_RING_HWIDTH
## FP_PDN_CORE_RING_VSPACING
## FP_PDN_CORE_RING_HSPACING
## PDN_CORE_RING_CONNECT_TO_PADS
## PDN_ENABLE_PINS
## MAGIC_EXT_UNIQUE