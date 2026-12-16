# 15 - Reading the EverDrive PRO's SD card from a 32X game (console, 16 Dec 2026)

**The question** (the owner, 16 Dec 2026): could a game keep everything it needs in an archive on the SD card and fetch
it while it runs - no Sega CD, no 14 MB limit? `manuals/MegaEverDrivePro_SDCARD.md` §4.4 listed what had to be
measured first. The probe `edsd/` answered it on the console in four runs (5D16-5D19): Genesis + 32X + Mega EverDrive
PRO, its stock core (no `mega-pro.rbf`), no disc. Its screen meanings and every run's photograph-level detail:
[edsd/README.md](../edsd/README.md). The facts are also in `manuals/MegaEverDrivePro_SDCARD.md` §1.1.

## 1. How a program reaches the card

The card belongs to the EverDrive's ARM MCU. The 68000 talks to it through krikzz's registers at `0xA130D0`
(`mega-ed-pub/edio/everdrive.c`): FIFODATA `+1` (bytes both ways), FIFOSTAT `+2`, SYSSTAT `+4` (`0x55Ax`, a strobe in
bit 3 that toggles each read, MCU busy in bit 1), TIMER `+6` (1 ms). A command is `'+' ~'+' cmd ~cmd`, its arguments
big-endian, then `CMD_STATUS` (0x10) for the result. Two ways to get a file's bytes:

| Way | Command | What happens |
|---|---|---|
| **bulk** | `CMD_F_FRD_MEM` 0xCB (FCI address, length) | the MCU writes the file straight into the cart's PSRAM; the 68000 writes SYSSTAT = 2 and a 0 byte, then waits **in work RAM** until SYSSTAT reads `55A8` then `55A0` with bit 1 clear (krikzz's `ed_halt_app`) |
| **FIFO** | `CMD_F_FRD` 0xCA (length <= 512 recommended) | a result byte, then the bytes through FIFODATA into the 68000's RAM; the PSRAM stays the program's |

Open with `CMD_F_FOPN` 0xC9 (mode 1 = read, then the path as a u16 length + bytes), seek with `CMD_F_FPTR` 0xCF.
`edsd/src-md/edio.c` is a working client with a time limit on every wait.

## 2. What the console measured

| | Console, 16 Dec 2026 |
|---|---|
| The registers, **RV = 1** | answer: SYSSTAT `55A0` / `55A8` alternating, FIFOSTAT `C000` (both FIFOs empty), TIMER 200 ms in 12 vblanks (exact at 60 Hz) |
| The registers, **RV = 0** | **do not** answer: open-bus values (`3410 3250 3050 3239`), the timer still. Every register access needs RV = 1, reads as well as writes, so all MCU code runs from 68000 work RAM with interrupts off |
| The MCU | answers every command. `CMD_STATUS` = `A5xx`, and **xx is the result of the previous command** - at the start, `05` from the menu's last one, which is not an error of the program's. `DIR_LD "/"` 0 (the card is mounted) |
| `CMD_ROM_PATH` 0x31 | **no reply** on this firmware (krikzz: v24+). Keep the archive in a fixed folder (`/EDSD/` worked) |
| **bulk, card -> PSRAM** | **2 MB in 404 ms, ~5,000 KB/s** (four 512 KB commands); one **32 KB copy 7 ms**, **128 KB 26 ms**: under ~1 ms per command. FCI address = bank x 0x80000; `W` off is fine (the MCU's writes are not gated by it); the data right for the 68000 and both SH2s |
| **FIFO, card -> 68000 RAM** | **157 KB/s** (256 KB in 1,626 ms, 512 B a command, RV = 1 only inside each block); the data right |
| **SH2 cart reads during a bulk copy** | **all wrong** (43,904 of 43,904; `D0D0` seen), **even with RV = 0**; the copy is not harmed. The same reads with no copy running: 0 wrong of 43,008 |

## 3. The rules for a game

1. MCU code (every register access) runs from 68000 work RAM, RV = 1, interrupts off; `move.b #0,0xA15107` to clear RV,
   never gcc's `clr.b` (it reads first).
2. While RV = 1, both SH2s stay off the cart (their reads are garbage: `[edsave3]`, Super Hang-On FX docs/13) - SH2 code
   for those moments in SDRAM, interrupts masked or their handlers in SDRAM.
3. **While a bulk copy runs, both SH2s stay off the cart too**, whatever RV is. That is the cost of the bulk way.
4. Read the status's high byte for "the MCU is there" (`A5`), the low byte only right after a command of the program's.
5. A fixed folder for the files; don't rely on `CMD_ROM_PATH`.
6. Never wait for ever: the MCU can be absent (another cart, an emulator).

## 4. What it gives a game

**Between stages (bulk):** a 1.5 MB stage ~0.3 s; all 14 MB ~2.8 s - against 40-140 KB/s from the Sega CD, 35-125
times faster, and the CD drive is not needed at all (MD+ plays the music, docs/14).

**During play (bulk in a frame's window):** a 32 KB copy is 7 ms of a 16.7 ms frame. A game whose SH2s run from SDRAM
for that part of the frame can take ~32-64 KB a frame (~2 MB/s) without stopping.

**During play (FIFO), the cart free for the SH2s all the time:** 157 KB/s = ~2.6 KB a frame at 60 fps:

| Data | Size | 2.6 KB a frame |
|---|---|---|
| 8-bit mono effects at 22 kHz | ~0.4 KB a frame | yes |
| map / scroll data, text, scripts, saves | small | yes |
| Genesis tiles (8x8, 4 bpp, 32 B) | ~80 tiles a frame | yes, streamed |
| a 32x32 sprite frame, 8 bpp | 1 KB | 2-3 a frame |
| a 128x128 boss frame, 8 bpp | 16 KB | ~6 frames each (0.1 s) |
| a full 32X screen, 320x224, 8 bpp | 70 KB | ~27 frames (~0.45 s) |
| uncompressed video | 70 KB a frame | no |
| CD-quality audio (16-bit stereo 44.1 kHz) | 176 KB/s | no (MD+ does music) |

## 5. Not measured yet

- A copy *into* the card (`CMD_F_FWR` / `CMD_F_FWR_MEM`): saves larger than bank 31's 256 KB. Nothing was written to
  the card in these runs.
- Under a game's own cart core (`mega-pro.rbf`): the probe ran on the stock core. A custom core keeps krikzz's
  `base_io` only if built from his tree; Super Hang-On FX's kit 7 got no MCU answer (its 68000 writes lost bytes then).
- A cart core that shares the PSRAM between the MCU and the SH2s (krikzz's MegaColor player does this): the way to
  copy while the SH2s keep reading the cart.
- The X-series carts (X7, X3): no published game-side interface; the Pro's `0xA130D0` block is something else on the X7.
