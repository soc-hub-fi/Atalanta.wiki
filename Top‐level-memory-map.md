As defined in [src/ip/rt_pkg.sv](https://github.com/soc-hub-fi/Atalanta/blob/main/src/ip/rt_pkg.sv). Range is base-inclusive & top-exclusive.

Top-level maps:

| Base        | Top         | Name   | Description |
| :-:         | :-:         | :-:    | :-    |
| 0x0000_0000 | 0x0000_1000 | `Dbg`  | Debug module memory |
| 0x0000_1000 | 0x0000_5000 | `Imem` | Instruction memory (scratchpad) |
| 0x0000_5000 | 0x0000_9000 | `Dmem` | Data memory (scratchpad) |
| 0x0000_9000 | 0x0000_9300 | `Rom`  | BootROM |
| 0x0001_0000 | 0x0001_0080 | `DMA`  | DMA configuration base address |
| 0x0002_0000 | 0x0003_0000 | `Sram` | SRAM memory bank(s) |
| 0x0003_0000 | 0x0007_0000 | `Apb`  | Peripheral bus |
| 0xFFFF_0000 | 0x1_0000_0000 | `Axi`  | SoC-facing memory interface |

APB maps:

| Base        | Top         | Name     | Description |
| :-:         | :-:         | :-:      | :-    |
| 0x0003_0000 | 0x0003_0070 | `Gpio`   | [GPIO](https://github.com/pulp-platform/apb_gpio/), [memory map](https://github.com/pulp-platform/apb_gpio/blob/master/docs/APB_GPIO_reference.xlsx) |
| 0x0003_0100 | 0x0003_0200 | `Uart`   | [UART](https://github.com/pulp-platform/apb_uart/)  |
| 0x0003_0200 | 0x0003_0210 | `MTimer` | Timer, RTL source [#1](https://github.com/soc-hub-fi/Atalanta/blob/main/src/ip/timer_core.sv), [#2](https://github.com/soc-hub-fi/Atalanta/blob/main/src/ip/apb_mtimer.sv) |
| 0x0003_0300 | 0x0003_0400 | `ApbTimer` | A.k.a., Timer Group |
| 0x0003_0400 | 0x0003_0500 | `Spi`    | SPI, [RTL source](https://github.com/soc-hub-fi/Atalanta/blob/main/src/ip/apb_spi_master/spi_master_apb_if.sv) |
| 0x0003_0500 | 0x0003_0600 | `CfgRegs`| System configuration registers |
| 0x0005_0000 | 0x0006_0000 | `Clic`   | [CLIC](https://github.com/pulp-platform/clic/)  |

CfgRegs map:

| Offset | Bit pos. | Name  | Description |
| :-:    | :-:      | :-:   | :-          |
| 0x0    | [3:0]    | `div` | Peripherals clock divider, default 1 (undivided) | 
