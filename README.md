# rmRam — dual-port block RAM for the rm cores

![version](https://img.shields.io/badge/version-1.0-blue) [![license](https://img.shields.io/badge/license-GPL--3.0--or--later-green)](LICENSE)

One module, `rtl/rmRam_dp.sv`: a true dual-port RAM of `2^AW` words of `DW`
bits, written so that Quartus 17.0 Lite maps it onto the M10K blocks of the
Cyclone V. It replaces the generic RAM wrappers taken from other libraries.

## Status

**Version 1.0.** In use on real hardware (MiSTer, DE10-Nano) for every block RAM
of the author's arcade cores rmKanekoPandora (DJ Boy, Heavy Unit, Air Buster) and
China Gate. One known issue, described [below](#known-issue); the cores that use
rmRam work on hardware.

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `AW` | 10 | address width: the RAM holds `2^AW` words |
| `DW` | 8 | word width in bits |

## Ports

| Port | Direction | Meaning |
|---|---|---|
| `clk_a`, `clk_b` | in | clock of each port (they may be the same clock) |
| `addr_a`, `addr_b` | in | word address, `AW` bits |
| `din_a`, `din_b` | in | write data, `DW` bits |
| `we_a`, `we_b` | in | write enable, active high |
| `dout_a`, `dout_b` | out | read data, registered |

## Behaviour

- Write on the rising edge when `we` is high.
- Read on every edge: `dout` is the word at the address of the previous edge
  (one clock of latency, no read enable).
- Same port, write and read of one address on one edge: undefined. On the FPGA
  `dout` gives the new word, in simulation the old one
  ([Known issue](#known-issue)); a client does not rely on it.
- One port writes, the other reads the same address on the same edge: undefined
  in hardware (`no_rw_check`); the simulation gives the old word.
- Both ports write the same address on the same edge: undefined.
- No initial content: the RAM powers up all zero.

## Known issue

On the same port, a write and a read of the same address on the same edge do not
give the same result in simulation and on the FPGA. The RTL describes the old word
(`dout` is read before the write takes effect). Quartus 17.0 Lite, because of
`no_rw_check`, builds the M10K with `READ_DURING_WRITE_MODE_PORT_A` and `_PORT_B`
set to `NEW_DATA_NO_NBE_READ`, so on the FPGA `dout` gives the new word. A client
that does not read the address it is writing on the same port is not affected.

Version 1.1, due in the next few days, makes simulation and hardware agree;
rmKanekoPandora and China Gate will be updated with it.

## Byte writes on wider words

There is no byte-enable input on purpose. A 16-bit memory that a CPU writes 8
bits at a time is two `rmRam_dp` of `DW = 8`, one per byte lane, each with its
own write enable. Every array keeps the simple form that Quartus Lite infers as
M10K (one array, one always block per port, nothing in front of the address).

## Use in a core

Copy the whole `rtl/` folder into the core (for example `rtl/rmRam/`) and add
`rtl/rmRam/rmRam_dp.sv` to `files.qip`.

## Repository layout

```
rtl/rmRam_dp.sv   the module
LICENSE           GNU General Public License, version 3
```

## License

rmRam is Copyright (c) 2026 Umberto Parisi (rmonic79). It is released under the
**GNU General Public License, version 3 or (at your option) any later version**:
the full text is in [LICENSE](LICENSE), and every source file carries the same
notice.

For use without the obligations of the GPL — for example in a closed-source
product — a **commercial license** is available from the author, who can also be
contacted for other licensing needs: rmonic79 on GitHub.
