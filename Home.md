

# Introduction 

This wiki is intended to host the risc-v core for educational purpose. The whole project is under GNU license and anyone can copy, modify or distribute it, currently the project is at version **0.0.1** and a new realease is under development. The purpose of this core is for students to understand how a set of instructions defines the microarchitecture inside the core and close the knowledge gap by understanding the relationship between hardware and software. A simple compiler for the rv32i instruction set was also implemented and a testbench is provided in SystemVerilog for loading the binary images and testing programs using ModelSim software.

# Folder Structure
```text
risc-v-core/
├── assembler
│   ├── bin
│   │   └── asm
│   ├── etc
│   │   └── test.asm
│   ├── include
│   │   ├── bst.h
│   │   ├── list.h
│   │   ├── struct.h
│   │   └── utils.h
│   ├── makefile
│   ├── obj
│   │   ├── bst.o
│   │   ├── list.o
│   │   └── main.o
│   └── src
│       ├── bst.c
│       ├── list.c
│       └── main.c
├── LICENSE.md
├── README.md
├── rtl
│   ├── ACU.v
│   ├── ADDER.v
│   ├── ALU.v
│   ├── AXI_RAM.v
│   ├── BRU.v
│   ├── CORE.v
│   ├── DATAMEM.sv
│   ├── DEMUX_1_32.v
│   ├── IDU.v
│   ├── IMM_GEN.v
│   ├── IMRD.v
│   ├── INS_MEM.sv
│   ├── JCU.v
│   ├── LSU.v
│   ├── MCU.v
│   ├── MUX_2_1.v
│   ├── MUX_32_1.v
│   ├── MUX_4_1.v
│   ├── REG_FILE.v
│   ├── REG_NEG.v
│   ├── REG_POS.v
│   └── REG.v.bak
├── simulation
│   ├── CORE.do
│   ├── ...
│   └── work
│       ├── ...
│       └── _vmake
├── synthesis
│   ├── CORE-RISC-V.qpf
│   ├── CORE-RISC-V.qsf
│   ├── ...
│   ├── db
│   │   ├── ...
│   │   └── prev_cmp_CORE-RISC-V.qmsg
│   ├── incremental_db
│   │   ├── compiled_partitions
│   │   │   ├── ...
│   │   │   └── CORE-RISC-V.rrs.cdb
│   │   └── README
│   └── output_files
│       ├── ...
│       └── CORE-RISC-V.map.summary
├── testbench
│   ├── AXI_RAM_tb.v
│   ├── CORE_tb.sv
│   ├── ENPC_tb.v
│   └── WSIGNAL_tb.v
└── testcases
    └── fibonacci.asm
```


# Core V0.0.1

## Datapath

## Main Control Unit (MCU)
## Arithmetic Logic Unit (ALU)
## Alu Control Unit (ACU)
## Register File