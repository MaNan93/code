# pcie_pipe_link - Original PIPE (Gen1-Gen5)

## Overview

The public `pcie_pipe_link` top is a synthesizable, bidirectional, by-lane
Original PIPE interconnect. Each lane transports 32 data bits plus 4 DataK bits,
valid, startblock and 2-bit sync header. Lane 0 occupies the least significant
slice. DSP connects to the downstream controller; USP connects to the upstream
controller. SerDes Gen6 is a separate implementation in `../serdes/`.

## Parameters and hierarchy

| Parameter | Default | Meaning |
|---|---|---|
| NL | 4 | Number of independent lanes; >= 1 |
| ACK_CYCLES | 8 | Status/low-power response delay; >= 1 |
| EQ_CYCLES | 8 | Equalization response delay; >= 1 |

Each `g_lane[i].u_link` is a `pcie_pipe_link_lane` instance with `NL=1`.
It contains one `pcie_pipe_side` per side, each with its own clock switch,
reset, status, EQ, and low-power handshake. The helper retains the proven
Original PIPE behavior. Public control signals are per lane; helpers are not
an alternate integration interface. Only the five continuous source clocks
are shared. A lane's rate, reset or power transition cannot control another
lane's state machine or clock gate.

## Ports

`side_*` denotes both `dsp_*` and `usp_*`. Directions are relative to the link.
For a field of width W, lane i occupies `[i*W +: W]`.

| Port | Direction | Packed width |
|---|---|---|
| `pclk_62p5` | input | `1` |
| `pclk_125` | input | `1` |
| `pclk_250` | input | `1` |
| `pclk_500` | input | `1` |
| `pclk_1000` | input | `1` |
| `side_pclk` | output | `[NL-1:0]` |
| `side_active_rate` | output | `[NL*3-1:0]` |
| `side_clock_ready` | output | `[NL-1:0]` |
| `side_phy_ref_clk_req_n` | output | `[NL-1:0]` |
| `side_mac_phy_rxeqeval` | input | `[NL-1:0]` |
| `side_mac_phy_rxeqinprogress` | input | `[NL-1:0]` |
| `side_mac_phy_invalid_req` | input | `[NL-1:0]` |
| `side_mac_phy_getlocal_pset_coef` | input | `[NL-1:0]` |
| `side_mac_phy_local_pset_index` | input | `[NL*6-1:0]` |
| `side_mac_phy_dirchange` | input | `[NL-1:0]` |
| `side_mac_phy_txdeemph` | input | `[NL*18-1:0]` |
| `side_phy_rst_n` | input | `[NL-1:0]` |
| `side_mac_phy_txdata` | input | `[NL*32-1:0]` |
| `side_mac_phy_txdatak` | input | `[NL*4-1:0]` |
| `side_mac_phy_txelecidle` | input | `[NL-1:0]` |
| `side_mac_phy_txdatavalid` | input | `[NL-1:0]` |
| `side_mac_phy_txstartblock` | input | `[NL-1:0]` |
| `side_mac_phy_txsyncheader` | input | `[NL*2-1:0]` |
| `side_mac_phy_rxstandby` | input | `[NL-1:0]` |
| `side_mac_phy_txdetectrx_loopback` | input | `[NL-1:0]` |
| `side_mac_phy_powerdown` | input | `[NL*4-1:0]` |
| `side_mac_phy_asyncpowerchangeack` | input | `[NL-1:0]` |
| `side_mac_phy_rate` | input | `[NL*3-1:0]` |
| `side_mac_phy_txmargin` | input | `[NL*3-1:0]` |
| `side_mac_phy_pclk_rate` | input | `[NL*3-1:0]` |
| `side_mac_phy_width` | input | `[NL*2-1:0]` |
| `side_mac_phy_rxpolarity` | input | `[NL-1:0]` |
| `side_mac_phy_messagebus` | input | `[NL*8-1:0]` |
| `side_mac_phy_txcompliance` | input | `[NL-1:0]` |
| `side_mac_phy_lf` | input | `[NL*6-1:0]` |
| `side_mac_phy_fs` | input | `[NL*6-1:0]` |
| `side_mac_phy_rxpresethint` | input | `[NL*3-1:0]` |
| `side_phy_mac_rxelecidle` | output | `[NL-1:0]` |
| `side_phy_mac_phystatus` | output | `[NL-1:0]` |
| `side_phy_mac_rxdata` | output | `[NL*32-1:0]` |
| `side_phy_mac_rxdatak` | output | `[NL*4-1:0]` |
| `side_phy_mac_rxvalid` | output | `[NL-1:0]` |
| `side_phy_mac_rxstatus` | output | `[NL*3-1:0]` |
| `side_phy_mac_rxstandbystatus` | output | `[NL-1:0]` |
| `side_phy_mac_rxdatavalid` | output | `[NL-1:0]` |
| `side_phy_mac_rxstartblock` | output | `[NL-1:0]` |
| `side_phy_mac_rxsyncheader` | output | `[NL*2-1:0]` |
| `side_phy_mac_localfs` | output | `[NL*6-1:0]` |
| `side_phy_mac_locallf` | output | `[NL*6-1:0]` |
| `side_phy_mac_dirfeedback` | output | `[NL*6-1:0]` |
| `side_phy_mac_fomfeedback` | output | `[NL*8-1:0]` |
| `side_phy_mac_local_tx_pset_coef` | output | `[NL*18-1:0]` |
| `side_phy_mac_local_tx_coef_valid` | output | `[NL-1:0]` |
| `side_phy_mac_messagebus` | output | `[NL*8-1:0]` |
| `side_phy_mac_pipe_config_status` | output | `[NL*32-1:0]` |

