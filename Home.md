### out of order transaction

it means when we sent multiple transaction with different -2 ID then may be slave get this transaction in different order this is known as out of order.

exm-
master 
A,B,C,D

slave get 
B,C,A,D;

### Multiple outstanding addresses

AXI allows for multiple outstanding addresses. This means that a master can issue transactions
without waiting for earlier transactions to complete. This can improve system performance
because it enables parallel processing of transactions.

### unaligned data transfer.

https://www.linkedin.com/pulse/axi-unaligned-transfer-nandagopal-p-j/

an unaligned transfer refers to a data transfer operation where the address or data is not aligned to the natural boundary for the bus width or data size.

**Aligned Transfer**: 
The address of the data is aligned with the size of the data being transferred. For example, if you're transferring 32-bit data, the address must be a multiple of 4 (0x00, 0x04, 0x08, etc.).

**Unaligned Transfer**: 
The address of the data is not aligned to the expected boundary. For instance, if you're transferring 32-bit data, the address might be 0x01, 0x03, 0x05, etc. In this case, the data transfer crosses boundaries, meaning that the starting address isn't a multiple of the data size (in the case of a 32-bit transfer, it's not a multiple of 4).

Let's go through an example of an unaligned transfer in AXI for a 32-bit value. This example will illustrate how AXI handles a 32-bit data transfer where the starting address is not aligned to a 4-byte boundary, which is required for 32-bit data.

**Problem Setup:**

Data Width: 32 bits (4 bytes)
Starting Address: 0x1003 (which is unaligned for 32-bit transfers)
Data to be Transferred: A 32-bit (4-byte) value, let's say 0xAABBCCDD

**Why is this unaligned?**

For a 32-bit data transfer, the starting address must be aligned to a multiple of 4 (because 32 bits = 4 bytes). In this case, 0x1003 is not a multiple of 4 (because 0x1003 mod 4 = 3), so the starting address is unaligned.

**AXI Transfer Process for Unaligned Address:**
Since AXI can support unaligned transfers, the protocol will handle this by splitting the transfer into two 16-bit (2-byte) chunks, which are aligned to a 16-bit boundary. Here’s how this would play out:

**First Burst:**

AXI will first transfer the first 2 bytes starting from 0x1000, which is aligned to a 16-bit boundary.
The first chunk of data (the least significant 2 bytes of 0xAABBCCDD, which is 0xCCDD), will be transferred from address 0x1000 to 0x1001.

**Second Burst**:

The second burst will transfer the remaining 2 bytes from 0x1002 (aligned to a 16-bit boundary).
This will transfer the upper 2 bytes of 0xAABBCCDD (i.e., 0xAABB) from address 0x1002 to 0x1003.

**Final Reassembly:**

After both 16-bit transfers, the receiver (memory or device) will have the complete 32-bit value 0xAABBCCDD.
The data is reassembled from the two 16-bit chunks (0xAABB and 0xCCDD) to form the complete 32-bit value.

### 4kb boundary

https://www.linkedin.com/pulse/constraint-axi-4kb-boundary-mohamed-irsath-i-auunc

### Response signal

![image](https://github.com/user-attachments/assets/f98db2d5-bfb1-4c5b-bffa-975d0c827a0b)

### write interleaving.

### what is exclusive access and how the master known it is exclusive access.

**Key Clarifications**:
In AXI, exclusive access and LOCK are related but distinct concepts.

Exclusive Access in AXI refers to a transaction where the master wants to ensure that the data being read or written is done atomically, typically without any interference from other masters. However, it doesn't necessarily mean only one master can access the slave—it means that the current master has exclusive access to modify or read specific data from the slave, without interference during the critical part of the transaction.

**LOCK Signal**:

The LOCK signal is used to signal that a transaction is exclusive.
When a master asserts the LOCK signal (with LOCK = 1), it indicates that the current transaction must be atomic and exclusive.
But important distinction: exclusive access does not mean that no other masters can access the slave at all; it only means that no other transactions will be allowed to modify the same address while the exclusive transaction is in progress.

**More Detail on AXI Exclusive Access:**
**Exclusive Read/Write:**

When a master performs an exclusive read or exclusive write (asserting LOCK = 1), the master is requesting the slave to ensure that no other master can modify the same address during this transaction.
The exclusive transaction is designed to read the data at the address and possibly return a modified value (for write), ensuring that other masters cannot change the data at that address during this time.

**Impact of LOCK on Other Masters:**

Other Masters Can Still Access the Slave: While LOCK = 1 indicates that the transaction is exclusive for the current master on a specific address, it does not prevent other masters from accessing the slave entirely.

What it actually means is that other masters cannot perform operations (such as read or write) on the same address while the exclusive transaction is ongoing.
The key concept here is that exclusive access applies to a specific address. Other masters may access other addresses on the slave, but if an address is being exclusively accessed, no other master can access that specific address during the exclusive transaction.

**AXI Protocol Example:**

Master A asserts LOCK = 1 and reads from address 0x1000 (exclusive read). This means that Master B or any other master cannot read or write to 0x1000 while Master A's exclusive transaction is in progress.
However, Master B can still access other addresses, like 0x2000, during Master A's exclusive transaction.
Response to Exclusive Access:

If an exclusive transaction is performed, and another master tries to access the same address, the slave will prevent that access, typically by returning a response indicating failure (like SLVERR).
The slave may return an Exclusive Access Response, which is typically a valid response indicating that the exclusive transaction was completed successfully.

**Master's Awareness:**

A master knows that it's performing an exclusive access transaction by asserting the LOCK signal. It is the slave's responsibility to enforce the atomicity and exclusivity of that transaction.
If another master attempts to access the same address during the exclusive transaction, the slave will block that access and indicate the conflict by sending an error response.

**How the Master Knows It Is Performing Exclusive Access:**
Assert the LOCK signal: When the master drives the LOCK = 1, it is requesting exclusive access for the specific address it is reading or writing.
The slave then enforces the exclusivity and ensures that no other masters can interfere with that address during the exclusive transaction.

**Corrected Understanding of "Exclusive Access" and Multiple Masters:**
**Multiple Masters Accessing the Slave:**

Multiple masters can access the slave, but the exclusivity is only for the specific address that the exclusive transaction is targeting.
If a master asserts LOCK for a specific address (e.g., 0x1000), other masters cannot access that specific address during the exclusive operation.
However, other masters can still access different addresses on the same slave during the exclusive transaction.

**LOCK's Role:**

LOCK = 1 indicates that the current transaction should be exclusive.
Other masters are allowed to access different addresses, but they cannot access the address being exclusively read or written by the master with LOCK = 1.
**Example Scenario:**
Master A performs an exclusive read on 0x1000 (asserts LOCK = 1).

Master A has exclusive access to 0x1000. During this time, no other master can read or write to 0x1000.
Master B tries to perform a read/write to 0x1000 while Master A's exclusive read is in progress.

Master B's transaction will be blocked by the slave because it is attempting to access the same address (0x1000) that is being exclusively accessed by Master A.
However, Master B can still access other addresses, like 0x2000, and will not be blocked.

**Conclusion:**
Exclusive access in AXI means that no other master can access the same address while a master has locked that address for an exclusive transaction.
Other masters can still access different addresses on the same slave while an exclusive transaction is ongoing.

### BURST TYPE-

The burst type is specified by:
• ARBURST[1:0], for read transfers
• AWBURST[1:0], for write transfers.
In this specification, AxBURST indicates ARBURST or AWBURST.

**FIXED**
 In a fixed burst:
• The address is the same for every transfer in the burst
Fixed byte lanes only defined by start address and size.

**INCR**
Incrementing burst.
The slave increments the address for each transfer in the burst from the address for the previous transfer. The incremental value depends on the size of the transfer, as defined by the AxSIZE attribute.
--- Unaligned transfers are supported.

**WRAP **
A wrapping burst is similar to an incrementing burst, except that the address wraps around to a lower
address if an upper address limit is reached.
The following restrictions apply to wrapping bursts:
• the start address must be aligned to the size of each transfer
• the length of the burst must be 2, 4, 8, or 16 transfers

### Access permissions 

AXI provides access permissions signals that can be used to protect against illegal transactions:
• ARPROT[2:0] defines the access permissions for read accesses
• AWPROT[2:0] defines the access permissions for write accesses.
The term AxPROT refers collectively to the ARPROT and AWPROT signals.

• AxPROT[0] (P) identifies an access as unprivileged or privileged:
o 1 indicates privileged access.
o 0 indicates unprivileged access.
Although some processors support multiple levels of privilege, the only distinction that AXI can
provide is between privileged and unprivileged access.

• AxPROT[1] (NS) identifies an access as Secure or Non-secure:
o 1 indicates a Non-secure transaction.
o 0 indicates a Secure transaction.
Ex- When secure/NS master try to access the S/NS slave at that time AXPROT[1] is use to S/NS the master .

• AxPROT[2] (I) indicates whether the transaction is an instruction access or a data access:
o 1 indicates an instruction access.
o 0 indicates a data access.