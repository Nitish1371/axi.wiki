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

### 4kb boundary

https://www.linkedin.com/pulse/constraint-axi-4kb-boundary-mohamed-irsath-i-auunc

### write interleaving.

### 
