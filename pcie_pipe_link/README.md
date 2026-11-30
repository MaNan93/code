# pcie_pipe_link

Two independent PIPE link implementations are maintained side by side:

| Use case | Architecture | Directory | RTL file list | Design |
|---|---|---|---|---|
| Gen1?Gen5 | Original PIPE, fixed 32-bit data per lane | [original_pipe/](original_pipe/README.md) | [original_pipe/flist.f](original_pipe/flist.f) | [Original PIPE design](original_pipe/DESIGN.md) |
| Gen6, including lower-rate link training and fallback | SerDes PIPE, default 80-bit data per lane | [serdes/](serdes/README.md) | [serdes/flist.f](serdes/flist.f) | [SerDes design](serdes/DESIGN.md) |

Original PIPE is restored from commit `eef2db51`, before the SerDes conversion.
Its RTL and regression sources retain that version's interfaces and behavior.
SerDes retains the current implementation, including per-lane bifurcation,
Dynamic MAXPCLK, MessageBus, and asynchronous data FIFOs.

Both directories contain their own RTL, tests, documentation, and synthesis
scripts. Select exactly one file list per compilation: both implementations use
`pcie_pipe_link` and the same helper module names, with different port interfaces.
Run tools from the selected directory so relative file-list paths resolve.

```sh
# Original PIPE: run from pcie_pipe_link/original_pipe/
vcs -full64 -sverilog -f flist.f <your_original_pipe_testbench.sv>

# SerDes PIPE: run from pcie_pipe_link/serdes/
vcs -full64 -sverilog -f flist.f <your_serdes_testbench.sv>
```

See each directory's README for its regression commands and verification scope.