This changes the public interface from the earlier shared-control version:
reset, PCLK, clock-ready, reference-clock request and asynchronous ACK are NL
bits; rate/PCLK-rate/TxMargin are NL*3; PowerDown is NL*4; Width is NL*2;
PipeConfigStatus is NL*32. Integrators must explicitly replicate controller
signals for bonded lanes. For bifurcation, drive each group independently.

## Clocking and transfer

Rate encodings 0-4 select 62.5/125/250/500/1000 MHz for Gen1-Gen5;
5-7 are unsupported. All five source clocks must run through reset and switching.
The 62.5 MHz source also clocks management logic. Clock gates use positive-edge
synchronizers and a low-level latch followed by AND; switching can extend LOW.
Asynchronous reset does not guarantee a minimum PCLK pulse width.

Each side's PCLK is an output. Each lane allows DSP/USP rate changes to arrive
independently. Data is enabled only when that lane's sides are reset-released,
clock-ready, at matching requested/active rates and outside PowerDown 4/5/6.
A rate mismatch or low-power lane produces idle/invalid RX data. There is no
asynchronous data FIFO and no buffering of traffic suppressed during mismatch.

## Status, EQ and low power

RxDetect, reset/rate completion and EQ responses use the original deterministic
PHY model. Gen3 FS/LF is 48/18; Gen4/5 is 47/15. Preset indices are 0-10 for
Gen3 and 11-21 for Gen4/5. Local preset indices are six bits per lane; invalid
indices produce zero coefficients. EQ feedback is idealized, with FOM=255.

PowerDown 4 is P1.CPM with a delayed status pulse. After completion and status
return to LOW, that lane releases its reference-clock request. PowerDown 5/6
use a four-phase asynchronous status/ACK handshake in the always-on management
domain. Previously granted stop permission persists across 4->5/6 and 5<->6.
Wake or reset requests the clock even if the selected data clock is stopped.
The external source may be stopped only when all consumers permit it; a single
lane's reference-clock release does not authorize stopping a shared source.

TxMargin, PCLK-rate, Width, RxPolarity, incoming MessageBus, TxCompliance,
FS/LF and RxPresetHint are compatibility inputs with no modeled effect.
MessageBus and PipeConfigStatus outputs remain zero. Analog channel effects
and physical error injection are not modeled.

## Build and validation

Run from `original_pipe/`, selecting only its `flist.f`. The SerDes file list
contains duplicate module names with a different interface and must be compiled
separately. Windows regression commands are in README.md. The link regression
checks Gen5 data, EQ and low-power handshakes, mixed Gen1/2/3/5 lane rates,
and isolation while each lane is independently reset or powered down.
These are standalone digital regressions; full controller Link, process STA,
CDC/RDC and analog PHY behavior are outside this validation.
