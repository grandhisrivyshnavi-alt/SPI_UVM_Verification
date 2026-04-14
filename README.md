
# 🔌 APB Based SPI Master – UVM Verification

## 📌 Overview

This project implements a **UVM-based verification environment** for an **APB-based SPI Master Core**.
The testbench validates communication between the **APB control interface** and **SPI data interface** using a structured and reusable UVM architecture.


## 🏗️ Testbench Architecture

![TB Architecture](spi_tb_architecture.png)

The architecture is divided into:

### 🔹 Test Layer

* `spi_apb_test`
* Configures environment using `uvm_config_db`
* Calls `uvm_top.print_topology()`

### 🔹 Environment Layer

* `spi_apb_env`

  * APB Agent
  * SPI Agent
  * Scoreboard

## 📡 SPI Core Pin Diagram

![SPI Pin Diagram](pin_diagram.png)
### APB Interface

* Inputs: `PCLK`, `PRESETn`, `PSEL`, `PENABLE`, `PWRITE`, `PADDR`, `PWDATA`
* Outputs: `PRDATA`, `PREADY`, `PSLVERR`

### SPI Interface

* `SCLK`, `SS`, `MOSI`, `MISO`
* `SPI_INPT_REQ`


## 🔁 UVM Component Hierarchy (Actual Topology Output)

Below is the **topology printed during simulation**:

```text
UVM testbench topology:
--------------------------------------------------------------------
Name                         Type                        
--------------------------------------------------------------------
uvm_test_top                 spi_apb_test                
  envh                       spi_apb_env                 
    apb_agnth                apb_agt_top                 
      apb_agth               apb_agent                   
        apb_driver           apb_driver                  
        apb_monh             apb_monitor                 
        apb_sequencer        apb_sequencer               
    sbh                      spi_apb_sb                  
      fifo_apb               uvm_tlm_analysis_fifo       
      fifo_spi               uvm_tlm_analysis_fifo       
    spi_agnth                spi_agt_top                 
      spi_agth               spi_agent                   
        spi_driver           spi_driver                  
        spi_monh             spi_monitor                 
        spi_sequencer        spi_sequencer               
--------------------------------------------------------------------
```

### 🔍 Key Observations

* Both **APB and SPI agents are active**
* Each agent contains:

  * Driver
  * Monitor
  * Sequencer
* Scoreboard uses:

  * `fifo_apb`
  * `fifo_spi`
* Proper **TLM connections** between monitors and scoreboard


## 🔄 Data Flow

1. APB driver sends configuration transactions to DUT
2. SPI driver handles serial communication
3. Monitors capture activity from both interfaces
4. Data is sent to scoreboard via TLM FIFOs
5. Scoreboard checks correctness of SPI output against APB input


## 📦 Project Structure

```
spi_apb_uvm/
│
├── apb/
├── spi/
├── env/
├── test/
├── interfaces/
├── top.sv
├── spi_apb_pkg.sv
└── README.md
```

## ⚙️ Key Features

* ✔️ Dual-agent UVM architecture (APB + SPI)
* ✔️ Configurable agents (active/passive)
* ✔️ Scoreboard with TLM FIFO
* ✔️ Topology visualization using UVM
* ✔️ Clean separation of control and data paths
* ✔️ Reusable verification components


## 🧠 Important Classes

### APB

* `apb_xtn`
* `apb_driver`
* `apb_monitor`
* `apb_sequencer`
* `apb_agent`

### SPI

* `spi_xtn`
* `spi_driver`
* `spi_monitor`
* `spi_sequencer`
* `spi_agent`

### Environment

* `spi_apb_env`
* `spi_apb_env_config`
* `spi_apb_sb`

### Test

* `spi_apb_test`


## 📊 Output

* ✔️ UVM topology print (shown above)
* ✔️ Transaction logs (`do_print`)
* ✔️ Scoreboard comparisons


## 🚀 Future Enhancements

* Functional coverage
* Assertions (SVA)
* Virtual sequencer implementation
* Error injection scenarios
* Regression scripts


## 🏁 Conclusion

This project demonstrates a **complete UVM verification flow** for an APB-based SPI Master. The topology confirms correct hierarchical construction and connectivity, making the testbench scalable, reusable, and aligned with industry practices.
