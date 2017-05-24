# DubSat1 CAN Package [OUT OF DATE]
This package allows communication over the CAN bus on DUBSAT1.

## Description
Describe in high-level how this package works

## API
### methods:
Type  | Method and Description
------------- | -------------
void  |  canInit: Initializes the CAN controller and transceiver
uint8_t  |  canTransmit: Transmits on CAN
uint8_t  |  readRxReg: Reads the Recieve Register
uint8_t  |  loadTxBuf: Loads the Transmit Buffer
uint8_t  |  setRegister: Sets a Register
uint8_t  |  readRegister: Reads a Register
uint8_t  |  bitmodify: Modifies a bit
uint8_t  |  requestToSend: Requests to Send
uint8_t  |  readStatus: Read a Status
uint8_t  |  readRXStatus: Read a Receive Status
void     | setReceiveCallback: Sets the behavior for when a message is received

### canInit
`void canInit()`

#### Description:
This method initializes the MCP25625, finishes operations in
configuration mode, and sets the operation mode to normal mode.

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

#### setReceiveCallback
`void setReceiveCallback((void (*ReceiveCallbackArg)(uint8_t, uint8_t*))`

#### Description:
This method sets the method to run when a the receive buffer is filled with
data.

#### Parameters:
__void \*ReceiveCallbackArg(uint8_t, uint8_t\*)__: A function pointer to a method
that takes in the length of the array and the pointer to the array. 

##### Wiring:
MSP430FR5994    | MCP25625     | Name
------------- | ------------- | -------------
5V              |    5V           | n/a
P5.2            |    SCK          | CLK
3V3             |    3V3          | n/a
GND             |    GND (left)   | n/a    
P5.0            |    SDI          | SIMO
P5.1            |    SDO          | SOMI
P8.0            |    CS           |



#### Transmit and Receieve Interrupts
MCP25625 Datasheet pg 26
CANINTE (Interrupt Enable pg 49)
CANINTF (Interrupt Flag pg 50)
- When transmit interrupt is enabled (TXnIE in CANINTE reg) an interrupt will
  be generated on the INT pin once the associated transmit buffer becomes empty.
  
 Questions: It says it sets the PIN, which means is that physically detected or detected
 in software?