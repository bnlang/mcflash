# mcflash

Writes a program to a microcontroller board through its bootloader, over the board's USB
serial port. Written in Bnlang; it needs nothing else installed.

Chip packages name it as a tool, so `bnl run` uses it by itself:

```toml
[tools]
mcflash = { git = "https://github.com/bnlang/mcflash", version = "0.1" }
```

```
# a chip file (chips/NAME.chip)
run = tool mcflash write --chip esp32c3 --address 0x0 --port {port} {file}
```

bnl builds it the first time `bnl run` needs it and keeps it in its cache. `{port}` is
`bnl run --port COM5`, or `auto`: mcflash then finds the board by its USB device.

## On its own

```
bnl install https://github.com/bnlang/mcflash

mcflash ports                                 the serial ports, and the boards mcflash knows
mcflash chips                                 the chips it can write
mcflash write --chip atmega328p blink.bin     finds the board by its USB device
mcflash write --chip esp32c3 --port COM5 hello.bin
```

| Option | |
|---|---|
| `--chip NAME` | the board's chip (see `mcflash chips`) |
| `--port NAME` | its serial port: `COM5`, `/dev/ttyUSB0`, `/dev/cu.usbmodem101` (default: `auto`) |
| `--speed N` | the bootloader's bits per second (default: the chip's; older Nano boards: 57600) |
| `--address A` | where in the flash the program goes, for ESP32 chips (default: `0x0`) |

The file is the program's bytes as they go into the flash: the `.bin` bnl makes for these
chips. After writing, mcflash reads the program back (AVR) or compares its MD5 (ESP32), then
restarts the chip, which runs it.

## Chips

| Chip | Boards | How |
|---|---|---|
| `atmega328p`, `atmega328` | Arduino Uno, Nano | the Arduino bootloader (STK500 version 1); the board restarts into it when DTR goes off and on |
| `esp32c3` | ESP32-C3 boards | the chip's ROM loader; reset and boot pin through RTS and DTR, over a USB serial chip or the chip's own USB |

`auto` knows these USB devices: Arduino Uno (2341:0043, 2341:0001, 2a03:0043), CH340
(1a86:7523, 1a86:7522), CH9102 (1a86:55d4), FTDI (0403:6001, 0403:6015), CP210x (10c4:ea60) and the
ESP32's own USB (303a:1001). With none of them, or more than one, give `--port`.

If an ESP32 board does not answer, put it in its loader by hand: hold BOOT, press and let go of
RESET, let go of BOOT, then run again.

## Files

| File | |
|---|---|
| `main.bnl` | the commands |
| `chips.bnl` | the chips and the USB devices |
| `link.bnl` | finding the board's port |
| `stk500.bnl` | the Arduino bootloader |
| `esp.bnl` | the ESP32 ROM loader |

Needs Bnlang 4.0.0 or later (`std.serial`).

## License

MIT ([LICENSE](LICENSE)).
