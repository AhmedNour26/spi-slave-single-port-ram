# SPI Slave with Single-Port RAM

## Overview
This project implements and verifies an **SPI Slave with a Single-Port RAM** in Verilog RTL.  
The design is based on a synchronous active-low reset FSM and supports write/read transactions via the SPI interface.

The design flow covers:
- RTL design of SPI Slave, RAM, and top-level integration
- Directed testbench for SPI transactions
- Simulation flow via QuestaSim DO file
- Vivado elaboration, synthesis, and implementation
- Timing, utilization, and device views
- FSM encoding exploration (gray / one_hot / sequential)
- Final FPGA bitstream generation

## From serial input to RAM

The [slave](Verilog_code/SPI_Slave.v) selects a write or read path during the command check. The RAM then receives a 10-bit word on `RAM_IN` when `rx_valid` asserts. The upper two bits select the operation. The lower eight carry an address or data.

| RAM command | Example payload | Effect in the 256 × 8 memory |
| --- | --- | --- |
| 00 | 0x12 | Select write address 0x12 |
| 01 | 0xA5 | Store 0xA5 at the selected address |
| 10 | 0x12 | Select read address 0x12 |
| 11 | Ignored | Return the stored byte and assert tx_valid |

This example describes the parallel RAM interface. The serial transaction also includes a command-selection bit. The expected readback is 0xA5.

## Directed simulation

From the [Simulation](Simulation/) directory, enter `do run.do` in QuestaSim. Inspect the write address, stored data, read address and MISO response in the waveform. The bench prints `Test Done` when the stimulus ends. It does not automatically compare the returned byte. The bench also requests `mem.dat` before clearing all 256 entries to zero. If the file is missing, remove that redundant load in a local copy or supply the file.

## FSM timing comparison

The [project report](SPI%20Slave%20with%20Single%20Port%20RAM_project2.pdf) shows these Vivado results on page 21.

| Encoding | Worst setup slack | Worst hold slack | Setup / hold failing endpoints |
| --- | ---: | ---: | ---: |
| Gray | +6.968 ns | +0.142 ns | 0 / 0 |
| One-hot | +6.968 ns | +0.149 ns | 0 / 0 |

Both runs show the same setup slack at the displayed precision. One-hot has 0.007 ns more hold margin. These two screenshots do not establish a maximum-frequency winner or show a labeled sequential result. The [RTL directory](Verilog_code/) requests one-hot encoding. The simulation copy omits that synthesis attribute.

## Related SystemVerilog and UVM work

[Open the verification repository](https://github.com/AhmedNour26/spi-readback-verification) for separate slave, RAM and integrated environments, a scoreboard and archived coverage. That project uses its own `SPI_Wrapper` and registered MISO. Here, `SPI_SLAVE_WITH_SINGLE_PORT_RAM` uses a combinational MISO assignment. The archived UVM results apply only to the verification repository's implementation.
