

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
│   └── REG_POS.v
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

There are 6 folders in which the whole project is divided:
* assembler: This folder contains the assembler source code for the rv32i instruction set, certain data structures such as linked lists and binary search trees are implemented from scratch. Try to figure out from the source code how the compiler works, Good luck!.

* rtl: The folder contains the register-transfer level description of all the modules of the core in Verilog HDL, the main module is **CORE.V** and it contains the Verilog module instantiation of the rest of the core components such as ALU, Register File etc.

* Simulation: This folder contain the ModelSim project for simulations, the file **CORE.do** define a series of commands that will run automatically when it is executed in the ModelSim console, These commands set and configure for you various signals in the Modelsim Wave Window.

* synthesis: This folder contain the quartus project for future synthesis in a FPGA of the core, the core can currently be synthesized by adapting an avalon memory-mapped master interface to read the data and instruction memories and thus be used as an IP component within an Avalon system. However, since this is an early release this work is up to you.

* testbench: This folder contain the testbench file **CORE_tb.sv** for the core simulation in ModelSim, this file must be modified replacing the executable path parameter with the binary image path of your compiled assembly code.

* testcases: This folder is intended to hold various example programs for the core in assembly language.


# Black Box
![black_box_core](https://user-images.githubusercontent.com/47645091/184933825-845e116c-ef8f-4151-b277-a81dd5d84f77.png)
> Black box diagram Core v0.0.1 

The black box diagram shows that the core has 6 inputs signals: _Clk_ for clock signal, _Reset_ which is an active low signal and is used to reset the core internal logic, _Instruction Memory Read Data,_ _Instruction Memory Valid Input_, _Data Memory Read Data_, _Data Memory Valid Input_ and _Data Memory Ready Input_. And 7 outputs signals: _Instruction Memory Ready Output_, _Instruction Memory Adress_, _Data Memory Ready Output_, _Data Memory Valid Output_, _Data Memory Byteenable_, _Data Memory Adress_, _Data Memory Writedata_. The core communicates with data and instruction memory using a simple valid/ready handshake, which is a common protocol for one componnent to transmit data to another componnent using the same clock signal. 

<p align="center">
<img src= "https://user-images.githubusercontent.com/47645091/184934138-c607bc2e-bff0-4950-a95d-61bd272479fb.png">
</p>



During the valid/ready handshake, for a transfer data to happen, the two components need to "shake hands", i.e., the Transmitter needs to have "valid" data, and the Receiver needs to be "ready" to receive the data. Therefore, if the core wants to read an instruction from the instruction memory,  it asserts the signal _Instruction Memory Ready Output_ indicating to the instruction memory that it is ready to receive the data, this signal permanent asserted until instruction memory is able to process the request and asserts the signal _Instruction Memory Valid Input_ which tells the core that instruction memory has a valid data and it was transferred. A similar process occurs if the core want to read data from the data memory. On the other hand, for writing requests to the data memory the core assert the signal _Data Memory Valid Output_ wich tells the data memory that core has valid data to be written, this signals stays hight until data memory asserts the signal _Data Memory Ready Input_   indicating the core that has processed the request.

Finally, the signal _Data Memory Byteenable_ enables one or more specific byte lanes during a transfer, each bit in byteenable correspond to a byte in the signal _Data Memory Read Data_ or _Data Memory Write Data_, since these signals have an interface of 4-bytes width is only needed 4 bits for the _Data Memory Byteenable_ signal. E.g, if the core want to load a byte from the memory adress 0X00000004, then _Data Memory Byteenable_= 4'b0001 allowing only the least significant byte to be read. 

# Datapath
![datapath_core](https://user-images.githubusercontent.com/47645091/185996672-4675f68f-fc23-47e0-b74e-55421692475d.png)
> Core v0.0.1 Datapath




Core v0.0.1 has a simple datapath without pipeline, for simplicity many signals were removed from the diagram such as clk signals and reset signals. The main components of the core are the main control unit (MCU), the Register file, the immediate generation unit, the Arithmetic Logic Unit (ALU), the ALU Control Unit to tell ALU wich operation to do, Load-Store Unit for load and store operations (sw, sb, sh, lw, lb, lh..), a branch unit for all types of branch operations (beq, bne, blt ..) and a Jump Unit for jump operations (Jal, Jalr). Additioanlly, there are two register, the Program Counter (PC) for save the address of the current instruction that is being excecuted, and the Instruction Register (IR) for save the instruction itself. 


## Main Control Unit (MCU)

This module has inside  a sequential State Machine and a combinational circuit named decoder whose outputs depend on the current state of the State Machine. The state diagram of the sequential state machine is shown below


<p align="center">
<img src= "https://user-images.githubusercontent.com/47645091/184735960-cf683ace-f8cf-476e-8c2e-85b54599a49e.png">
</p>




When the core start by default the State machine is in the reset state, if the MCU_Reset signal is asserted it passes the Wait state since reset is active low, in the wait state the core attempts to read the instruction memory at the reset vector address which is by default 32'h0000_0000, this address can be configured when instantiated the core in the testbench file and is set during the reset state in the Program Counter (PC). The core remains in Wait state until instruction memory asserts the valid signal, then it goes into the fectch state. 
In the fetch state there are three possibilities, if the instruction is of Load type (Opcode = 8'b00000011), the next state should be Wait Valid, else,  if the function is of Store type (Opcode = 8'b01000011) the next state should be Wait Ready, the core remains in these states until the data memory asserts the valid signal or the ready signal respectively. Then it goes into Exec State, the State Machine jumps to this state directly if the instruction is not of Load type or Store type. In Exec State the instuction is Executed and the Program counter register (PC) is updated at the end of the clock Cycle, for Load type instructions the value loaded from data memory is written  to the Register file in the source register indicated by the the rd instruction field (instruction[11:7]) and the PC is updated, for Store type instructions only the PC registry is updated and  for other types of instructions the decoder determines what to do. After Exec State the state machine jumps directly into the Wait state and the cycle starts again.

The table shown below have the output signals of the decoder depending of the current state of the sequential State Machine and the instruction opcode. There are others signals, such as reset and set signals for Registers (IR/PC), the reset signal for Register File and ready/valid signals for data memory and instruction memory communication that are handled directly by the sequential State Machine instead of the decoder. The idea of ​​the decoder was to make the code of the state machine simpler, since when it is in the excec state, it is necessary to validate the type of instruction according to the opcode to set the value of certain signals, which would make the state machine code a bit long. Therefore, a specific unit was created for this purpose. To learn more, study the files MCU.c which actually contains the sequential state machine and IDU.c which contains the decoder.

| State | Opcode | Not_Branch_Jump_Op | RegFile_Mux_OutBUS | RegFile_Write | AluOp_OutBUS | Bru_En | Alu_Select_Immediate_Mux | Lsu_En
| -------------| ------------- | ------------- |------------- |------------- |------------- |------------- |------------- |------------- |
| State_reset State_Wait State_Fetch  | 8'bxxxxxxxx |1'b0 | 2'b00| 1'b0| 2'b00| 1'b0| 1'b0|1'b0|
| State_Wait_Valid State_Wait_Ready | 8'bxxxxxxxx |1'b0 | 2'b01| 1'b0| 2'b01| 1'b0| 1'b1|1'b1|
| State_Exec | 8'b0?10111 |1'b0 | {~Opcode[5],1'b0}| 1'b1| 2'b11| 1'b0| 1'b1|1'b0|
| State_Exec | 8'b110?111 |1'b1 | 2'b11| 1'b1| 2'b10| 1'b0| 1'b1|1'b0|
| State_Exec | 8'b1100011 |1'b0 | 2'b00| 1'b0| 2'b00| 1'b1| 1'b0|1'b0|
| State_Exec | 8'b0?00011 |1'b0 | 2'b01| ~Opcode[5]| 2'b01| 1'b0| 1'b1|1'b1|
| State_Exec | 8'b0?10011 |1'b0 | 2'b00| 1'b1| 2'b00| 1'b0|~Opcode[5]|1'b0|

> Decoder Outputs

## Alu Control Unit (ACU)

The Alu Control Unit tells the ALU what operations to perform, one of its input signals is AluOP which comes from the decoder. When AluOp is 2'b00 the instruction can be R-TYPE or ADDI, SLTI, SLTIU, XORI, ORI, ANDI, SLLI, SRLI,  and SRAI. Thus the ACU determines what operation should the ALU perform by looking at the FUNCT7,FUNCT3 or OPCODE field of the current instruction. On the other hand if AluOp is 2'b01 the instruction correspond to a Load or Store operation, therefore, the ACU tells ALU to perform and ADD operation. Finally, if AluOp is 2'b10 or 2'b11 the instruction can be a Jalr or lui operation, thus the ACU tell ALU to buffer input A or buffer input B respectively. 

| AluOp | Type | Operation | 
| -------------| ------------- | ------------- |
| 2'b00 | R-TYPE, ADDI, SLTI, SLTIU, XORI, <br/> ORI, ANDI, SLLI, SRLI, SRAI | FUNCT7/FUNCT3/OPCODE |
| 2'b01 | LOAD/STORE | ADD|
| 2'b10 |  JALR | BUFFER A | 
| 2'b11 | LUI | BUFFER B | 

## Load-Store Unit (LSU)
The main purpose of the LSU unit is to control Byteenable signal according to whether 1 byte, 2 bytes or 4 bytes are to be read or store from data memory. And to perform sign-extension for cases of load/store operations less than 4 bytes, unless the programmer does not want to extend the sign (lbu,lhu).

##  Branch Unit (BRU)
The branch unit is responsible for executing all branch operations. This module is enabled by the Decoder when a branch operation is codified and it contain the logic to determinate wheter a branch condition is satisfied to modify the current Program Counter and jump the program execution flow to adress PC + {immm,1'b0} in instruction memory.

##  Immediate Generation Unit 

Since the immediate field is not distributed in the same fixed positions for all instruction types and in most cases its value is not continuously presented from a start bit position in the instruction. The immediate generation unit is a combinational circuit that extracts the immediate from the instruction according to the instruction type.

![immediate](https://user-images.githubusercontent.com/47645091/185715037-47df4e6f-d432-446a-a98d-5a85816eb428.png)

> Instruction fields for all instruction types

As you can see, the datapath is very clear and simple, so at this point you should be able to figure out by yourself the function of the rest elements of the datapath, good luck!.

# Assembly

You can write your own programs and test them on the core. This is an example program in assembly that calculates the first 10 digits of the fibonacci sequence and stores them in the data memory  starting at address _0x00000000_. There is a special instruction at the end of the code named $stop, when our custom-made assembler reads this instruction it expands it to the instruction  addi x31 x0 -1 which stores the value -1 in register x31.  This value is used as a flag for modelsim to stop the simulation automatically, thus  it is recommended that if possible avoid using the x31 register since it is intended to store the value for stop the simulation. 

```asm
####################################
# fibonacci sequence
####################################

addi x2 x0 0		#fib(n-2)
addi x3 x0 1 		#fib(n-1)
addi x4 x0 2		# i
addi x7 x0 0x00000000	# temp variable
addi x6 x0 10		# value of n
addi x30 x0 0	        # memory adress

sw x2 0(x30)
addi x30 x30 4
sw x3 0(x30)
addi x30 x30 4


jal x0 LOOP

LOOP: 
    beq x4 x6 EXIT
    add x7 x2 x3 # n
    addi x2 x3 0
    addi x3 x7 0
    addi x4 x4 1
    sw x7 0(x30)
    addi x30 x30 4
    jal x0 LOOP
    	
EXIT: 
$stop	# stop modelsim simulation (expand to addi x31 x0 -1)
```

# Compiling The Code

There are two ways to compile code for core v0.0.1, the first one is by using the  RISC-V GNU cross-compiler and configure it to produce a bare-metal binary  for rv32i instruction set, it is important to specify when compiling that the output binary has to be bare-metal, otherwise the compiler will add extra instructions that we don't want in our final binary. The second one is using our custom-made assembler provided in the /assembler folder. This tutorial will focus on compiling the code with the second one.


The sintax to compile the code with our custom assembler is _../assembler/bin/asm  source_code_name  flags_ . There are two soported flags _-o_ to specify a name for the output binary, if not the default name will be _source_code_name.bin_ , and _-m_ to specify the assembler that generates  a plain text file that contain a representation of the output binary stored in the instruction memory. To compile the example code above that is in the /testcases folder, type in the terminal  _../assembler/bin/asm  fibonacci.asm -m_, then two output files will be generated, _fibonacci.bin_ which is the file that is loaded in the Modelsim simulation and fibonacci_mem.txt which contain a representation of the ouput binary stored in the instruction memory. The content of the file _fibonacci_mem.txt_  is shown below


```text
0x00000000:	00000113	: addi x2 x0 0
0x00000004:	00100193	: addi x3 x0 1
0x00000008:	00200213	: addi x4 x0 2
0x0000000c:	00000393	: addi x7 x0 0x00000000
0x00000010:	00a00313	: addi x6 x0 10
0x00000014:	00000f13	: addi x30 x0 0
0x00000018:	002f2023	: sw x2 0(x30)
0x0000001c:	004f0f13	: addi x30 x30 4
0x00000020:	003f2023	: sw x3 0(x30)
0x00000024:	004f0f13	: addi x30 x30 4
0x00000028:	0040006f	: jal x0 0x0000002c
0x0000002c:	02620063	: beq x4 x6 0x0000004c
0x00000030:	003103b3	: add x7 x2 x3
0x00000034:	00018113	: addi x2 x3 0
0x00000038:	00038193	: addi x3 x7 0
0x0000003c:	00120213	: addi x4 x4 1
0x00000040:	007f2023	: sw x7 0(x30)
0x00000044:	004f0f13	: addi x30 x30 4
0x00000048:	fe5ff06f	: jal x0 0x0000002c
0x0000004c:	fff00f93	: $stop 
```

# ModelSim Simulation

To do the simulation you must first open the CORE_tb.sv file that contains the simulation code and modify the PROGRAMPATH parameter with the path of your compiled binary. Then open the modelsim project located in the /simulation folder in the modelsim software and click on _simulate-> start simulation -> work-> CORE_tb_ . In the modelsim command terminal write  _do CORE.do_ to automatically run a series of commands that will set various signals in the modelsim wave window, after that you can run the simulation and you should be able to see a printed output in the command terminal  as shown below 

![vsim_command_terminal](https://user-images.githubusercontent.com/47645091/185767101-e5fa58ee-481d-4a48-82e8-87dbbaffcf5d.png)

As you can see the simulation takes 242 clock cycles. You can analyze the signal values ​​in the Wave window and add other signals by yourself. To inspect the contents of the data memory expand the signal _/CORE_tb/data_mem/Ram_Array_  and you should see the first 10 numbers of the fibonacci sequence showing that the program works correctly, you can try to optimize the assembly code to reduce the clock cycles.

![res](https://user-images.githubusercontent.com/47645091/185767417-6a60afa0-55a6-417a-94f7-00d33f39f447.png)

# Bibliography


* Patterson,D.,Hennessy,J.(2018).Computer Organization and Design the Hardware/Software
Interface Risc-V Edition. United States:Elsevier.
* Patterson, D. and Waterman, A., (2017).The RISC-V Reader: An Open Architecture Atlas. 1st ed. Strawberry Canyon LLC.
* Waterman, A. and Asanović, K., (2017). The RISC-V Instruction Set Manual Volume I: User-Level ISA. 2nd ed. [pdf] CS Division, EECS Department, University of California, Berkeley. Available at: <https://riscv.org/wp-content/uploads/2017/05/riscv-spec-v2.2.pdf>.
 