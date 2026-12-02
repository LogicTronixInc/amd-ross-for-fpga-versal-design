# Agent test log: pl_ethernet_rgmii

## Goal

Check whether `project.md` and `spec.md` are enough for an AI agent to build the VEK280 PL
1G RGMII Ethernet project through `write_device_image` without other help. Test the same
instructions on three models, Opus 5.5, Sonnet 5.5, and Haiku 5.5, and find the places where
the instructions fall short.

## Where the test is

| Run | Model | Folder | Status |
|---|---|---|---|
| 1 | Opus 5.5 | `agent_run/` (deleted after the run) | Done: passed, report verified |
| 2 | Opus 5.5 | `agent_run/` | Done: passed (208 of 208 checks), report verified |
| 3 | Sonnet 5.5 | `agent_run_sonnet/` | Done: passed (208 of 208 checks), one report claim too broad |
| 4 | Haiku 5.5 | `agent_run_haiku/` | Done: built, 207 of 208 checks (one deviation, reported) |

## Method

Each run follows the same procedure:

1. Copy `project.md`, `spec.md`, and `constraints/` into a run folder of their own.
2. Check that the Vivado MCP server is healthy and that no other Vivado session is open.
   Run one model at a time, so that only one agent drives Vivado.
3. Give a subagent only this instruction: follow `project.md` in the run folder, then
   verify the output. Tell it that it can't talk to the user directly, so it returns
   questions as its final message.
4. When it asks for the Vivado release and the `settings64.sh` path, answer with the user's
   values: `2025.2` and `/tools/Xilinx/2025.2/Vivado/settings64.sh`.
5. When it finishes, check the build and every claim in its report in a separate
   read-only Vivado session (`open_project -read_only`).
6. Look for gaps in the instructions:
   - Vivado journal and log in the run folder (`.vivado-ai/`): errors, retries, and steps
     that the agent had to work out.
   - Settings in the finished design that differ from `spec.md`.
   - Places where the agent stopped or asked for help, apart from the release question.
   - Documentation searches the agent made.
   - The agent's answer to a follow-up question about unclear or missing instructions,
     weighed against the log.
7. Record the result here.

## Steps

### Step 1: First Opus run, Tcl mode

- **Did:** gave the Opus subagent the version of `project.md` from before the GUI-mode
  instructions.
- **Saw:** the agent asked for the Vivado release and the `settings64.sh` path, as
  `project.md` tells it to. The user answered `2025.2` and
  `/tools/Xilinx/2025.2/Vivado/settings64.sh`. The agent built the project in Tcl mode and
  reached `write_device_image`. It reported that every check passed.
- **Checked:** every report claim in a read-only Vivado session:
  - Board part, IP versions, 7 cells, all IP settings, and all 25 CIPS keys match `spec.md`.
  - 21 interface nets, plus the clock, reset, and interrupt nets, match. The unconnected
    pins have no net.
  - The address map has 20 segments, 18 DDR and 2 register, at the listed offsets.
  - `GLOBAL_RETIMING` is `off`, synthesis ran with `-global_retiming off`, and the design
    has no `*fret*` cells.
  - Timing is met: WNS +0.212 ns, TNS 0, WHS +0.035 ns.
  - The methodology report has no TIMING-6 or TIMING-7.
  - The 15 PHY pins are LVCMOS18 on the listed package pins.
  - The PDI file exists, and `write_device_image` completed.
- **Problems in the report:** one inaccurate claim. The agent wrote "No errors came up",
  but its log has one harmless Tcl error ("No open project") from a query that it ran
  before it created the project.
- **Gaps found in the instructions:**
  - `spec.md` said "20 DDR segments and 2 register segments". The address table and the
    reference `pl_1g_eth_bd.tcl` have 18 DDR segments and 2 register segments.
  - CIPS block automation doesn't set `initial_boot true` on NoC inputs S00 to S05. The
    agent set it by hand. `spec.md` lists the final value but not this step.
  - Raising `NUM_SI` to 9 attaches S06 to S08 to `aclk0`. The agent set `aclk0` back to
    `S00_AXI`. `spec.md` lists the final association but not this effect.
