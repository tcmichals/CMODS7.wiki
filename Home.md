Welcome to the CMODS7 wiki!

The goal of this project is to provide example on how to use AXI Stream with Microblaze and DMA Xilinx IP.

The main use of this project axi_dma_stream_microblaze, is to provide I/O to Linux based OrangePI Flight controller using BetaFlight.  The interface to the OrangePI is High Speed USB interface face using CDC Serial.  The main object is to provide low latecy interface for the following I/O:
* DSHOT150 (Motor control)
* PWM decode for RC transmitter
* LED interface for LED 0, LED 1
^ LED bar for more descriptive details

At this time the Micrbloze is processing the the commands sent from FC, using AXI stream, the protocol must be decoded, validate CRC then process command.  For TX, the encoding and decoding is done in the FPGA.  This allows to reduce the processor overhead.  As more time allows, the RX AXI Stream will have a decoder, CRC validation.  The next step will to be remove the processor and the FPGA will process the packets. 
At this time the TX/RX speed is 5Mbps total, or 2.5Mbps round trip.  The serial link is configured for 12Mpbs for RX/TX so there is plenty of room from improvement.
