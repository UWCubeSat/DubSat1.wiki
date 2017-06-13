# DubSat1 SPI Package
This is the University of Washington CubeSat Club's SPI Library for the MSP430FR5994.

## Description
The SPI Library operates by first initializing the SPI bus, then calling spiTranscieve
with a write buffer (an array) and a read buffer (they can be the same buffer.) Calling
spiTranscieve will send bytes in the buffer one at a time, and record the response bytes
(if any) into the receive buffer. To receive information, keep sending zeros after your
message and the bytes will go into the receive buffer, up to the length you give.

## API
### methods:
Type  | Method and Description
------------- | -------------
void  |  spiInit: Initializes the SPI bus
void  |  spiTransceive: reads/writes to/from SPI bus using buffers

### spiInit
`void spiInit(uint8_t csPins)`
 
#### Description:
This method initializes the SPI bus using eUSCI B1

#### Parameters:
__uint8_t* csPins:__ The CS pins you want to enable. 0x01 for CS1,
0x02 for CS2, and 0x04 for CS3, or a bitwise OR combination for
any combination of them.

__Pins:__
* P5.0: UCB1SIMO
* P5.1: UCB1SOMI
* P5.2: UCB1CLK
* P5.3, P4.4, P4.5: CS1, CS2, CS3 respectively

#### Parameters:
__uint16_t csPin:__ Which CS Pins will you be using (8.x) where x is csPin bit.
You should pass BIT0 | BIT1 | BIT2... for 8.0, 8.1 and 8.2...

### spiTransceive
`void spiTransceive(uint8_t *pTxBuf, uint8_t *pRxBuf, size_t num, uint8_t csPin)`

#### Description:
This method writes *num* bytes from a buffer *pTxBuf* to the
SPI bus using 4 Wire SPI Mode. It will store the bytes received
during the write sequence to another client provided buffer,
*pRxBuf*. The pRxBuf must be at least *num* bytes, and it will
fill *num* bytes of data. Bits are transmitted on the rising edge
of the CLK clock.

__Clock pin frequency:__ 1MHz

__Delay between bytes:__ 17μs (Subject to change)

#### Parameters:
__uint8_t* pTxBuf:__ A pointer to the transmit buffer.
This can actually be the same buffer as the receive
buffer, which can be used if you no longer need the data
in the tx buffer.
IMPORTANT: THE pTxBuf MUST BE AT LEAST *num* BYTES

__uint8_t* pRxBuf:__ A pointer to the receive buffer.
This can actually be the same buffer as the transmit
buffer, which can be used if you no longer need the data
in the tx buffer.
IMPORTANT: THE pRxBuf MUST BE AT LEAST *num* BYTES

__size_t num:__ Size of the transmit buffer in bytes.

__uint8_t* csPins:__ The CS pin you want to go low for transmit.
0x01 for CS1, 0x02 for CS2, and 0x04 for CS3.

## Code example [OBSOLETE]
This is example code that transmits 2 bytes, 0xFA and
0xCE from the transmit buffer, and receives them at
testRXData

```c
// Stop watchdog timer
WDTCTL = WDTPW | WDTHOLD;
// Transmit Buffer: MUST BE AT LEAST num BYTES
uint8_t txData[2] = {0xFA, 0xCE};
// Recieve Buffer: MUST BE AT LEAST num BYTES
uint8_t rxData[2];
//Disable high impedence mode, whatever that is... Now I know!
PM5CTL0 &= ~LOCKLPM5;
//Initialize the SPI Library
spiInit(BIT0);
//Transmit 2 bytes, fill rxData with the stuff it gets back.
spiTransceive(txData, rxData, 2, BIT0);
```