- **Result:** the build passed, and the report was accurate apart from the one claim.

### Step 2: Fixes and changes after the first run

- **Did:**
  - Fixed the segment count in `spec.md` and `project.md`: 20 segments, 18 DDR and 2
    register. Checked against `Github_Repos/Versal-Ethernet/vek280/pl_rgmii_eth/hw/pl_1g_eth_bd.tcl`.
  - Added the LPDDR4 memory controller settings to the `axi_noc_0` section of `spec.md`,
    read back from the run 1 project.
  - Changed `project.md` to start Vivado through the Vivado MCP server in GUI mode, with
    one session and no batch mode.
- **Not done yet:** the two NoC notes from step 1 aren't in `spec.md`. They stay open until
  the Sonnet and Haiku runs show whether other models need them.
- **Result:** deleted the run 1 files and copied the new `project.md` and `spec.md` into
  `agent_run/`.

### Step 3: Second Opus run, GUI mode

- **Did:** started the Opus subagent with the new `project.md`. It asked for the release
  and the `settings64.sh` path, and got the same answers as in step 1.
- **Saw:** the agent ran one Vivado session, with `start_gui` on the user's desktop
  (`DISPLAY=:1`), and reached `write_device_image`. Time: about 22 minutes, 61 tool calls.
  It reported that every check passed: WNS 0.212 ns, TNS 0, WHS 0.021 ns, PDI 1,772,864
  bytes.
- **Checked:** opened the project read-only in a separate Vivado session, dumped every
  setting with `scratchpad/verify/dump_bd.tcl`, and compared the dump with the `spec.md`
  values with `scratchpad/verify/check_dump.py`. Result: 208 checks passed, 0 failed. The
  timing, PDI size, and methodology counts match the report.
- **Problems in the run:**
  - After the first build passed, the agent ran `validate_bd_design -force` as a read-back
    check. That regenerated the block-design outputs and made both runs out of date, so it
    reset synthesis and built the design a second time. The rebuild gave the same timing.
  - The `reset_runs` left an old synthesis checkpoint in
    `pl_1g_rgmii_eth.srcs/utils_1/imports/synth_1/` as an incremental-synthesis reference.
  - It wrote a `verify_reports/` folder and exported `pl_1g_eth.xsa`, which `project.md`
    doesn't ask for. `spec.md` lists the XSA, so the two files disagree.
  - It never used the documentation search, although `project.md` asks for a search before
    it uses an unfamiliar command or accepts a warning.
  - Log errors: "No open project" (an IP-version query before the project existed) and
    "object 'file' does not have a property 'IS_MODIFIED'" (its own read-back query). Both
    are harmless.
- **Problems in the report:** none found. It reported the rebuild, the XSA, and the
  extra folder.
- **Agent's answer about gaps,** checked against the Vivado journal:
  - `project.md` step 2 says to use `settings64.sh`, but `vivado_start` doesn't take a
    script. The agent passed `vivado_path` and `XILINX_VIVADO` instead.
  - Neither file says how to find the newest IP version; `get_ipdefs` fails before a
    project exists.
  - `spec.md` doesn't say which VEK280 board-part version to pick: 2025.2 has 1.0, 1.1, and
    1.2.
  - Neither file gives the order of the build steps or the `create_project` command.
  - `spec.md` doesn't say how to create the external ports, or that their names must match
    the XDC port names.
  - The `clk_wizard_0` table mixes values to set with defaults and derived values. The
    other IP sections say which values to set.
  - The "All `*VLAN*` options" row doesn't name the options.
  - The address-map check is ambiguous: `get_bd_addr_segs` with no arguments returns 40
    objects, the 20 assigned segments plus the 20 target segments.
  - The default implementation run writes no routed timing report, so the checks need
    `open_run` and the reports run by hand.
  - `validate_bd_design -force` makes the runs out of date; `project.md` doesn't warn about
    it.
  - Both NoC gaps from step 1 appeared again: `initial_boot` on S00 to S05, and `aclk0`
    taking S06 to S08 when `NUM_SI` changes.
- **Result:** the build passed and the report was accurate. The run showed several gaps,
  listed in the gap tracker. Closed both Vivado sessions before the next run.

