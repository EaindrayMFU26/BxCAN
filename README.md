# bxCAN loopback test mode (polling)

The first CAN exercise: send one frame in loopback mode and read it back by polling, with no interrupts.
No transceiver or second board is needed.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| CAN | CAN1, loopback mode, 1 Mbit/s as set in `main.c` (prescaler 3, 1 + 11 + 2 time quanta) |
| Pins | PB8 CAN1_RX, PB9 CAN1_TX |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

1. `CAN1_FilterConfig()` sets filter bank 0 to accept every ID into FIFO 0, then CAN1 starts.
2. `CAN1_Tx()` sends standard ID 0x45D with 8 data bytes, the first 8 of `"R0M Dynamics"`, and waits until the
   mailbox has sent it.
3. `CAN1_Rx()` polls until FIFO 0 holds a frame, then reads it into `rec_msg`.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Build and debug. Put a breakpoint at the end of `CAN1_Rx()` and check `RxHeader` and `rec_msg`.
