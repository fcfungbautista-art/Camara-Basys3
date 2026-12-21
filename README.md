# Basys 3 OV7670 Live Camera-to-VGA

A real-time digital camera pipeline implemented in Verilog on a **Digilent Basys 3 FPGA**. The system configures an **OV7670** camera module over I2C/SCCB, captures live 320×240 RGB565 video into Dual-Port Block RAM, and displays it full-screen (2× upscaled) on a 640×480 @ 60Hz VGA monitor.

## Features
* **Real-Time Video Capture:** Captures 320×240 RGB565 frames at ~30 FPS over an 8-bit parallel bus with row-aligned `HREF`/`VSYNC` tracking.
* **Custom SCCB/I2C Controller:** Automatically initializes OV7670 registers on startup (with manual resend via `BTNC`).
* **Clock-Domain Crossing:** Dual-Port BRAM (`frame_buffer`) safely bridges the camera's `PCLK` write domain and the 25 MHz VGA read domain.
* **Full-Screen VGA Output:** Upscales the 320×240 frame buffer to 640×480 @ 60Hz and outputs 12-bit RGB444 color.

## Hardware
* Digilent Basys 3 FPGA (Xilinx Artix-7)
* OV7670 Camera Module (wired to PMOD headers **JB** and **JC**)
* VGA Monitor (640×480 @ 60Hz)

## Controls

| Input / Output | Function |
| :--- | :--- |
| **`BTNC`** | Resend OV7670 I2C register configuration |
| **`LD0`** | Status LED (lights up when camera I2C setup finishes) |

## Architecture
```text
[clock_divider] ──► XCLK (Camera) & 25 MHz (VGA / I2C)

[ov7670_registers] ──► [ov7670_controller] ──► [i2c_sender] ──► OV7670 Setup (SIOC/SIOD)

OV7670 (PCLK, HREF, VSYNC, D[7:0])
   │
   ▼
[ov7670_capture] ──► [frame_buffer (Dual-Port BRAM)] ◄── [vga_controller] ──► VGA Monitor
