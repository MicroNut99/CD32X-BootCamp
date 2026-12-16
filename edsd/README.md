# edsd - can a 32X program read the Mega EverDrive PRO's SD card?

**The question** (`manuals/MegaEverDrivePro_SDCARD.md` §4.4, and the owner, 16 Dec 2026: "storing everything needed
on the SD card in another archive on the card for retrieval"). The card belongs to the EverDrive's ARM MCU; a program
reaches it through krikzz's registers at `0xA130D0` (`mega-ed-pub/edio/everdrive.c`): a byte FIFO for commands and
data, a status word with a strobe, a 1 ms timer. Two ways to get a file's bytes:

- **bulk** - `CMD_F_FRD_MEM`: the MCU writes the file straight into the cart's PSRAM at an FCI address (bank × 0x80000)
  while the 68000 waits in work RAM for SYSSTAT's strobe (krikzz's `ed_halt_app`). The MCU owns the PSRAM meanwhile.
- **FIFO** - `CMD_F_FRD`: up to 512 bytes a command through the FIFO into the 68000's RAM. The PSRAM stays free.

What was known before this probe:
- Metal Slug CD32X's USB log (its docs/15): 68000 **writes** to `0xA130D1` with RV = 1 reach the MCU on the console
  (under its own cart core).
- Super Hang-On CD32X FX V08 (its docs/13): the MCU's status never came back on the console (`NOED`) - but that core
  (kit 7) lost the low byte of 68000 writes through the 32X; the cause was never separated. With RV = 1 the SH2s'
  cart reads are garbage, so SH2 code must not run from the cart then.
- Nobody has read `FIFOSTAT` / `SYSSTAT` / `TIMER` through the 32X, used `CMD_F_FRD_MEM` from a 32X program, or
  measured a speed.

**The probe** is edpack's (`../edpack`) 68000 and SH2 frame with the stock EverDrive core (no `mega-pro.rbf`): the
68000's MCU code (`src-md/edio.c`, krikzz's protocol with a time limit on every wait) runs from work RAM with
interrupts off; while it runs, both SH2s wait in SDRAM code with interrupts off. Nothing is written to the card.

```
bash edsd/build.sh        # -> edsd/out/EDSD.32X (1 MB) + edsd/out/EDSDDATA.BIN (2 MB pattern, no game data)
```

## On the console

Copy **both files into one folder** of the SD card (or `EDSDDATA.BIN` into `/EDSD/`). Start `EDSD.32X` from the menu,
Genesis + 32X, no disc. Each step is drawn before it runs; when the bottom line says `DONE`, photograph the screen.
If it stops before that, photograph it as it is: the last cyan line is the step that hung.

| Line | Right | What else means |
|---|---|---|
| `RV0 SYS a b c d F f` | (any) | the registers with RV = 0. Green = `55Ax` four times with bit 3 toggling: readable without RV |
| `RV1 SYS a b c d F f` | green: `55A8 55A0 55A8 55A0`-like | red: the status word does not answer through the 32X even with RV = 1 - tests 4, 6, 7 are skipped |
| `TIMER x-y = n MS / v VBL 60HZ` | n ≈ v × 16.7 (60 Hz) | n = 0: the timer does not run, or does not read |
| `2 MCU STATUS A5xx DIR 0000` | green | `FFFF` / `THE MCU DOES NOT ANSWER`: no bytes back through the FIFO (writes lost, or reads); `DIR` not 0: the card was not mounted (`INIT` shows the remount) |
| `3 ROM PATH OK LEN n`, the file's path, `SIZE 2097152 OK` | green | `NOT GIVEN`: older firmware (ROM_PATH needs v24+) - the file is looked for in `/EDSD/`; `NOT FOUND`: copy it |
| `4 BULK 2048 KB t MS = s KB/S` | green | **the speed of the card into the PSRAM**; `FAILED EE01`: the MCU never let go in 60 s |
| `DATA RIGHT (68K + 2 SH2)` | green | `WRONG`: then `BLOCK 0 IS AT BANK k` (FCI addresses are not bank × 512 KB) and a retry with W on (CTRL0 = 0xA000): `WITH W ON: RIGHT` = the MCU's writes need W |
| `5 FIFO 256 KB t MS = s KB/S`, `64 KB CHECKED: RIGHT` | green | **the speed through the FIFO into the 68000's RAM** (the "trickle" way) |
| `6 BULK t MS, LENT n TIMES`, `SLAVE READS r WRONG 0`, `DATA RIGHT` | green | the copy again while the 68000 lends the cart to the slave SH2 (RV = 0) every 64 waits: **can an SH2 read the cart while the MCU writes the PSRAM?** `WRONG` reads or wrong data = no |
| `7 BULK ...` (only if `RV0` was green) | green | the same with the 68000 waiting at RV = 0 and the slave reading all the time |
| `68000 NO ANSWER, CMD xxxx` | - | the 68000 stopped inside that command (0x0E: a bulk copy, 0x0F: the FIFO) |

