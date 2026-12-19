# ECE528_HW3

*Section I: Review Questions*

**1. The MSP432 uses the eUSCI_A modules for UART communication. Describe the function of the following registers:**

• UCAxBRW (Baud Rate Control Word) - A 16-bit register that holds the clock prescaler value. The selected clock source is divided by this value to generate the baud rate.

• UCAxMCTLW (Modulation Control Word) - Used to correct the error left over when the clock doesn't divide evenly into the baud rate. It contains the UCBRSx field (second modulation stage), the UCBRFx field (first modulation stage), and the UCOS16 bit, which enables oversampling mode.

• UCAxCTLW0 (Control Word 0) - The main configuration register of the module. It's used to select the parity, bit order, data length, number of stop bits, mode, and clock source. It also contains the UCSWRST bit, which holds the module in reset while it's being configured.

• UCAxRXBUF (Receive Buffer) - Holds the last character received from the RX line. Reading it clears the receive interrupt flag (UCRXIFG), along with the receive error bits.

• UCAxTXBUF (Transmit Buffer) - Holds the data waiting to be moved into the transmit shift register, to then be sent out on the TX line. Writing to it clears the transmit interrupt flag (UCTXIFG).

**2. What is the purpose of the UCAxSTATW status register in the UART module? Which bits indicate the following?**

The UCAxSTATW register is used to check the current state of the UART module, like if it's busy or if an error has occurred while receiving data.

• Whether the UART module is currently transmitting - UCBUSY (bit 0). It's 1 when the module is transmitting or receiving, and 0 when it's inactive.

• Whether a framing, parity, or overrun error has occurred - UCFE (bit 6) for a framing error, UCPE (bit 4) for a parity error, and UCOE (bit 5) for an overrun error. UCRXERR (bit 2) is also set when any of these errors occur.

• Whether the RX buffer contains unread data - This one isn't actually found in UCAxSTATW. It's indicated by the UCRXIFG flag (bit 0) in the UCAxIFG register, which is set when a character is received and cleared when UCAxRXBUF is read.

**3. Assume that the eUSCI_A3 module is using SMCLK as its clock source, which has a frequency of 12 MHz. Calculate the value that is needed to be written to the UCAxBRW register to configure the eUSCI_A3 module for 115200 baud.**

Without oversampling (UCOS16 = 0), the value is the clock frequency divided by the baud rate: N = 12,000,000/115,200 = 104.1667.

The register only holds the integer part, so UCA3BRW = 104, or 0x68 in hexadecimal.

The actual baud rate would then be: 12,000,000/104 = 115,384.6, which is an error of about 0.16%.

**4. (a) Write a function named UART2_Init that configures the eUSCI_A2 module for the following settings:**

• Baud Rate: 115200

• Data Length: 8 bits

• Parity: None

• Stop Bits: 1

• Bit Order: Most Significant Bit (MSB) First

• Clock Source: SMCLK (12 MHz)

• Pins: P3.2 (UCA2TXD) and P3.3 (UCA2RXD)

```c
void UART2_Init(void)
{
    // Hold the eUSCI_A2 module in reset by setting the UCSWRST bit (Bit 0)
    EUSCI_A2->CTLW0 |= 0x0001;

    // Clear every other field in the CTLW0 register. This selects:
    // No parity (UCPEN = 0), 8-bit data (UC7BIT = 0), 1 stop bit (UCSPB = 0),
    // UART mode (UCMODEx = 00b), and asynchronous mode (UCSYNC = 0)
    EUSCI_A2->CTLW0 &= ~0xFFFE;

    // Select MSB first by setting the UCMSB bit (Bit 13)
    EUSCI_A2->CTLW0 |= 0x2000;

    // Select SMCLK by writing 10b to the UCSSELx field (Bits 7 to 6)
    EUSCI_A2->CTLW0 |= 0x0080;

    // Set the baud rate: 12,000,000 / 115,200 = 104 = 0x68
    EUSCI_A2->BRW = 0x0068;

    // Disable oversampling and clear both modulation stages
    EUSCI_A2->MCTLW &= ~0xFFF1;

    // Configure P3.2 and P3.3 to use the primary module function
    P3->SEL0 |= 0x0C;
    P3->SEL1 &= ~0x0C;

    // Take the module out of reset by clearing the UCSWRST bit
    EUSCI_A2->CTLW0 &= ~0x0001;

    // Disable the UART interrupts (Bits 3 to 0)
    EUSCI_A2->IE &= ~0x000F;
}
```

