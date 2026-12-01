# Original PIPE: Gen1-Gen5

By-lane `pcie_pipe_link`: each lane has independent DSP/USP reset, PCLK,
rate, status, power and EQ control. See [DESIGN.md](DESIGN.md) for all ports,
parameters and behavior. Gen6 SerDes is in [../serdes/](../serdes/README.md).
Compile only one architecture's `flist.f` per build, from its own directory.

```powershell
python tests/run_clock_tests.py --verilator <verilator_bin.exe> --verilator-root <Verilator-Library> --cxx <g++.exe> --make <gnumake.exe> --case clock
python tests/run_clock_tests.py --verilator <verilator_bin.exe> --verilator-root <Verilator-Library> --cxx <g++.exe> --make <gnumake.exe> --case link
```

`gcc-ar.exe` must be alongside `g++.exe`. Generated outputs belong in `build/`.
The combined design PDF is [../pcie_pipe_link.pdf](../pcie_pipe_link.pdf).
