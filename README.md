# Dual PicoBlaze-6 PRESENT-80 Encryption System

## Overview

This project implements a cryptographic system using two **PicoBlaze-6** (kcpsm6) microcontroller cores communicating with each other to encrypt plaintext using the **PRESENT-80** block cipher algorithm. The system demonstrates inter-processor communication, memory management, and cryptographic processing on FPGA hardware.

## Project Architecture

### System Components

```
┌─────────────────────────────────────────────────────┐
│         Top-Level: two_picos_mem_comm               │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ┌──────────────┐              ┌──────────────┐   │
│  │  PicoBlaze-6 │              │  PicoBlaze-6 │   │
│  │     (Pico1)  │              │     (Pico2)  │   │
│  └──────┬───────┘              └───────┬──────┘   │
│         │                              │           │
│    ┌────▼─────┐               ┌───────▼────┐     │
│    │  BRAM1   │               │   BRAM2    │     │
│    │(Pico1    │               │ (Pico2     │     │
│    │ Instr)   │               │  Instr)    │     │
│    └──────────┘               └────────────┘     │
│                                                     │
│    ┌───────────┐  Comm Buffer  ┌───────────┐     │
│    │  MEM1     ├─────────────┬─┤  MEM2     │     │
│    │(PlainText)│             │ │   (Key)   │     │
│    └───────────┘             │ └───────────┘     │
│                              │                     │
│                   ┌──────────▼────────────┐       │
│                   │   PRESENT-80 Core     │       │
│                   │  (Encryption Engine)  │       │
│                   └──────────┬─────────────┘      │
│                              │                     │
│                         ┌────▼────────┐           │
│                         │   MEM3      │           │
│                         │(CipherText) │           │
│                         └─────────────┘           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### Key Features

- **Dual PicoBlaze-6 Cores**: Two independent microcontroller instances for parallel processing
- **PRESENT-80 Encryption**: Lightweight block cipher implementation (64-bit data, 80-bit key)
- **Inter-Core Communication**: Shared memory buffer for data exchange between processors
- **Distributed Memory**: 
  - MEM1: 8 bytes (plaintext input)
  - MEM2: 10 bytes (encryption key)
  - MEM3: 8 bytes (ciphertext output)

## File Structure

```
final_project/
├── top_two_picos_mem_comm.v    # Main system integration module
├── present80_core.v            # PRESENT-80 encryption algorithm
├── sim_tb.v                    # Simulation test bench
├── pico1.psm                   # Pico1 firmware (plaintext provider)
├── pico2.psm                   # Pico2 firmware (encryption coordinator)
├── BRAM1.vhd                   # Instruction ROM for Pico1
├── BRAM2.vhd                   # Instruction ROM for Pico2
└── present80_core.v            # PRESENT-80 crypto core

test_case/                      # Test case variants
└── [Same files as final_project for testing]

project report and presentation/
├── Report.pdf                  # Detailed project documentation
└── Presentation.pdf            # Project presentation slides
```

## How It Works

### Workflow

1. **Pico1 (Plaintext Provider)**:
   - Reads plaintext bytes from MEM1 (8 bytes total)
   - Waits for communication buffer to be available
   - Writes each plaintext byte to the shared communication buffer
   - Signals Pico2 when transmission is complete

2. **Pico2 (Encryption Coordinator)**:
   - Loads 10-byte encryption key from MEM2 into crypto core
   - Waits for plaintext data in communication buffer
   - Reads each plaintext byte and loads into crypto core
   - Triggers PRESENT-80 encryption algorithm
   - Waits for encryption to complete
   - Stores 8-byte ciphertext into MEM3

3. **PRESENT-80 Core**:
   - Implements the PRESENT lightweight block cipher
   - Performs 31 rounds of encryption
   - Uses S-box substitution and bit permutation layers
   - Returns ciphertext output

### Communication Protocol

- **Comm Buffer**: 1-byte FIFO with full/empty status signals
- **Status Port (0x12)**: 
  - Bit 0: `full` flag
  - Bit 1: `empty` flag

## Technical Specifications

### PRESENT-80 Algorithm Details

| Parameter | Value |
|-----------|-------|
| Block Size | 64 bits |
| Key Size | 80 bits |
| Rounds | 31 |
| S-box | 4-bit substitution |
| Permutation | Bit permutation layer |

### System Clock

- **Clock Frequency**: 100 MHz
- **Clock Period**: 10 ns

### Memory Allocations

| Memory | Size | Purpose | Ownership |
|--------|------|---------|-----------|
| MEM1 | 8 bytes | Plaintext input | Pico1 |
| MEM2 | 10 bytes | Encryption key | Pico2 |
| MEM3 | 8 bytes | Ciphertext output | Pico2 |
| COMM | 1 byte | Inter-processor data | Both |

## Firmware Programs

### pico1.psm

Provider microcontroller that reads plaintext and transmits via communication buffer:

```asm
start:
    LOAD s0, 00              ; i = 0