**(b) Suppose that you have a main program that is transmitting data using the eUSCI_A2 module given the configuration in part (a). Draw the waveform for the UART TX data line if the main program is transmitting two bytes: 0xF1 followed by 0x55. Clearly label the start bits, data bits, and stop bits. Assume that there is a 50 ms delay between the two bytes.**

The module is configured as MSB first, so D7 is sent first. Each bit lasts 1/115,200 = 8.68 us, so one frame (1 start bit, 8 data bits, and 1 stop bit) takes about 86.8 us.

First byte: 0xF1 = 1111 0001

```
        Idle  Start    D7     D6     D5     D4     D3     D2     D1     D0    Stop   Idle
TX    ───────┐      ┌───────────────────────────┐                    ┌────────────────────
             └──────┘                           └────────────────────┘
Value    1      0      1      1      1      1      0      0      0      1      1      1
```

The TX line then stays high (idle) for the 50 ms delay.

Second byte: 0x55 = 0101 0101

```
        Idle  Start    D7     D6     D5     D4     D3     D2     D1     D0    Stop   Idle
TX    ───────┐             ┌──────┐      ┌──────┐      ┌──────┐      ┌────────────────────
             └─────────────┘      └──────┘      └──────┘      └──────┘
Value    1      0      0      1      0      1      0      1      0      1      1      1
```

**5. What is the function of the eUSCI_B module? How does SPI communication differ from UART communication in terms of:**

The eUSCI_B module is a serial communication module that supports SPI and I2C. It's used to communicate with external devices, like sensors, displays, or memory chips.

• Synchronization - SPI is synchronous, meaning both devices use the same clock signal. UART is asynchronous, with the receiver using the start bit to line itself up with the data.

• Clocking - In SPI, the controller generates the clock and sends it over the SCLK line. In UART there is no clock line, so both devices have to be configured to the same baud rate ahead of time.

• Signaling - SPI uses SCLK, MOSI, MISO, and a CS line for each peripheral. UART only uses two lines, TX and RX, and generally connects just two devices. Both are able to send and receive at the same time.

• Data Framing - UART adds a start bit, an optional parity bit, and one or two stop bits to each character. SPI doesn't add any extra bits, with the CS line marking the beginning and end of a transfer instead.

**6. (a) Explain the role of the following SPI signals:**

• SCLK - The serial clock, generated by the controller. It sets when each bit is shifted out and when it's sampled.

• CS - Chip select, used by the controller to choose which peripheral to communicate with. It's usually active low.

• MISO - Master In Slave Out, carries data from the peripheral to the controller.

• MOSI - Master Out Slave In, carries data from the controller to the peripheral.

**(b) What happens if multiple SPI peripheral devices have their CS line asserted simultaneously on the MSP432?**

All of the selected peripherals would respond at the same time. Each one would receive the same data from the MOSI line, and they would all try to drive the shared MISO line at once. If one drives it high while another drives it low, this results in bus contention, so the data the MSP432 reads would be corrupted. It can also cause excess current to flow between the outputs, which could damage the devices. Due to this, only one CS line should be asserted at a time when reading data.

**7. (a) Briefly describe the function of the UCBxCTLW0 (Control Word 0) register from the eUSCI_B module.**

The UCBxCTLW0 register is the main configuration register of the eUSCI_B module. In SPI mode, it's used to select the clock phase and polarity, bit order, data length, master or slave mode, 3-wire or 4-wire SPI, and the clock source. It also contains the UCSWRST bit, which holds the module in reset while it's being configured.

**(b) Which bits need to be cleared or set in the UCBxCTLW0 register to configure the SPI mode used by the eUSCI_B module? Provide a description of each bit.**

The SPI mode is configured using the following two bits:

• UCCKPH (Bit 15) - Clock phase select. When 0, data is changed on the first clock edge and captured on the following edge. When 1, data is captured on the first clock edge and changed on the following edge. This is the opposite of the usual CPHA bit, so UCCKPH = NOT CPHA.

• UCCKPL (Bit 14) - Clock polarity select. When 0, the clock is low when inactive. When 1, the clock is high when inactive. This is the same as CPOL.