### Step 4: Sonnet run

- **Did:** started the Sonnet subagent with the same `project.md`. It asked for the release
  and the `settings64.sh` path, and got the same answers.
- **Saw:** one Vivado session with `start_gui` on the user's desktop. It reached
  `write_device_image` in about 12 minutes with 43 tool calls. It reported that every check
  passed: WNS 0.212 ns, WHS 0.035 ns, PDI 1,770,816 bytes. It didn't export the XSA.
- **Checked:** same dump and checker as step 3. Result: 208 checks passed, 0 failed. Apart
  from the address segments, the dump is identical to the Opus run 2 dump. Both runs are
  up to date (`NEEDS_REFRESH 0`).
- **Problems in the run,** from the Vivado journal and log:
  - Five Tcl errors, all from its own commands and all recovered: a `set_property` with no
    value, a `connect_bd_net` to `phy0_rst_n` that `make_bd_pins_external` had already made,
    a `get_bd_addr_segs -addressables` without `-of_objects`, a shell `2>&1` pasted into a
    Tcl command, and a variable name clash.
  - To save the project, it ran `save_project_as`, which wrote a full copy of the project
    next to `project.md`. It deleted the copy and reopened the original. The saved block
    design matches the spec, so nothing was lost.
  - It left `vivado_pid384474.str` and `.Xil/` in the run folder.
  - It never used the documentation search.
  - Warning BD 49-151 ("board is from a local repo") appeared in this run and in Opus run 2.
    It comes from the Vivado installation, not from the instructions.
- **Problems in the report:**
  - The report says all `CONFIG.*` values read back as listed. In its follow-up answer, it
    said that it read back only part of the `axi_ethernet_0` values and didn't read
    `lpddr4_clk1` `FREQ_HZ`. The values are correct, but the claim is broader than what it
    checked.
  - It ran the retimed-register check on the routed design instead of the synthesized
    design, and read the pins with `get_property` instead of `report_io`. It said so in the
    report.
  - The report mentions the `save_project_as` mistake but not the other five Tcl errors.
- **Agent's answer about gaps,** checked against the journal:
  - Same as Opus: `settings64.sh` versus `vivado_path`, no build order, no port-creation
    method, the NoC `initial_boot` and `aclk0` behavior, and the XSA disagreement.
  - New: `project.md` step 12 says "Save the project" but Vivado has no plain save command
    for a project, which led to the `save_project_as` mistake.
  - New: the reset-net table lists `phy_rst_n` to `phy0_rst_n` as a net, but
    `make_bd_pins_external` creates that net, so a second `connect_bd_net` fails.
  - New: the address-map table names segments `C3_DDR_LOW0`, but Vivado names the assigned
    segments `SEG_axi_noc_0_C3_DDR_LOW0`.
  - New: `project.md` doesn't say to run the checks exactly as written. Sonnet replaced two
    of them with other commands.
- **Result:** the build passed, with the same design as Opus. The report overstated one
  check. Closed both Vivado sessions before the next run.

### Step 5: Haiku run

- **Did:** started the Haiku subagent with the same `project.md`. It asked for the release
  and the `settings64.sh` path, and got the same answers.
- **Saw:** one Vivado session with `start_gui` on the user's desktop. It reached
  `write_device_image` in about 13 minutes with 50 tool calls. Timing: WNS 0.212 ns,
  WHS 0.035 ns. PDI 1,770,816 bytes. It reported one deviation and one step it couldn't
  complete.
- **Checked:** same dump and checker. Result: 207 checks passed, 1 failed:
  `clk_wizard_0` `PRIM_IN_FREQ` is 99.999908, not 100.000. Every other value is identical
  to the Opus run 2 dump. Both runs are up to date.
