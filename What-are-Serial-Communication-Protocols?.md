# What is serial communication?
Serial communication is a method of transmitting data between two or more devices over a serial interface, where data is sent one bit at a time sequentially over a single communication line. It is a means to communicate between transmitting and receiving devices either physically through wires or wirelessly. While it can be done in either way, the transmission of data remains the same sequentially, one bit at a time, over a communication channel. In this article we will be going over different types of serial communication protocols, the advantages and disadvantages to them, and the main purpose of the serial communication protocol. 

# Synchronous vs. Asynchronous Communication
Under the umbrella of serial communication there are two primary forms on how the timing of data gets transmitted. These two forms are know as synchronous and asynchronous communication. Synchronous communication is when data is governed by a shared clock and allows the devices that are interfacing with each other to send and receive data when the clock signal arrives. Examples of serial synchronous communication protocols involve Serial Peripheral Interface (SPI), I2C (Inter-Integrated Circuit), and High-Level Data Link Control (HDLC). Asynchronous communication is when the timing of when data gets transmitted between devices is not dependent on a clock. Each byte of data is framed by start and stop bits to differentiate the beginning and end of a piece of data. Examples of asynchronous communication involve Universal Asynchronous Receiver-Transmitter (UART), Musical Instrument Digital Interface (MIDI), and RS-485. 
![image](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/69992477/ae492323-89ed-413b-91c2-6de54e4ae5bf)


# Transmission Modes in Serial Communication
Transmission modes in serial communication refer to the direction of data flow between communicating devices. In serial communication there are three types of modes Simplex Method, Half Duplex Method, Full Duplex Method. Simplex transmission is a one way direction of data transmission where one device only receives data and the other device only transmits data. An example of this can be between a sensor and a monitoring device where the sensor only transmits data and the monitoring device only receives the data not transmitting anything back to the sensor. Half Duplex transmission data can flow in both directions, but not simultaneously. Devices can either transmit or receive at any given time, but not both simultaneously. An example of this can be seen with walkie talkies. Full Duplex transmission data flows simultaneously in both directions between the sender and receiver. Devices can transmit and receive data simultaneously. This can be seen in our phones where both devices can send an receive data and can both do it at the same time.
![image](https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/assets/69992477/dfa6a02c-47fc-4f4b-9498-da16db53cc67)

# Common Serial Communication Protocols
Now that we've established what serial communication is and the two sub categories a type of communication protocol can fall under, we'll be going into more detail how exactly each communication protocol works and the advantages and disadvantages to each one.

### SPI
SPI communication falls under the category of full duplex transmission under synchronization with a clock. Data can flow simultaneously in both directions between the master and slave devices. This means that during SPI communication, the master device can transmit data to the slave devices on the MOSI (Master Out Slave In) line while receiving data from the slave device on the MISO (Master In Slave Out) line. works and its advantages and disadvantages. MISO, MOSI, SCK and SS. This can be configured as either master or slave.

### UART

### I2C

### RS232

### USB

### 1-Wire

### SATA