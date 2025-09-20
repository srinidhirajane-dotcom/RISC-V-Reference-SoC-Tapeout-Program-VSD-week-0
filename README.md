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
- 
**YOSYS**
<img width="849" height="596" alt="yosys" src="https://github.com/user-attachments/assets/7c87a95f-774f-4c98-b017-c6a4eef74cfc" />





**IVERILOG**
  <img width="845" height="687" alt="iverilog" src="https://github.com/user-attachments/assets/56334dfa-c42d-4667-ac67-732122462a9e" />



  

  
**GTKWAVE**
  <img width="469" height="97" alt="gtkwave" src="https://github.com/user-attachments/assets/055aba8a-20ff-4673-8226-9c5b1de3234b" />



  

  
**MAGIC**
<img width="754" height="391" alt="magic" src="https://github.com/user-attachments/assets/3de92576-f8b7-43c6-8edd-45bfb92888b8" />


  