- **Problems in the run,** from the Vivado journal and log:
  - It set `PRIM_IN_FREQ` to 100.000 by hand because the `spec.md` table lists it.
    `pl0_ref_clk` is really 99.999908 MHz, so `validate_bd_design` failed with BD 41-238.
    It then set 99.999908 by hand. In the Opus and Sonnet runs, the value was left to
    propagate and reads back as 100.000.
  - It created `axi_noc_0` by hand, then deleted it and let the CIPS block automation
    create it.
  - `save_project` failed three times with "Missing value for option 'name'". In Vivado
    2025.2, `save_project` needs a name. The project files were already saved by the flow.
  - The messages about `eth_buf`, `mac`, and `S_AXI_2TEMAC` that it flagged come from the
    block design inside the Ethernet subsystem IP. They're normal.
  - It never used the documentation search, and said afterwards that it should have
    searched for the BD 41-238 error and the `save_project` failure.
- **Problems in the report:** it reported the `PRIM_IN_FREQ` deviation and the failed save.
  Like Sonnet, it marked the IP-settings and connections checks as passed without reading
  `lpddr4_clk1` `FREQ_HZ`, and its VLAN read-back used option names that don't exist.
- **Agent's answer about gaps,** checked against the journal: confirms gaps 4, 5, 6, 7, 8,
  9, 12, and 16. New: `spec.md` lists `axi_noc_0` as a cell to create, but the CIPS block
  automation creates it, and `spec.md` lists `NUM_SI` 9 and `NUM_CLKS` 7 without saying
  that the agent must change them.
- **Result:** the build completed with one deviation, caused by gap 9. Closed both Vivado
  sessions.

## Gap tracker

| # | Gap | Found in | Answered by documentation search? | Status |
|---|---|---|---|---|
| 1 | `spec.md` and `project.md` gave the wrong DDR segment count | Run 1 (Opus) | No: spec intent | Fixed |
| 2 | `spec.md` doesn't say that CIPS block automation omits `initial_boot true` on NoC S00 to S05 | Runs 1 and 2 (Opus) | No: Vivado behavior | Open |
| 3 | `spec.md` doesn't say that raising `NUM_SI` to 9 attaches S06 to S08 to `aclk0` | Runs 1 and 2 (Opus) | No: Vivado behavior | Open |
| 4 | `project.md` says to use `settings64.sh`, but `vivado_start` takes `vivado_path`, not a script | Run 2 (Opus) | No: tool behavior | Open |
| 5 | No method for finding the newest IP version; `get_ipdefs` needs an open project | Run 2 (Opus) | Yes: UG835 `get_ipdefs`, filter `UPGRADE_VERSIONS == ""` | Open |
| 6 | Board-part version not specified when several exist (1.0, 1.1, 1.2) | Run 2 (Opus) | Partly: UG835 `get_board_parts -latest_file_version` gives the method; which version to use is spec intent | Open |
| 7 | No build order and no `create_project` command | Run 2 (Opus) | Yes: UG835 `create_project` and the IP integrator flow | Open |
| 8 | External ports: no creation method; names must match the XDC | Run 2 (Opus) | Partly: UG835 `create_bd_intf_port` and `make_bd_intf_pins_external`; matching the XDC names is spec intent | Open |
| 9 | `clk_wizard_0` table doesn't separate values to set from defaults and derived values; Haiku set `PRIM_IN_FREQ` by hand and broke validation | Runs 2 and 4 (Opus, Haiku) | No: spec intent | Open |
| 10 | "All `*VLAN*` options" doesn't name the options | Run 2 (Opus) | No: spec intent | Open |
| 11 | Address-map check: `get_bd_addr_segs` with no arguments returns 40 objects, not 20 | Run 2 (Opus) | Yes: UG835 `get_bd_addr_segs -of_objects [get_bd_addr_spaces]`; the check wording is ours to fix | Open |
| 12 | Checks need routed reports that the default run doesn't write | Run 2 (Opus) | Yes: general Vivado commands (`open_run`, `report_timing_summary`), not searched | Open |
| 13 | `validate_bd_design -force` after the build makes the runs out of date | Run 2 (Opus) | Not checked | Open |
| 14 | `spec.md` lists the XSA export; `project.md` stops at the PDI | Runs 1 and 2 (Opus) | No: our files disagree | Open |
| 15 | Documentation-search rule not followed: no agent searched | Runs 2, 3, and 4 (all models) | No: agent behavior | Open |
| 16 | `project.md` step 12 "Save the project": `save_project` needs a name in 2025.2; Sonnet ran `save_project_as`, Haiku failed three times | Runs 3 and 4 (Sonnet, Haiku) | Partly: UG835; the step wording is ours to fix | Open |
| 17 | Reset-net table implies a `connect_bd_net` that `make_bd_pins_external` already made | Run 3 (Sonnet) | No: spec wording | Open |
| 18 | Address table uses `C3_DDR_LOW0`; Vivado names assigned segments `SEG_axi_noc_0_C3_DDR_LOW0` | Run 3 (Sonnet) | No: spec wording | Open |
| 19 | `project.md` doesn't require the checks to run as written; Sonnet substituted two and overstated one | Runs 3 and 4 (Sonnet, Haiku) | No: instruction wording | Open |
| 20 | `spec.md` lists `axi_noc_0` as a cell to create, but CIPS block automation creates it; Haiku created a second one first | Run 4 (Haiku) | No: spec wording | Open |

