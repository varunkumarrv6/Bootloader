# STM32H755 bootloader (ELE304 Lab 4)

A CM7 bootloader at `0x08000000` on a NUCLEO-H755ZI-Q. It prints the chip's 96-bit unique ID over USART3, checks the application's vector table, cleans up and jumps to the application at `0x08020400`.

Status: Completed with the debugger attached. A cold reset without the debugger has not been tested.

<p align="center">
  <img src="docs/images/board_leds_after_jump.jpg" width="560" alt="NUCLEO-H755ZI-Q with LEDs lit after the bootloader jumped to the application">
  <br><sub>Application running after the jump. Demo video: <a href="docs/media/lab4_demo_full.mp4">docs/media/lab4_demo_full.mp4</a> (board shown from about 1:05).</sub>
</p>

## Flash map

| Region | Start | Content |
|---|---|---|
| Bootloader (CM7) | `0x08000000` | 128 KB region, image about 21 KB |
| Application CM7 | `0x08020400` | My Lab 1 project, relocated |
| Application CM4 | `0x08100000` | Unchanged, flash bank 2 |

## Relocating the application

- CM7 linker script: `FLASH ORIGIN = 0x08020400, LENGTH = 895K` (1024K minus the 129K before it, so the app cannot run into bank 2).
- `system_stm32h7xx_dualcore_boot_cm4_cm7.c`: `VECT_TAB_OFFSET = 0x00020400`. Without this, `SystemInit` writes the old `VTOR` and the app hard-faults at its first interrupt.
- Checked in the `.map` file and in memory: SP `0x24080000`, reset handler `0x08021481` at `0x08020400`. CM4 `.isr_vector` still at `0x08100000`.

## Bootloader

`bootloader_lab4/CM7/Core/Src/main.c`

1. USART3 (PD8/PD9, 115200 8N1, polling) through the ST-LINK virtual COM port. `print()` wraps `HAL_UART_Transmit`.
2. Reads the UID from `0x1FF1E800`, `+0x04`, `+0x08` and prints it in hex.
3. Checks the app's first two words: SP inside AXI SRAM (`0x24000000`–`0x24080000`), reset handler between `0x08020400` and `0x08100000`, Thumb bit set.
4. Cleanup: `__disable_irq()`, `HAL_UART_DeInit`, SysTick stopped, all NVIC enable and pending bits cleared, `VTOR = 0x08020400`, `__enable_irq()`.
5. Jump: `msr msp, sp` then `bx reset`.
6. The generated CM4 wake-up block is disabled (`#if 0`), so the application's own start-up code wakes the CM4.

```
Reset -> CM7 runs bootloader, CM4 waits in STOP
      -> print banner + UID -> app valid?
           no  -> "No valid application", stay in bootloader
           yes -> cleanup, VTOR, jump -> app SystemInit -> app wakes CM4 -> LEDs toggle
```

## Result

```
UID: 0051002C-32335104-32383537
APP SP=24080000 RESET=08021481 valid
Jumping to application
```

The application runs after the jump and both cores toggle their LEDs. `.isr_vector` is at `0x08000000` in the bootloader map (`docs/bootloader_CM7.map`) and at `0x08020400` in the app map.

Not yet tested: a cold reset with no debugger attached. The LED blink proves the jump; it proves interrupts only if the blink uses `HAL_Delay`.

## Problems and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `Error_Handler()` at `main.c:188` before the jump | I disabled only `HAL_HSEM_FastTake`; the release and the wait for the CM4 were still active, so the CM7 timed out waiting for a CM4 that was never woken | Disable the whole HSEM wake-up block, from `__HAL_RCC_HSEM_CLK_ENABLE` to its `#endif` |
| Same timeout during debug | A CM4 debug session halted at `main()` never enters STOP | Resume the CM4 first |
| Output stops after "Jumping to application" | Call stack showed a HardFault inside `SCB_DisableDCache()` in the cleanup, before the jump | Removed the cache-disable calls; the app sets up its own caches. For the reason of a fault, read `CFSR` (`0xE000ED28`) and `HFSR` (`0xE000ED2C`) |
| Nothing printed after the jump | Not a bug: the app owns the CPU and USART3 was de-initialised | Halt and read the PC: `0x0802xxxx` = app running, `0x0800xxxx` = still in the bootloader |
| CM4 app overwritten | Debugging the bootloader also flashed CubeMX's empty CM4 stub to `0x08100000` | Debug configuration for the CM7 only, re-flash the CM4 app |
| No integrated CubeMX in CubeIDE 2.x | Removed from the IDE | Generated the project in standalone CubeMX and imported it |

## Build and run

1. Build `bootloader_lab4/CM7` and the relocated Lab 1 application (CM7 + CM4, not in this repo).
2. Flash the bootloader at `0x08000000`, the CM7 app at `0x08020400` and the CM4 app at `0x08100000`.
3. Open a terminal at 115200 8N1 on the ST-LINK COM port and press reset.

## Repository

- `bootloader_lab4/`: CubeIDE project (CM7 = bootloader, CM4 = CubeMX stub)
- `docs/bootloader_CM7.map`: bootloader linker map
- `docs/images/`, `docs/media/`: lecture figures, board photo, LED clip, demo video

## Credits

- Figures in `docs/images/` from slides 3–7 and the Lab 4 task sheet belong to the ELE304 course at the University of Agder, which uses material from ST's STM32 security MOOC. They are included as reference only and will be removed if the rights holders ask.
- `bootloader_lab4/Drivers/` and the generated start-up and system files are STMicroelectronics code (STM32CubeH7 HAL, CMSIS) under their original licences.
- The bootloader code, the linker and `VTOR` changes and the cleanup sequence are my work.