What the answers decide (the owner's archive on the card):
- 4 right and fast: whole levels / packs from the card into the PSRAM at a stage change, in the time shown.
- 5's speed: how much could come in while a game plays, through the 68000.
- 6 right: an SH2 can keep reading the cart during a copy - a game need not stop for it; wrong: a copy needs the
  SH2s off the cart (or a cart core that shares the PSRAM, as krikzz's MegaColor player's).

## ares

ares_android models the FIFO commands (`edio.hpp`: the card is a folder) but not `CMD_F_FRD_MEM` and not the strobe
(SYSSTAT reads `55A1` always), so in ares tests 1-3 and 5 run and 4, 6, 7 are skipped:
```
ARES_EDIO_SD=edsd/out ARES_EDIO_ROM=/EDSD.32X ares-headless --game edsd/out/EDSD.32X --machine 32x \
    --ramcart-type everdrive --ramcart ed.ram --frames 1800 --screenshot 1799:edsd.ppm
```
A green ares run is never a console pass.

## Results

**Console, 16 Dec 2026, run 5D16** (Genesis + 32X + Mega EverDrive PRO, stock core; the owner's video, both files in
`/EDSD/`):
- **RV = 1: the registers answer through the 32X.** SYSSTAT `55A0` / `55A8` alternating (the strobe toggles each read),
  FIFOSTAT `C000` (both FIFOs empty), **TIMER 0x014E -> 0x0216 = 200 ms in 12 vblanks** (60 Hz: 200 ms exactly).
- **RV = 0: they do not** - `3410 3250 3050 3239`, FIFOSTAT `3039`, the timer still: whatever the bus held. So every
  register access needs RV = 1 (as writes did, Super Hang-On FX docs/13), and test 7 is skipped for good.
- **The MCU answers**: `DIR_LD "/"` came back `A500` (the card is mounted). But the *first* status after the start was
  not `A5xx` (screen: `THE MCU'S STATUS IS NOT A5XX`), and **ROM_PATH got no bytes at all in 3 s** (`LEN FFFF ST 0200`).
  V1 stopped there.

**V2 (run 5D17):** the flush waits 10 ms (the MCU's timer) before draining and says how many bytes it threw away; two
status commands, both shown (`STATUS a THEN b`), either right goes on; after ROM_PATH whatever is left is flushed; the
file is looked for beside the ROM, then in `/EDSD/`, then in `/` (V1 never tried `/EDSD/` when ROM_PATH failed).

**Console, run 5D17 (V2):** `STATUS A505 THEN 0005 DIR 0000`, nothing to flush before or after. **The MCU answers every
time** - `A5` is its key; the low byte is the result of the *last* command (krikzz's `ed_check_status` is sent after a
command), here 05 from something the menu did before the probe started. V1 and V2 read that 05 as "no MCU" and
stopped: the probe's mistake, not the console's. V2's second word was shown as a result, not the raw word.

**V3 (run 5D18):** the MCU counts as there when a status's high byte is `A5`; both raw words shown.

**Console, run 5D18 (V3) - the first full run:**

| Test | Console |
|---|---|
| 3 | ROM_PATH: no answer (`NOT GIVEN 200`); the file found in `/EDSD/`, 2,097,152 bytes |
| **4 bulk (card -> PSRAM)** | **2048 KB in 404 ms = 5,069 KB/s**; banks 4-7 right for the 68000 and both SH2s (FCI address = bank x 512 KB; W not needed) |
| **5 FIFO (card -> 68000 RAM)** | **256 KB in 1,626 ms = 157 KB/s**; 64 KB checked right |
| 6 bulk with the slave reading in lent windows | the copy 404 ms (192 windows lent) and **its data right** - but **52,222 of the slave's 52,224 reads wrong**: an SH2 reading the cart during a copy gets garbage (the copy is not harmed) |
| 7 | skipped (no registers at RV = 0) |

**V4 (run 5D19):** test 6's control - the slave reads bank 1 in 192 lent windows with no copy running (were 6's wrong
reads the copy's, or the lending's?) and the first wrong read on its own line; test 8: one copy of 32 KB and one of 128 KB
(a single command's cost).

**Console, run 5D19 (V4):**
- **The control: the slave alone, in 192 lent windows with no copy, 43,008 reads, 0 wrong.** During the copy (196
  windows): 43,904 reads, **all wrong** (first at +0x15000: `D0D0`). So an SH2 cart read while the MCU copies is wrong -
  every one - even with RV = 0; the copy is not harmed (its data right again).
- **One copy: 32 KB in 7 ms, 128 KB in 26 ms** - about 5,000 KB/s with under ~1 ms per command.
- The rest as 5D18: bulk 2 MB in 404 ms, FIFO 157 KB/s, ROM_PATH no reply.

**What this gives a game** (the owner's archive on the card): a stage's data at ~5 MB/s while the SH2s keep off the cart
(a 1.5 MB stage ~0.3 s; 14 MB ~2.8 s); during play, a copy of up to ~64 KB fits in the part of a frame the SH2s spend in
SDRAM (32 KB = 7 ms of a 16.7 ms frame); the FIFO's 157 KB/s (~2.6 KB a frame) with the cart free for the SH2s.
Written into `manuals/MegaEverDrivePro_SDCARD.md` §1.1.

