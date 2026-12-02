# REI ASIC Validation | GCD reference run

Rootcastle Engineering & Innovation's internal RTL-to-GDS validation exercise.
It uses a standard GCD benchmark to verify an isolated digital ASIC flow. REI
reports the run and its evidence; the benchmark RTL and technology library are not
REI designs. This is not a fabrication release.

![Layout rendered directly from the 1 ns GDS output](GCD_Layout.png)

## Results

| Run | Target period | Setup slack | Hold slack | DRC |
|---|---:|---:|---:|---:|
| Baseline | 0.25 ns | −172.2 ps | +90.9 ps | 0 violations |
| Relaxed | 1.00 ns | +443.8 ps | +112.4 ps | 0 violations |

Both runs produced routed GDS, DEF, Verilog netlist and extracted SPEF. Timing
is for the supplied typical library condition. These are two timing-constraint configurations: both the design and virtual I/O
clocks changed period, and the derived I/O delays rose from 50 ps to 200 ps.
The second run also used two worker threads instead of four. This is not an
isolated clock comparison or an Fmax measurement.

**LVS was not performed:** the target returned exit code 0 but explicitly
reported that the platform did not support LVS. A clean DRC result does not
establish netlist equivalence or tapeout readiness. Nangate45 is for research
and flow testing, not manufacturing.

## Evidence

Download and extract the [validation evidence ZIP](REI_ASIC_Validation_Public.zip).
The archive contains both runs: `evidence/original_250ps/` (0.25 ns) and
`evidence/relaxed_1ns/` (1.00 ns). Each includes its configuration, GDS layout,
netlist, timing and DRC reports, and logs. The image manifest and tool versions
are under `evidence/`. To verify the contents, run
`sha256sum -c SHA256SUMS` from the extracted folder.

Runtime: OpenROAD Flow Scripts Linux amd64 image, SHA-256
`2e958f930f8236a066c2e2460904f0ba4cc359db217653d8d7baaf1c8cff323b`.
The benchmark ran in fresh build directories; layout, DRC and LVS targets
were invoked separately. No customer or Rootcastle production RTL was used.
The [Nangate45 library license](Nangate45-LICENSE) applies to library material.
