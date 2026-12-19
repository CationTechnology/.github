# About Us

**Do what you love — pursue what genuinely interests you.**

## Organizational Structure

```mermaid
flowchart TD
    Org["Cation"]

    Org --> EE["Electronics Dept"]
    Org --> SW["Software Group"]
    
    Org --> ME["Mechanical Dept"]
    Org --> QC["QC Dept"]
    Org --> RE["RE Dept"]
    Org --> GQ["Quality Assurance Group"]
    Org --> DEV["Member Development Dept"]

    GQ--> QA["Test Group"]
    GQ--> SIM["Simulation Group"]

    SW--> ALG["Algorithm Group"]

    EE --> FW["Firmware Group"]
    EE --> HW["Hardware Group"]

    HW --> FPGA["FPGA Group"]
    HW --> RF["RF Group"]

    FPGA --> CLin["CLin Special Project"]
    FPGA --> Chip["Potato Chip Plan Special Project"]
```

## Current Projects and Progress

### Algorithm Group
- [In Progress] G.722 (pending review)
- [In Progress] opus (source data being prepared)
- [In Progress] htE encryption algorithm
- [In Progress] PCA
- [In Progress] charlieplex_drv
- [Done] mp3-to-wav conversion (verified) (to be handed over to the EE Group after verification)
- [Done] soft_AES — coordinated completion of the hardware acceleration unit
- [Done] soft_SHA — coordinated completion of the hardware acceleration unit
- [Done] soft_crc — coordinated completion of the hardware acceleration unit

### Electronics Department
- [In Progress] CE2543-QUIE-microTCD-GCS
- [In Progress] CE2629-uGS
- [In Progress] SL651
- [In Progress] RTX51 OSAL platformization
- [On Hold] CE2545-OCPP

#### Hardware Group
- [Planned] Standard-interface test demo board
- [Done] STMod+ interface modularization (awaiting application evaluation and iteration)
- [Done] PMOD interface modularization (awaiting application evaluation and iteration)
- [Done] MikroBus interface modularization (awaiting application evaluation and iteration)

### FPGA Group
- [In Progress] chip subgroup
- [Planned] AES hardware acceleration unit
- [Planned] SHA hardware acceleration unit
- [Planned] crc hardware acceleration unit
- [In Progress] LinNi78051
- [In Progress] General-purpose peripherals (based on shift registers, prioritizing UART, IIC, etc.)
- [In Progress] OpenMIPS five-stage pipeline
- [In Progress] OpenFPGA
- [In Progress] vCore (auto-integration passed — pending review)
- [In Progress] OpenNandG (pending review)
- [Planned] CAEK
- [Planned] ISDEK
- [Planned] Wishbone
- [Done] Shift register (testbench testing completed)

#### CLin Special Project
- [In Progress] IAP

#### Potato Chip Plan Special Project
- [Planned] TLWB
- [Pending Integration Verification] FP16 arithmetic unit

### Software Group
- [In Progress] C2501 — cooperative-task RTOS
- [In Progress] CE2609_TickTask (pending review)
- [In Progress] CES-hal (FreeRTOS) interface adaptation [PM] (change request initiated)
- [In Progress] SC8_BSP (pending review)
- [In Progress] BK4802
- [In Progress] CVM & vCPU (pending review)

### Test Group
- [In Progress] soft_AES test program development
- [In Progress] soft_SHA unit testing
- [In Progress] soft_crc coverage testing

### Mechanical Department
- [In Progress] Airfoil simulation verification
- [In Progress] Reducer 3D-printing verification
- [In Progress] Parametric standard parts library

### QC Department
- [Phase 1 Completed] CQ2618-OpenTQF

### RE Department
CE and IDA new-member training

### Quality Assurance Group
- [In Progress] R&D quality assurance — SEI_CERT_C, CWE, C_Secure, MISRA-C 2012, ARINC653, Doxygen
- [In Progress] Production quality assurance — ISO and SOP review

### Member Development Department
- [In Progress] Internal technical training program (OpenCV [Day2]) (Rust fundamentals [Day0])
- [Planned] External joint exchange

---

## Who Uses Our Work

These companies or software products are using our open-source software:

- (To be added)

## How to Join

Please send an application email to **linxinh@qq.com**

## Donations

If you find our open-source software helpful, please scan the QR code below to buy us a coffee.

(QR code image to be added)

## Contact

- Website: https://gitee.com/CationTechnology  https://github.com/CationTechnology
- Email: linxinh@qq.com
