
# CS3220 Lab #5

In this lab, you will deploy your RISC-V processor on a PYNQ board and deepen your understanding of I/O protocols.


## Learning Outcomes:
+ Develop proficiency in creating and utilizing AXI-Lite ports for communication with your RISC-V processor.

+ Gain hands-on experience with the Vivado and Vitis HLS workflow to deploy hardware designs on FPGAs.

## Lab Structure

+ **Part 1 (In Class):** Step-by-step guidance on using AXI-Lite for communication with your RISC-V processor.

+ **Part 2 (Take Home):** Apply your knowledge to send instructions to your processor using external inputs via AXI-Lite.

## Grading
+ **Part 1 (In Class): Deploy your RISC-V CPU on the PYNQ Board**: 3% of course grade

+ **Part 2 (Take Home): Dispatch Instructions to Your Processor with AXI-Lite**: 9% of course grade

For this lab, all deliverables will be submitted on **Canvas**. No Gradescope autograder will be used for this lab.

## Definitions
This lab deals with many topics that we have covered in previous labs and additionally introduces many new technical concepts and pieces of software. For your convenience, the most important terms are defined below.
+ **Field programmable gate array (FPGA):** A type of hardware circuit that can be flexibly reprogrammed to accomplish a wide variety of tasks.
+ **PYNQ:** A set of hardware and software tools that allows engineers to program and interact with FPGAs using Python code.
+ **Vivado:** Software used to create, compile, and deploy designs on FPGAs. It is similar to the Quartus Prime software that is used in ECE 2031.
+ **Vitis HLS:** Software used to convert C/C++ functions into hardware descriptions (e.g., Verilog)
+ **Bitstream:** A file that can be sent to an FPGA telling it how to configure itself to create a specific hardware design.

## Task 0: Environment Setup

### Interactive Desktop for Vivado and Vitis

