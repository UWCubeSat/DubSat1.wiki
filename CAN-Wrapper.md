# DubSat1 CAN Wrapper Interface 
This package allows communication over the CAN bus on DUBSAT1 in an un-intimidating manner.

## Description
A C library for interacting with CAN packets in an abstract manner.

## API

### structures:

#### CANPacket
```c
typedef struct CANPacket {
   uint32_t id; // Actual physical ID of the packet
   uint8_t data[8]; // Data
   uint8_t bufferNum; // Only applicable for Rx, which buffer it landed in
   uint8_t length; // Only applies to sending packets. We don't know how long incoming packets are.
} CANPacket;
```
### methods:
Type  | Method and Description
------------- | -------------
void                 |  canPacketInit: Initializes the CAN controller and transceiver
void                 |  canSend: Sets up the required registers and requests to send
void                 |  readRxReg: Reads the Recieve Register
void                 |  loadTxBuf: Loads the Transmit Buffer
struct CANPacket *   |  setRegister: Sets a Register
void uint16_t *      | setReceiveCallback: Sets the behavior for when a message is received

### canInit
`void canInit()`

#### Description:
This method initializes the MCP25625, finishes operations in
configuration mode, and sets the operation mode to normal mode.

### canSend
`uint8_t canSend(uint8_t bufNum, uint8_t* tech, uint8_t* msg)`

#### Description:
Initializes the one of the transmit buffers to transmit over
the CAN bus.

__Returns:__ 0 if success CAN_FAIL if given incorrect bufNum

#### Parameters:
__uint8_t bufNum:__ The transmit buffer to write to (0-2). 

__uint8_t* tech:__ Pointer to an array of length 5 specifying 
which values to set for TXBnSIDH, TXBnSIDL, TXBnEID8, TXBnEID0, TXBnDLC

__uint8_t* msg:__ Pointer to an array of length 8 specifying
the 8 bytes of data to send over CAN.

### setRegister
`uint8_t setRegister(uint8_t address, uint8_t value)`

#### Description:
This method writes a register to the MCP25625.

__Returns:__ 0

#### Parameters:
__uint8_t address:__ the address of the register on the MCP25625 you
want to write to.

__uint8_t value:__ the value to set the register on the MCP25625.

### readRegister
`uint8_t readRegister(uint8_t address, uint8_t* value)`

#### Description:
This method reads a register from the MCP25625.

__Returns:__ 0

#### Parameters:
__uint8_t address:__ the address of the register on the MCP25625 you
want to read from.

__uint8_t* value:__ the pointer to store the value read from the register.

### setReceiveCallback0
`void setReceiveCallback0((void (*ReceiveCallbackArg)(uint8_t, uint8_t*))`

#### Description:
This method sets the method to run when a the receive 0 buffer is filled with
data.

#### Parameters:
__void \*ReceiveCallbackArg(uint8_t, uint8_t\*)__: A function pointer to a method
that takes in the length of the array and the pointer to the array. 

### setReceiveCallback1
`void setReceiveCallback1((void (*ReceiveCallbackArg)(uint8_t, uint8_t*))`

#### Description:
This method sets the method to run when a the receive 1 buffer is filled with
data.

#### Parameters:
__void \*ReceiveCallbackArg(uint8_t, uint8_t\*)__: A function pointer to a method
that takes in the length of the array and the pointer to the array. 