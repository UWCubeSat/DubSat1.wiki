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

### canPacketInit
`void canWrapInit();`

#### Description:
This method initializes the MCP25625 and sets up the callback api. This is the first method to call
to use the CAN Wrapper API.

### canSendPacket
`void canSendPacket(CANPacket *packet);`

#### Description:
Sends a CANPacket over the CAN Bus.

#### Parameters:
__CANPacket *packet:__ The CAN Packet to send.

### setCANPacketRXCallback
`void setCANPacketRxCallback(void (*ReceiveCallbackArg)(CANPacket *packet));`

#### Description:
This method changes the Rx Callback function pointer when you receive a new packet
over CAN.

#### Parameters:
__(function pointer):__ the function that you want called when a packet is received.
This function needs to take in a CAN Packet pointer. This is the pointer to the packet
that was received.

### encodePacketType
`encodePacketType(PacketType *input, CANPacket* output)`

#### Description:
encodePacketType (replacing PacketType for any DBC packet type) is a function that
will convert the abstract signal with values that you understand into the bits
that will actually get sent over the CAN bus to be sent. You must initialize a
pointer to the CANPacket you want encodePacketType to populate.

#### Parameters:
__PacketType* input:__ the packet you want to encode of PacketType

__CANPacket* output:__ the CANPacket you want the encode function to encode into.

### decodePacketType
`encodePacketType(CANPacket *input, PacketType* output)`

#### Description:
decodePacketType (replacing PacketType for any DBC packet type) is a function that
will convert the representation the bits that will actually get sent over the CAN
bus of the signal to values that you would actually understand. You must initialize a
pointer to the PacketType you want decodePacketType to populate.

#### Parameters:
__CANPacket* input:__ the packet you want to decode.

__PacketType* output:__ the packet you want the decode function to decode into.