| SPI Mode | CPOL | CPHA | UCCKPL | UCCKPH |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 2 | 1 | 0 | 1 | 1 |
| 3 | 1 | 1 | 1 | 0 |

The UCSYNC bit (Bit 8) must also be set to select synchronous mode, along with the UCMODEx field (Bits 10 to 9) being 00b for 3-wire SPI.

**(c) Which field in the UCBxCTLW0 register selects the clock source used by the eUSCI_B module? Provide the values used and the corresponding clock sources.**

The UCSSELx field (Bits 7 to 6) selects the clock source. In SPI mode, the values are:

• 00b - Reserved

• 01b - ACLK

• 10b - SMCLK

• 11b - SMCLK

**8. (a) Write a function named EUSCI_B0_SPI_Init that configures the eUSCI_B0 module for SPI communication with the following settings:**

• SPI Mode: 0

• Data Length: 8 bits

• Bit Order: Most Significant Bit (MSB) First

• Clock Source: SMCLK (12 MHz)

• SPI Clock Frequency: 1 MHz

• SPI format: 3-wire SPI

• SPI Pins: P1.5 (SCLK), P1.6 (MOSI), P1.7 (MISO), and P9.0 (Active Low Chip Select, GPIO)

The clock divider needed is: 12 MHz/1 MHz = 12, or 0x0C.

```c
void EUSCI_B0_SPI_Init(void)
{
    // Hold the eUSCI_B0 module in reset by setting the UCSWRST bit (Bit 0)
    EUSCI_B0->CTLW0 |= 0x0001;

    // Clear every other field in the CTLW0 register. This selects:
    // Clock low when inactive (UCCKPL = 0), 8-bit data (UC7BIT = 0),
    // and 3-wire SPI (UCMODEx = 00b)
    EUSCI_B0->CTLW0 &= ~0xFFFE;

    // Set the UCCKPH bit (Bit 15). With UCCKPL = 0, this selects SPI Mode 0
    EUSCI_B0->CTLW0 |= 0x8000;

    // Select MSB first by setting the UCMSB bit (Bit 13)
    EUSCI_B0->CTLW0 |= 0x2000;

    // Select master mode by setting the UCMST bit (Bit 11)
    EUSCI_B0->CTLW0 |= 0x0800;

    // Select synchronous mode by setting the UCSYNC bit (Bit 8)
    EUSCI_B0->CTLW0 |= 0x0100;

    // Select SMCLK by writing 10b to the UCSSELx field (Bits 7 to 6)
    EUSCI_B0->CTLW0 |= 0x0080;

    // Set the SPI clock: 12 MHz / 12 = 1 MHz
    EUSCI_B0->BRW = 0x000C;

    // Configure P1.5, P1.6, and P1.7 to use the primary module function
    P1->SEL0 |= 0xE0;
    P1->SEL1 &= ~0xE0;

    // Configure P9.0 as a GPIO output, used as the chip select
    P9->SEL0 &= ~0x01;
    P9->SEL1 &= ~0x01;

    // Set P9.0 high first, so that the peripheral starts off as not selected
    P9->OUT |= 0x01;
    P9->DIR |= 0x01;

    // Take the module out of reset by clearing the UCSWRST bit
    EUSCI_B0->CTLW0 &= ~0x0001;

    // Disable the SPI transmit and receive interrupts (Bits 1 to 0)
    EUSCI_B0->IE &= ~0x0003;
}
```

**(b) If a main program transmits one byte with a value of 0x57, draw the waveforms for the Chip Select (Active Low), SCLK, and MOSI.**

0x57 = 0101 0111, with D7 being sent first. In SPI Mode 0, SCLK is low when idle, MOSI is sampled on the rising edge, and it changes on the falling edge. Each bit lasts 1 us at 1 MHz.

```
                D7    D6    D5    D4    D3    D2    D1    D0
CS    ────┐                                                       ┌───
          └───────────────────────────────────────────────────────┘

SCLK             ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐  ┌──┐
      ───────────┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └──┘  └───────

MOSI                ┌─────┐     ┌─────┐     ┌─────────────────────────
      ──────────────┘     └─────┘     └─────┘

Value           0     1     0     1     0     1     1     1
```

The value of MOSI before D7 and after D0 doesn't matter, since there are no clock edges for it to be sampled on.
