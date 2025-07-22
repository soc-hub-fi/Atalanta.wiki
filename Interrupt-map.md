| Nr    | Name              | Description |
| :-:   | :-:               | :- |
| 3     | `MachineSoft`     | M-mode software interrupt |
| 7     | `MachineTimer`    | M-mode timer interrupt |
| 11    | `MachineExternal` | M-mode external interrupt |
| 17    | `UartIrq`         | UART interrupt (Non-standard, overrides S-mode software interrupt mapping.) |
| 18    | `GpioIrq`         | Single IRQ bit from `apb_gpio` module |
| 19    | `SpiRxTxIrq`      ||
| 20    | `SpiEotIrq`       ||
| 21-28 | `TimerGroupIrqs`  | 2 lines per timer in group, current group size 4. |
| 29    | `TQFullIrq        | Timer queue interrupt on ~full -> full transition. |
| 30    | `TQNotFullIrq     | Timer queue interrupt on full -> ~full transition. |
| 31    | `NMI`             | Non-maskable interrupt, carried over from standard Ibex |
| 32-48 | `DMAIrq`          | 16 interrupt lines reserved for system DMAs, dependent on NumDMAs |
