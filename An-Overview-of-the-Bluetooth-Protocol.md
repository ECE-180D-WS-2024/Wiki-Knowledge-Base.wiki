# An Overview of the Bluetooth Protocol

## Introduction

Bluetooth [[1](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/)] is a technology which utilizes a lower power radio stream to transmit information across several channels in the 2.4 GHz frequency band. Designed to allow direct point-to-point communication between two nodes without an intermediary network, bluetooth is ideal for quick data transfer over short distances. This characteristic is a driving factor for bluetooth's killer application, audio transmission. There are two distinct versions of bluetooth, Bluetooth Classic and Bluetooth Low Energy [[2](https://www.intel.com/content/www/us/en/products/docs/wireless/how-does-bluetooth-work.html)]. Bluetooth Classic is the preferred choice for applications which require continuous data transfers, such as listening to music on wireless headphones. Bluetooth Low Energy on the other hand is ideal for bursty traffic. This makes Bluetooth Low Energy an especially good fit in IoT devices, as it minimizes energy costs while providing the limited communication functionality necessary for such devices. For the remainder of this article, we will focus our discussion on Bluetooth Classic although many of the data transmission principles are identical to Bluetooth Low Energy. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/mfiorell/Bluetooth_Technology_Overview_Graphic.png"/>

Figure 1: Overview of Bluetooth Technologies [[1](https://www.bluetooth.com/learn-about-bluetooth/tech-overview/)]

## Transmission of Data

At its lowest level, bluetooth transmits data from one endpoint to another using radio waves as a carrier for digital information. Typically, information is encoded in radio waves according to one of three methods: amplitude modulation, frequency modulation, or phase modulation. Each of these techniques vary the wave property corresponding to their namesake to represent 1’s and 0’s. Bluetooth uses a version of frequency modulation called Gaussian Frequency Shift Keying (GFSK) [[3](https://www.bluetooth.com/blog/how-bluetooth-technology-creates-reliability-from-unreliable-foundations/#:~:text=Bluetooth%C2%AE%20technology%20uses%20a,of%20either%20zero%20or%20one)]. This technique works by selecting a carrier frequency and then shifting it up or down by a set frequency offset to represent a 1 or a 0. The gaussian aspect refers to a filter layer present in bluetooth which smooths out frequency transitions in order to reduce the impact of noise.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/mfiorell/FM_bluetooth.png"/>

Figure 2: Frequency Modulation to Represent Digital Data [[8](https://www.everythingrf.com/community/what-is-gfsk-modulation#:~:text=Gaussian%20Frequency%20Shift%20Keying%20or%20GFSK%20is%20an%20extension%20of,or%20vice%2Dversa%20becomes%20smoother.)]

Bluetooth Classic provides 79 channels within the 2.4 GHz frequency band which devices can use to communicate. Each of these channels are subdivided into a lower and higher frequency to implement GFSK data transmission. The channels are further partitioned into time slots in which a packet of data may be transmitted [[4](https://www.scientificamerican.com/article/experts-how-does-bluetooth-work/)]. Once two devices are connected and communicating over bluetooth, they do not simply transmit over one channel. This would be prone to interference from nearby bluetooth connections attempting to communicate over the same channel. Consequently, bluetooth employs an adaptive version of the Frequency Hopping Spread Spectrum (FHSS) technique known as Adaptive Frequency Hopping (AFH) to avoid such interference [[5](https://www.bluetooth.com/blog/how-bluetooth-technology-uses-adaptive-frequency-hopping-to-overcome-packet-interference/)]. AFH works by having communicating devices deterministically select a channel from a set of available frequencies for their next transmission using a channel selection algorithm. This results in the devices hopping across the frequency bands in lockstep several times per second. The primary device within a connection will maintain a channel map that monitors the state of each of the 79 channels. It is in this way that the hopping is adaptive; the primary device has a measure of how well each channel is functioning and selects its next hop according to this measure. 

## Logical Organization

Now that the physical transmission of data has been covered, we turn our discussion to the organization of devices communicating through bluetooth. For Bluetooth Classic, nodes are managed in a star topology featuring one primary - “master” - device and up to seven secondary - “slave” - devices [[4](https://www.scientificamerican.com/article/experts-how-does-bluetooth-work/)]. This unit is called a piconet, and if piconets share nodes, those piconets are said to form a scatternet [[6](https://www.geeksforgeeks.org/bluetooth/)]. Within a piconet, the primary device sets the terms of data transmission. All synchronization functionality is provided by the primary, including channel hopping. Additionally, secondary to secondary communication is not possible within a piconet, all data transmissions must either originate from or be sent to the primary. 

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/mfiorell/bluetootharchitecture.png"/>

Figure 3: Bluetooth Architecture [[6](https://www.geeksforgeeks.org/bluetooth/)]

Analogous to traditional networking, bluetooth implements its own protocol stack. The base of Bluetooth Classic’s protocol is the radio layer. This specifies the exact requirements of the over-the air radio transmission [[6](https://www.geeksforgeeks.org/bluetooth/)]. The following stack components, the Baseband Link Layer and Link Manager Layers, are concerned with connection establishment and maintenance respectively [[6](https://www.geeksforgeeks.org/bluetooth/)]. The subsequent level, the Host Controller Interface, effectively mediates communication between lower stack which is concerned with physical implementation and the upper stack, known as the host stack, which provides the logic necessary to interpret data[[7](https://cyberrunner.medium.com/bluetooth-br-edr-protocol-stack-d4156230f270)].  The lowest level of the host stack, the Logical Link Control and Adaptation Protocol Layer, is the core of the bluetooth protocol. This layer provides segmentation and multiplexing functionality in addition to converting packets traversing up and down the stack into the form required for neighboring layers [[6](https://www.geeksforgeeks.org/bluetooth/)]. The remaining host layers define a myriad of data transport possibilities as well as an application layer known as the profile layer [[7](https://cyberrunner.medium.com/bluetooth-br-edr-protocol-stack-d4156230f270)]. These layers combine to form the fundamental protocols of the Bluetooth Classic communication stack, enabling the point-to-point communication essential to so many modern technologies.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/mfiorell/Bluetooth_stack.png"/>

Figure 4: Bluetooth Protocol Stack [[7](https://cyberrunner.medium.com/bluetooth-br-edr-protocol-stack-d4156230f270)]

## Sources

[1] https://www.bluetooth.com/learn-about-bluetooth/tech-overview/

[2] https://www.intel.com/content/www/us/en/products/docs/wireless/how-does-bluetooth-work.html

[3] https://www.bluetooth.com/blog/how-bluetooth-technology-creates-reliability-from-unreliable-foundations/#:~:text=Bluetooth%C2%AE%20technology%20uses%20a,of%20either%20zero%20or%20one

[4] https://www.scientificamerican.com/article/experts-how-does-bluetooth-work/

[5] https://www.bluetooth.com/blog/how-bluetooth-technology-uses-adaptive-frequency-hopping-to-overcome-packet-interference/

[6] https://www.geeksforgeeks.org/bluetooth/

[7] https://cyberrunner.medium.com/bluetooth-br-edr-protocol-stack-d4156230f270

[8] https://www.everythingrf.com/community/what-is-gfsk-modulation#:~:text=Gaussian%20Frequency%20Shift%20Keying%20or%20GFSK%20is%20an%20extension%20of,or%20vice%2Dversa%20becomes%20smoother.