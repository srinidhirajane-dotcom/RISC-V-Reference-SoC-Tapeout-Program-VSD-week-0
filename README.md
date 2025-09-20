# RISC-V-Reference-SoC-Tapeout-Program-VSD-week-0
Week 0 assignment
## Summary: Digital VLSI SoC Design and Planning

- **Testbench**: DUT is subjected to stimuli and test cases, then outputs are compared against expected results.  
- **RTL Coding**: Hardware is described in Verilog; must be synthesisable (convertible to gates, FFs, latches).  
- **Peripherals**: Implemented using synthesisable macros; analog IPs (e.g., ADCs) are non-synthesisable and later replaced by MOSFETs.  
- **SoC Integration**: Includes GPIOs and other peripherals.  
- **Layout (GDSII)**: Standard binary format for IC layout, used to exchange/store geometric design data.  
- **Checks & Tape-Out**: Connectivity checks performed before finalizing (“tape-out”) and sending the GDSII file to the foundry for manufacturing.  
- **Key Principle**: Functionality must remain consistent at every stage (00 = 01 = 02 = 03 = 04).