You will use Vivado and Vitis HLS 2022.2 in this lab. **We highly recommend using the Interactive Desktop on PACE ICE, where all the necessary toolchains are pre-installed.** You can access PACE ICE by following the instructions at [this link](https://docs.google.com/document/d/1_1TUXBpvabmKU22H2CNZOGCGa-sgre33HpsFtOXev1k/edit?usp=sharing). If you need to complete this project locally, you can download both pieces of software using the AMD Unified Installer 2022.2 at [this link](https://www.amd.com/en/support/downloads/adaptive-socs-and-fpgas/development-tools/2022-2.html).  The Vitis Core Development kit contains both Vivado and Vitis HLS.

> [!WARNING]
> The rest of this lab will assume that you are using the Interactive Desktop. If you are working on the project locally and run into issues, please ask a TA for help (in class or during office hours).


### Transferring Files to/from the Remote Desktop
After setting up the Interactive Desktop, go to "My Interactive Sessions" in the PACE ICE dashboard (or use [this link](https://ondemand-ice.pace.gatech.edu/pun/sys/dashboard/batch_connect/sessions)). Your Interactive Desktop session should be running and its information should be displayed in a rectangular card. Click the sequence of characters after "Session ID," which should open up an online file explorer in a new tab. Click "Home Directory" on the left to navigate to the home directory of your remote file system. Here, you will be able to upload files to and download files from the PACE ICE Cluster.
<img src="figs/session_id.png" alt="Screenshot of the PACE ICE dashboard, with the dash-separated string of characters after Session ID boxed in red.">


Click Session ID in step 4 of the above document, then  (e.g., upload your Verilog files and download the generated bitstream).


### Accessing the PYNQ Board

Use the instructions linked [here](https://docs.google.com/document/d/1Vgq4hqg2PBhlwCA1yLPD7siiIVJK4tD1NS8vMTlKJ7w/edit?usp=sharing) to access the PYNQ Board.
 
> [!NOTE]
> Environment setup may take some time. Please be patient. Remember, the availability of Pynq boards is limited; ensure your remote session does not exceed 2 hours.

## Task 1: Deploy your RISC-V CPU on the PYNQ Board

In this task, you will deploy your RISC-V processor on a PYNQ board. In particular, the PYNQ board contains an FPGA that we will be programming with the processor design you developed in Verilog. You will be able to communicate with the board through AXI-Lite ports either using a Jupyter notebook or using SSH and a Python script.

### Step 1: Vitis for Creating a Communication Adapter

Use [comm.cpp](comm.cpp) in Vitis HLS to generate a communication adapter. This code defines ports (inputs and outputs) for Verilog modules, facilitating memory-mapped connections via the AXI-Lite protocol. Vitis will automatically generate most of the necessary logic.

For a detailed, step-by-step demonstration, refer to this [video](https://drive.google.com/file/d/1HoN1HT4EVyJ_2OS1ITIxDAKuInt-Zqa_/view?usp=sharing). It consists of the following steps:
1. Launch Vitis HLS (see steps 7 and 8 in the [setup doc](https://docs.google.com/document/d/1_1TUXBpvabmKU22H2CNZOGCGa-sgre33HpsFtOXev1k/edit?tab=t.0)).
2. Create a new project via the "Create project" button and select an appropriate file location. Name the project "vitis_comm_ip" and click Next.
3. In the "Add and remove design files" step, find the comm.cpp file and add it. Click next until you reach the "Solution configuration" step.
4. In the "Part selection" box, click the "..." button to open up another menu. In this menu, click the "Boards" button to display a list of hardware boards. Search for and select the "pynq-z2" board.
5. Click "Finish." The project should open.
6. Towards the top left of the window, there is a green triangle button with an arrow to the right to expand it. Expand it, then click "C Synthesis."
7. After synthesis finishes, open the same menu and click "Export RTL." In the menu that opens, click "OK" to use the default settings.
8. In the file explorer, navigate to the project folder, then to vitis_comm_ip/solution1/impl. There should be a file named "export.zip." Copy it.
9. Go back to the project folder, then create a new folder "comm." Paste the "export.zip" file into this folder and unzip it.

### Step 2: Vivado for Bitstream Generation

#### [1] Code Preparation:

Modify [pipeline.v](pipeline.v) to include two additional output ports and rename the "reset" input port to "reset_n".

Before, your module definition should look like this:

```
module pipeline (
  input wire clk,
  input wire reset
);
```

After, it should look like this:

```
module pipeline(
input clk,
input reset_n, 
output[31:0] out1,
output[31:0] out2
);


wire reset = ~reset_n;  
```

In [pipeline.v](pipeline.v), connect `out1` to the `cycle_count` register:

``` 
always @ (posedge clk) begin
  if (reset) begin
    cycle_count <= 0; 
  end else begin
    cycle_count <= cycle_count + 1;    
  end
end

assign out1 = cycle_count;
```

Then, assign `out2` to the `reg10_val` register:

```
assign out2 = reg10_val;  
```

#### [2] Create a Block Design and Add First Modules

Create a Vivado project and a block diagram. Import the IP repository (communication adapter) from Step 1 and add the comm IP to the block diagram. For a step-by-step demonstration, see this [video](https://drive.google.com/file/d/1b_g4ebtIzH13NdVNM_ZZ0DmKQ0fBnCP6/view?usp=sharing). The steps are as follows:
1. Launch Vivado using the same procedure as Vitis HLS.
2. Create a new project with the "Create Project" button, and select the project location to be the same folder as your Vitis HLS project. Click "Next."
3. Under "Project Type," make sure "RTL Project" is selected. Check off "Project is an extensible Vitis platform." Click "Next."
4. Under "Default Part," click the "Boards" subtab, then select "pynq-z2." Click "Next," then "Finish." The project should open.
5. In the left "Flow Navigator" sidebar, click "Add Sources." In the window that opens, click "Add Directories" and select the lab 5 directory (not your project directory).
6. When the project finishes updating, Click "Settings" in the same sidebar. Navigate to the "IP" category, then the "Repository" subcategory.
7. Click the "+" button in the table under "IP Repositories." Select the "comm" folder that you created in Step 1, then click "Select." Click "OK" in the settings menu to exit.
8. In the "Flow Navigator" sidebar, click "Create Block Design." Click "OK" in the menu that opens.
9. On the right side of the window you should see a message "This design is empty. Press the "+" button to add IP. Press the button.
10. Search up the "Comm" IP, then add it.
11. To the right of the diagram you should see a "Sources" window with a file explorer interface. Expand "Simulation Sources", then "sim_1" inside of it. Right click "pipeline" (which should be displayed in bold), then click "Add module to block design." 
12. In the diagram, use the mouse to draw a connection between the out1 port of the pipeline and the in1 port of the comm component.
13. Do the same for the out2 and in2 port.

#### [3] Add Zynq PS Module

The procedure for adding the Zynq PS module is the same as adding the "comm" IP into the block diagram. Go through the same process as above, but search "zynq" instead of "comm". The PS stands for "Processing System," which is where you run the Jupyter notebook that communicates with the RISC-V processor through AXI-Lite.

At this point, you should get a prompt at the top of the diagram window asking to autoconnect the components in the block diagram. Click "Run Connection Automation" and select all modules, then click OK.

If any clock or reset signal connections are missing, you can connect them manually. The final output should look like the following:
<img src="figs/final_block_design.png" alt="Diagram of the final block design with all connections put in. A table of the connections required is below.">

A detailed table of the required connections is shown below. If your design is not working, consult this table to make sure all connections are present.
| Source Block | Source Port | Destination Block | Destination Port |
|---|---|---|---|
| `processing_system7_0` | `DDR` | External | `DDR` |
| `processing_system7_0` | `FIXED_IO` | External | `FIXED_IO` |
| `processing_system7_0` | `M_AXI_GP0` | `ps7_0_axi_periph` | `S00_AXI` |
| `ps7_0_axi_periph` | `M00_AXI` | `comm_0` | `s_axi_control` |
| `processing_system7_0` | `FCLK_CLK0` | `processing_system7_0` | `M_AXI_GP0_ACLK` |
| `processing_system7_0` | `FCLK_CLK0` | `rst_ps7_0_100M` | `slowest_sync_clk` |
| `processing_system7_0` | `FCLK_CLK0` | `ps7_0_axi_periph` | `ACLK` |
| `processing_system7_0` | `FCLK_CLK0` | `ps7_0_axi_periph` | `S00_ACLK` |
| `processing_system7_0` | `FCLK_CLK0` | `ps7_0_axi_periph` | `M00_ACLK` |
| `processing_system7_0` | `FCLK_CLK0` | `pipeline_0` | `clk` |
| `processing_system7_0` | `FCLK_CLK0` | `comm_0` | `ap_clk` |
| `processing_system7_0` | `FCLK_RESET0_N` | `rst_ps7_0_100M` | `ext_reset_in` |
| `rst_ps7_0_100M` | `peripheral_aresetn` | `ps7_0_axi_periph` | `ARESETN` |
| `rst_ps7_0_100M` | `peripheral_aresetn` | `ps7_0_axi_periph` | `S00_ARESETN` |
| `rst_ps7_0_100M` | `peripheral_aresetn` | `ps7_0_axi_periph` | `M00_ARESETN` |
| `rst_ps7_0_100M` | `peripheral_aresetn` | `pipeline_0` | `reset_n` |
| `rst_ps7_0_100M` | `peripheral_aresetn` | `comm_0` | `ap_rst_n` |
| `pipeline_0` | `out1[31:0]` | `comm_0` | `in1[31:0]` |
| `pipeline_0` | `out2[31:0]` | `comm_0` | `in2[31:0]` | 

#### [4] Create HDL wrapper 

Go to the “Sources” panel and right click on your block design (named "design_1"), then click on “Create HDL wrapper”. Click on then “Let Vivado manage wrapper and auto-update” option, then click “OK”. 

Set the design wrapper (named "design_1_wrapper") as the *top module* by right clicking it in the "Sources" panel, then clicking "Set as Top." 

#### [5] Synthesize/implementation/generate bitstreams

Go to the "Flow Navigator" panel and click "Generate Bitstream," then click "Yes" when prompted. This will generate the bitstream file.

Bitstream generation takes around 10 mins. Opening the "Design Runs" panel in the bottom of the screen, will allow you to see the progress.

#### [6] Export the bitstream

In the top left, hover over File, then Export, then click Export bitstream. If you choose a custom location for export, make sure to remember it for future reference.

#### [7] Prepare the files

Copy the following files from your Vivado project folder to the same folder:
+ `[proj_name].runs/impl_1/design_1_wrapper.bit`, or where you exported the bitstream in step [9].
+ `[proj_name].runs/impl_1/design_1_wrapper.tcl`
+ `[proj_name].gen/sources_1/bd/design_1/hw_handoff/design_1.hwh.`

The name and path may be different if you used a different block design name. All the paths are relative to the project root (where you created the Vivado project.

Make sure you rename all three files to share the same base name (e.g. riscv.bit, riscv.tcl, riscv.hwh).

### Step-3: Deploy and Verify on the Pynq Board

Follow the current [CS3220 PYNQ Board Access Guide](https://docs.google.com/document/d/1Vgq4hqg2PBhlwCA1yLPD7siiIVJK4tD1NS8vMTlKJ7w/edit?tab=t.0). Choose either of the methods below; option A is recommended:

**Option A — Jupyter Notebook:** Upload the matching `riscv.bit`, `riscv.hwh`, and `riscv.tcl` files and [riscv_test.ipynb](riscv_test.ipynb) to the same PYNQ directory. Load the overlay and execute the notebook cells.

**Option B — SSH / Python:** Connect to the GT VPN, then obtain a PYNQ board through Slurm:

```bash
ssh <GT_USERNAME>@fry.cc.gatech.edu
srun -p techfee -C pynq -N 1 --mem=200M --pty /bin/bash -l
sudo -s
source /usr/local/share/pynq-venv/bin/activate
python riscv_test.py
```

Transfer the matching `.bit`, `.hwh`, `.tcl`, and [riscv_test.py](riscv_test.py) to the allocated board and run the script from the same directory. If your board allocation or permissions prevent execution, contact the course staff or IT.

**Verification:** In the provided design, offset `0x20` reads `out1` (cycle count) and `0x30` reads `out2` (register `x10`). `out1` should change as cycles advance; `out2` shows the current value stored in `x10`. Capture **one screenshot** of the actual notebook or terminal output and briefly explain the observed values. The Student ID last-digit requirement applies to **Part 2**, not Part 1.

## Task 2: Dispatch Instructions to Your Processor with AXI Lite

In Part 1, you learned to add output ports to your RISC-V processor and read values using AXI-Lite. Real-world applications often require both reading outputs and sending inputs to the processor. In Part 2, you will:

1. Add an input port to your RISC-V processor.;
2. Dispatch instructions to your processor and verify the execution results.

### Step 1: Revise Your Code

Similar to Step 2 in Part 1, you will begin by adding a 32-bit input port to [pipeline.v](pipeline.v). Give it a reasonable name such as `in1`. Next, assign this input value to `inst_FE` in [fe_stage.v](fe_stage.v). This allows the processor to read data from this input port and parse it as instructions.

### Step 2: Bitstream Generation

The bitstream generation process for the revised RISC-V design mirrors that of Step 2 in Part 1. The only difference is that you now need to connect the newly added input port to the communication adapter.

### Step 3: Deploy and Verify on the Pynq Board

Generate a **new, matching** `.bit`, `.hwh`, and `.tcl` set for the updated design, using a common base name (for example, `riscv2.bit`, `riscv2.hwh`, and `riscv2.tcl`). Follow the same [PYNQ Board Access Guide](https://docs.google.com/document/d/1Vgq4hqg2PBhlwCA1yLPD7siiIVJK4tD1NS8vMTlKJ7w/edit?tab=t.0) and choose **either** Jupyter with [riscv_test2.ipynb](riscv_test2.ipynb) or SSH/Python with [riscv_test2.py](riscv_test2.py), as described in Part 1. Run your test from the directory containing the matching overlay files.

### Step-4: Dispatch Instructions and Verify Your Student ID Digit

Write one or more valid RISC-V instructions through your new AXI-Lite instruction input so that **register `x10` (`out2`) equals the last decimal digit of your own GT Student ID**. You may use **any supported instruction or instruction sequence** that achieves the required result. Use this [online RISC-V assembler](https://riscvasm.lucasteske.dev/#) if needed to convert assembly to machine code.

For example, if the last digit of your ID is `7`, `addi x10, x0, 7` (machine code `0x00700513`) is one possible instruction, and the expected `out2` is `7`.

Modify the provided test notebook or Python script to write your instruction(s) to the **correct writable AXI-Lite register offset** found in your generated Vitis HLS register map, then read `out2`. The provided design uses offset `0x30` for `out2`; check the generated mapping if your adapter differs. **Writing the instruction alone is not enough:** confirm the processor actually executes it and the measured `x10` matches your required digit. Show the instruction(s), actual output, and expected digit in your verification screenshot. Do not include your complete Student ID in the screenshot or report.

## Submission Guideline

Submit **one ZIP for each part** to its corresponding Canvas assignment. The same PYNQ verification methods (Jupyter or SSH/Python) are accepted for both parts.

**Part 1 — In-Class (100 points):**

1. **One screenshot** showing the complete Vivado Block Design and its connections.
2. The three matching overlay files: `.bit`, `.hwh`, and `.tcl`.
3. **One screenshot** of the actual PYNQ Jupyter notebook or terminal output showing `out1` and `out2`.
4. A **brief explanation** of the observed cycle count and register `x10` results.

**Part 2 — Take-Home (100 points):**

1. **One screenshot** showing the complete **updated** Vivado Block Design, including the new instruction input connection.
2. The three matching **updated** overlay files: `.bit`, `.hwh`, and `.tcl`.
3. Your **modified verification script** (`.py` or `.ipynb`) that sends the instruction(s) and reads the result.
4. The **assembly instruction(s) and corresponding machine code** used in your test (include these in the report or clearly in the test script).
5. **One screenshot** showing your actual PYNQ notebook or terminal result, demonstrating that `out2` (`x10`) equals the **last digit of your own GT Student ID**.
6. A **short report** explaining which RTL, HLS communication adapter, Vivado connections, and verification code you modified, and how you confirmed successful execution. Do not include your full Student ID.
