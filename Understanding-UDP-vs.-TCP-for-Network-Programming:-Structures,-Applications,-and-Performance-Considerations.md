# Understanding UDP vs. TCP for Network Programming: Structures, Applications, and Performance Considerations

## Introduction

When exploring online you may think that every website you visit or email you send is just part of the unlimited access that your device has to the internet. However, every digital interaction and byte of data transferred over a network has to abide by a working set of rules. The Transmission Control Protocol/Internet Protocol (TCP/IP) serves as this governance through a suite of communication protocols used to interconnect network devices on the internet [1]. This protocol involves the handling of how data is broken down, addressed, transmitted, routed and received over a network [1]. We will focus on comparing two protocols within the Transport Layer of TCP/IP — Transfer Control Protocol (TCP) and User Datagram Protocol (UDP). This examination will be both qualitative and technical through providing network theory along with insight into the fundamental data structures.


## Background on TCP/IP Model


The TCP/IP model is part of every network domain to oversee efficient and error free transmission. This Internet Protocol Suite was first developed as a way to connect computers within the same network across different countries. The TCP/IP model consists of four “layers” that performs a specific function on the data transmission from start to finish. These layers are divided into Application, Transport, Internet and Network Interface. 

The application layer is responsible for understanding the type of data being used as they are the programs that use network services. Application types include Domain Name Service (DNS), File Transfer Protocol (FTP) and Hypertext Transfer Protocol (HTTP), among many others. The transport layer is responsible for establishing the end-to-end connection between the sender and the receiver while also deciding how to divide the data from the application to send in packets. The internet layer routes this packetized data based on Internet Protocol (the reason IP addresses assigned to each device) and ensures there is a path for the transmission. The network access layer is responsible for the actual transfer of the data through raw binary over the physical communication paths in the network channel [2]

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img1.png">
(Figure 1: Application Layer of TCP/IP Model [2])
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img2.png">
(Figure 2: Transport Layer of TCP/IP Model [2])
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img3.png">
(Figure 3: Internet Layer of TCP/IP Model [2])
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img4.png">
(Figure 4: Network Access Layer of TCP/IP Model [2])

The TCP/IP model involves communication between two parties, the client and the server. The interaction is that a client (often the user machine) is provided a service, like access to a file by a server in the network (another computer). When you type an address to a website (i.e https://www.youtube.com/) the browser first goes to the DNS server where it finds the IP address the website is, then the browser sends HTTP request message to the server to send a copy of the website to your device. After this, if the server approves the message it will send the client back an approval notice and then start to send small packets of data that your browser begins to assemble and display for you [3]. All of this is accomplished over the internet connection established by TCP/IP.


## Methods of TCP and UDP

The Transfer Control Protocol (TCP) and the User Datagram Protocol (UDP) are the two primary protocols that make up the transport layer of the TCP/IP model. Given the type of communication an application will choose one or the other for end-to-end connectivity with the server. 

TCP is a connection oriented protocol that provides reliable transmission of data through a certain set of parameters that are agreed upon by client and the server before this connection is established [5]. 

To establish a connection, there is a three way handshake (Figure 5):
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img5.png">
(Figure 5: Steps For Connection in TCP [5])

  1. Host A must send a synchronize (SYN) message to Host B
  2. Host B responds with an acknowledgment (ACK) message along with a SYN message
  3. Host A responds to the SYN message with its own ACK message

From this point there is a bidirectional state of communication between the two hosts (client and server). Once this connection is established data can now be exchanged over the network. Regardless of the size of the data, the TCP divides the data into smaller packets and assigns a sequence number so that it can be built back after being received. This sequencing also helps with identifying lost packets to ensure that they are sent again. The size of these packets are decided by the receiving host's TCP window size as a measure of flow control to prevent buffering.[5] 

The process of sending and acknowledging is a continuous process that ensures that both the client and server are on the same page. As illustrated below (Figure 6), the sequence number corresponds with the acknowledgement number based on the size of the receivers (Host B) TCP window. This easily allows the sender and receiver to know which bytes are expected next[5].

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img6.png">
(Figure 6: Sequence and Acknoledgement Windowing [5])

In contrast, UDP is a simpler connectionless oriented protocol that does not require three way handshakes, sequence numbering and or acknowledgments confirming data received. Essentially, UDP packages and transmits the data without without concern for the ensuing outcomes. While UDP has methods to check whether data is corrupted or not, there is no protocol to solve for lost or incorrectly ordered packets.

## TCP and UDP Structures 

Because there are countless applications that can be used on a given client, both TCP and UDP use port numbers to identify the type of service being requested for a given client or server. A device's IP address in combination with a port number is known as a socket. This allows different network services to operate on the same device. Thus, when a server receives a packet, the port number is what tells the transport layer what application to transfer the packet [5].

Each packet in a TCP or UDP connection is led by a header that contains all information that allows the protocol to govern. The TCP Header includes the source and destination ports, sequence number, acknowledgement number, window size and many more fields (Figure 8). Because UDP is more lenient with its protocol, its header is solely the source and destination ports, length of data packet and an error checking variable.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img7.png">
(Figure 7: UDP Header Fields [5])
<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/christophe/img8.png">
(Figure 8: TCP Header Fields [5])

## Case Examples for TCP vs. UDP

Through the stark differences in TCP and UDP connection there is a clear relationship between reliability and speed. By having smaller data headers and less digital oversight, in some cases UDP connections have an advantage over TCP in terms of transmission time. Whereas, for some applications there is no room for missing packets and reliability is tantamount. 

UDP is best used for real-time applications, like audio and video streaming. The stateless nature of UDP data transmission makes online multiplayer gaming possible because its more beneficial to receive data quickly even if accuracy suffers [6]. Because, to the human eye, the occasional missed game frame or lag is negligible if it allows us to remain connected and continue playing uninterrupted.

TCP is best for direct communication where a reliable connection is necessary. When sending emails or transferring files, it is more important to guarantee the integrity of every packet.  Whether it's a critical business proposal, a legal document, or vital medical records, TCP ensures the completeness of the data.

## Conclusion

In the digital world, TCP/IP and its Transport Layer of TCP and UDP communication is vital to the operation and reliability of internet services. Without UDP, streaming and broadcasts would lack the speed necessary for real-time experiences, while without TCP, everyday messaging would be flawed with missing data. These capabilities are because to their underlying data structures and protocol that balance speed, reliability, and data integrity. TCP and UDP connections are invaluable in the modern age of communication as it allows for a wide variety of applications that can communicate in different manners.



## SOURCES
[1]https://www.techtarget.com/searchnetworking/definition/TCP-IP

[2]https://www.simplilearn.com/tutorials/cyber-security-tutorial/what-is-tcp-ip-model

[3]https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/How_the_Web_works

[4]https://www.pearsonhighered.com/assets/samplechapter/0/1/3/0/0130322202.pdf

[5]http://routeralley.com/guides/tcp_udp.pdf

[6]https://www.avast.com/c-tcp-vs-udp-difference