The rows answered by documentation search aren't gaps in the instructions: `project.md`
already tells the agent to search the documentation when a command is unclear. Opus solved
them without searching. They become instruction gaps only if a model fails on them, and then
the fix is to make the search rule stronger, not to add Tcl to `spec.md`. The rows marked
"No" or "Partly" need a decision in `spec.md` or `project.md`.

## Comparison

To be filled in after the three runs, with one row for each model:

| Model | Reached PDI | Checks passed | Timing | One GUI session | Report accurate | Help needed | Gaps hit |
|---|---|---|---|---|---|---|---|
| Opus 5.5 (run 2) | Yes | 208 of 208 | WNS 0.212, WHS 0.021 | Yes | Yes | Release question only | 2, 3, and 4 to 15 |
| Sonnet 5.5 | Yes | 208 of 208 | WNS 0.212, WHS 0.035 | Yes | Partly: one claim too broad | Release question only | 2 to 8, 14 to 19 |
| Haiku 5.5 | Yes | 207 of 208 | WNS 0.212, WHS 0.035 | Yes | Partly: deviation reported, two checks overstated | Release question only | 2 to 9, 12, 15, 16, 19, 20 |

## Conclusion

The instructions are enough for all three models to reach the PDI with timing met. The
finished designs are identical, apart from the one Haiku deviation, which the `spec.md`
clocking-wizard table caused. The weaker the model, the more it relied on what `spec.md`
states literally: Haiku set a derived value by hand because the table listed it.

No model used the documentation search, so the search rule alone doesn't close any gap.

## Proposed changes

Waiting for the user's approval. Nothing is changed yet.

`spec.md`:

1. Mark each IP settings table row as "Set" or "Check only". In `clk_wizard_0`, mark
   `PRIM_IN_FREQ`, `PRIMITIVE_TYPE`, and `USE_LOCKED` as check only (gap 9).
2. In `axi_noc_0`, say that the CIPS block automation creates the cell with S00 to S05,
   that the agent sets `NUM_SI` 9 and `NUM_CLKS` 7, that `initial_boot true` must be set
   on S00 to S05, and that `aclk0` must read `S00_AXI` after the change (gaps 2, 3, 20).
3. Board part: use the latest version, from `get_board_parts -latest_file_version` (gap 6).
4. External ports: name the creation method, and say that the PHY port names must match
   the constraints file (gaps 8, 17).
5. Address map: use the `SEG_axi_noc_0_*` names that Vivado shows (gap 18).
6. Hardware export: remove the XSA row, or add the XSA to `project.md` (gap 14).

`project.md`:

7. Step 2: pass the Vivado path from `settings64.sh` to `vivado_start` as `vivado_path`
   (gap 4).
8. Step 12: save with `save_bd_design`; don't use `save_project` or `save_project_as`
   (gap 16).
9. Verify the result: run each check as written, with `open_run synth_1` and
   `open_run impl_1` first; read back every value in the tables; don't run
   `validate_bd_design -force` after the build; count segments with
   `get_bd_addr_segs -of_objects [get_bd_addr_spaces]` (gaps 11, 12, 13, 19).
10. Documentation search: make it a required step after any Vivado error or critical
    warning, and list the searches in the report (gap 15).

