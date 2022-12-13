## Burst type
The AXI protocol defines three burst types:

### FIXED
In a fixed burst:

* The address is the same for every transfer in the burst.

* The byte lanes that are valid are constant for all beats in the burst. However, within those byte lanes, the actual bytes that have WSTRB asserted can differ for each beat in the burst.

* This burst type is used for repeated accesses to the same location such as when loading or emptying a FIFO.

### INCR
Incrementing. In an incrementing burst, the address for each transfer in the burst is an increment of the address for the previous transfer. The increment value depends on the size of the transfer. For example, the address for each transfer in a burst with a size of four bytes is the previous address plus four.

This burst type is used for accesses to normal sequential memory.

### WRAP
A wrapping burst is similar to an incrementing burst, except that the address wraps around to a lower address if an upper address limit is reached.

The following restrictions apply to wrapping bursts:

* the start address must be aligned to the size of each transfer

* the length of the burst must be 2, 4, 8, or 16 transfers.

Calculation of a wrapping boundary is:  

1. **Lower wrap boundary**= start_address - (start_address % total transaction size)  
     
2. **Upper wrap boundary**=  Lower wrap boundary + total transaction size.  

   [here total transaction size = (beat length * size)]  

Then the address wraps round to the wrap boundary.

### The burst type is specified by:

* **ARBURST[1:0]**, for read transfers

* **AWBURST[1:0]**, for write transfers.

The below table shows the **AxBURST** signal encoding. Here **AxBURST**indicates **ARBURST** or **AWBURST**.  

**Table:**    

|**AxBURST[1:0]** | **Burst type**|
|:--|:---------------------- |
|0b00|FIXED|
|0b01|INCR|
|0b10|WRAP|