loop:
    WRPRT s0, 00             ; Set MEM1_ADDR = i
    RDPRT s1, 01             ; Read MEM1_DOUT
    [ Wait for buffer ] 
    WRPRT s1, 10             ; Write to COMM_DIN
    ADD s0, 01
    COMP s0, 08              ; Loop 8 times
    JUMP NZ, loop
```

### pico2.psm

Encryption coordinator that manages the crypto operation:

```asm
start2:
    ; Load key from MEM2 -> CRYPTO_KEY
    ; Load plaintext from COMM -> CRYPTO_PT
    ; Start PRESENT-80 encryption
    ; Poll for done signal
    ; Store ciphertext to MEM3
    ; Repeat or idle
```

## Ports and I/O

### PicoBlaze Port Map

#### Pico1 Ports:
- **Port 00**: MEM1_ADDR - Plaintext memory address
- **Port 01**: MEM1_DOUT - Plaintext memory data output
- **Port 10**: COMM_DIN - Communication buffer input
- **Port 12**: COMM_STAT - Communication buffer status

#### Pico2 Ports:
- **Port 20**: MEM2_ADDR - Key memory address
- **Port 21**: MEM2_DOUT - Key memory data output
- **Port 30**: MEM3_ADDR - Ciphertext memory address
- **Port 31**: MEM3_DIN - Ciphertext memory data input
- **Port 32**: MEM3_WE - Ciphertext memory write enable
- **Port 40**: CRYPTO_CTRL - Encryption control (bit 0 = start)
- **Port 41**: CRYPTO_IDX - Encryption data index
- **Port 42**: CRYPTO_KEY - Encryption key input
- **Port 43**: CRYPTO_PT - Encryption plaintext input
- **Port 44**: CRYPTO_CT - Encryption ciphertext output
- **Port 45**: CRYPTO_STAT - Encryption status (bit 1 = done)

## Simulation

### Running the Test Bench

```bash
# Compile and simulate using your preferred Verilog simulator
# (ModelSim, Vivado, VVP, etc.)

iverilog -o sim_tb sim_tb.v present80_core.v top_two_picos_mem_comm.v
vvp sim_tb
```

### Test Bench Details

The `sim_tb.v` file provides:
- 100 MHz clock generation
- System reset sequence
- 200 μs simulation duration for full encryption cycle

## Design Highlights

1. **Modular Architecture**: Separate instruction memories for each processor
2. **Data Isolation**: Each processor has access to specific memory regions
3. **Synchronization**: Hardware communication buffer ensures data integrity
4. **Low Latency**: Direct inter-processor communication without external buses
5. **Scalability**: Can be extended to support multiple encryption keys/data blocks

## Requirements

- **FPGA Toolchain**: Xilinx ISE/Vivado or compatible
- **Simulation Tool**: ModelSim, VVP, or Vivado Simulator
- **HDL Knowledge**: Verilog, PicoBlaze assembly
- **Cryptography Knowledge**: Understanding of PRESENT algorithm (optional)

## Usage

1. Synthesize the design targeting your FPGA
2. Load `BRAM1.vhd` and `BRAM2.vhd` for Pico1 and Pico2 instruction memories
3. Initialize MEM1 with plaintext data
4. Initialize MEM2 with 80-bit encryption key
5. Reset the system and monitor MEM3 for ciphertext output

## Future Enhancements

- Support for multiple ciphertexts per key
- Hardware acceleration for key scheduling
- Extended key formats (128-bit, 256-bit)
- Decryption support (reverse PRESENT-80)
- Performance optimization and pipelining

## References

- **PRESENT Cipher**: lightweight block cipher designed for resource-constrained environments
- **PicoBlaze-6**: Embedded processor core for Xilinx FPGAs
- **FPGA Encryption**: Hardware-based cryptographic implementations

## Authors & Contributors

This project is part of an embedded systems lecture demonstrating:
- Microcontroller integration
- Hardware-software co-design
- Cryptographic implementations on FPGA
- Parallel processing and inter-core communication

## License

[Specify your license here - MIT, Apache 2.0, GPL, etc.]

## Notes

- Ensure proper clock domain crossing if integrating additional modules
- Verify timing constraints for target FPGA platform
- Test with various plaintext/key combinations to validate encryption
- Monitor resource utilization (LUTs, BRAMs, DSPs)

---

**Project Status**: Complete
**Last Updated**: February 2026
