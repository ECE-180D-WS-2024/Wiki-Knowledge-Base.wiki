# A Comprehensive Guide to Transport Protocol in Game Server Configuration
Word Count: 1825

<img width="1000" alt="image" src="https://github.com/TonyZzw/180DA-WarmUp/assets/69488243/27d079f2-61a2-4aac-9f6f-6e83b888d87e">



***

## Introduction


Communication protocols are perceived as being essential elements in the field of online game development. It is important to note that they are not only essential when it comes to the client side, but they are also heavily emphasized in the case of server development. A suitable communication protocol has to be chosen in order for the game operation to function in both an efficient and stable manner. These transmission protocols are seen as a significant part of networked gaming as they tend to define the type of data that is transferred between servers and clients. When referring to internet protocol, two widely used options are frequently mentioned: TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) [1]. Furthermore, three factors need to be considered in the process of choosing the adequate communication protocol: ease of use, latency, and, nevertheless, the cost-effectiveness of the approached method. Considering all these elements, the content below will focus on providing a comparison of the two mentioned methods while highlighting their advantages and disadvantages, with the ultimate aim of helping developers acquire the knowledge of choosing the appropriate communication protocol for their future projects.


***

## Basic Concepts of TCP and UDP

Both TCP and UDP are seen as basic technology building blocks of the internet, which allow data transfer between various devices. TCP is defined as being both reliable and connection-oriented. In other words, it ensures an ordered and secured transmission channel for the data between the sender and the receiver. It guarantees that data packages will be accurately transmitted and in the correct order, making it very useful for applications that require data accuracy and organizational principles, as is the case of emails or web browsing. In addition, UDP is perceived as being a form of connectionless protocol that focuses mostly on efficiency and speed rather than reliability. The fact that the data packets are provided without a dedicated connection can lead to a faster transmission rate but with the risk of duplications or loss of elements included in the packet. As per these factors, UDP remains more efficient when it comes to time-sensitive applications in which occasional loss of data packets won't have a meaningful impact. Some examples of this are represented by live broadcasting, voice/video communication, or online gambling. As it was proven, both TCP and UDP serve a very important role in digital communication, yet the choice must be made based on a balance between speed and reliability 

### TCP (Transmission Control Protocol)

As previously mentioned, TCP remains critical when it comes to network communication as it provides not only a reliable but also a connection-oriented service. Considering the mentioned advantages and disadvantages, it has the ability to provide both error-free and also sequential delivery of data. Due to that, this method will be effective in case of applications that function based on high accuracy. This is achieved through an established connection prior to data transmission, which does not only confirm the data receipt but also its correct order. Some of the mechanisms incorporated by the Transmission Control Protocol include flowing together with congestion and error correction in order to enhance its reliability. For example, flow control will regulate the rate of data transfer, ultimately preventing the sender from overwhelming the receiver's buffer. In addition, congestion control is known to be effective in avoiding network congestion through the adequate adjustment of the transmission of data as per the capacity of the network. Furthermore, the error correction focuses on identifying the sent packet and retransmission of any corrupted or lost elements [2]. 

### UDP (User Datagram Protocol)
In addition, UDP is known to approach the concept of network communication in a different manner compared to TCP. An essential pillar for this technology is represented by its connectionless service. Despite being less reliable than TCP, the data packet sending is a lot faster. This would mean that UDP will not guarantee the integrity of the order of the data packets, but it will ensure it will be delivered in a fast manner. This makes it perfect for that application in which speed outweighs precisions. Examples of this include online gaming, VoIP, and video streaming. It is important to note that the fast transmission of data comes with a higher risk of either disarray or packet loss during this process. Despite being classified as a simpler protocol, UDP will allow for both broadcast transmission and multicast. This means that a single sender will be able to communicate with multiple receivers during a single operation. Furthermore, it is known to use less bandwidth compared to TCP. Even so, due to the disadvantages previously mentioned, it also required additional coding to ensure that the important elements of the packets are not lost in the transmission and that the application functionality runs smoothly [2].

### Differences between TCP and UDP
Transmission Control Protocol is a connection-based protocol, it guarantees that before the data is sent to a receiver some type of dedicated arrangement is made between the sender and receiver. This configuration also facilitates error checking and correction, ensuring that data packets are received in the precise order as they were initially sent; hence, TCP reliability is very high. For example, in web browsing, when a user asks for a webpage and receives one, TCP guarantees that all the components of the requested page are delivered correctly and displayed as intended. In the same manner, in the transmission of emails as well as transferring files, the reliability that comes with TCP ensures that messages and files are delivered whole without any part missing or tampered with [6].
In contrast, UDP is a protocol without connection; in other words, it does not create the bond between sender and receiver prior to transmitting data. This has the effect of speeding up the transmission of data because it bypasses the overhead cost due to connection establishment, error checks, and corrections. On the other hand, this implies that UDP does not ensure data packet delivery, order or integrity of data packets. For instance, in live video distribution or gaming on the Internet, UDP is preferred because it has low latencies and low buffering times, consequently creating a much better user experience. Even if a few packets are lost, or some get disordered, the impact on user experience is less as compared to a delay caused by TCP’s retransmission of lost packets and its effort to reorder them [6].

<img width="700" alt="image" src="https://github.com/TonyZzw/180DA-WarmUp/assets/69488243/b4cd929b-68da-4f26-b87d-0b2a3b5bfc5e">

> Figure 1: Comparative table depicting the primary differences between TCP and UDP [3]


***
## Use Cases in Gaming 
In the world of computer games, depending on which approach is chosen for transmitting system commands between players over a network – TCP or UDP – game performance and player experience can vary quite dramatically, not to mention the overall reliability of synchronization. Every protocol deals with different games and gaming mechanics according to the nature of these mechanics and the game network communication needs.
<img width="700" alt="image" src="https://github.com/TonyZzw/180DA-WarmUp/assets/69488243/178701f1-e0b4-4ea3-a833-28d73b1b06dc">

> Figure 2: Depiction of the most widely used MMORPGs and their employed protocols [5].

### TCP Usage
TCP, designed to be reliable and orderly with its error correction features, is best suited for games that allow a minor delay in communication without interfering with the quality of gaming. This makes it a perfect option for strategy games, where each action of the player is strictly differentiated by turns, e.g.chess or card games online, and the value of each transmitted move is higher than its quickness. Here, the mechanisms in TCP make sure that all game states get shared between clients correctly and that all of them are updated accordingly, thereby ensuring the integrity of the game. Moreover, TCP is commonly used in the chat part of online games this is because through it, messages are delivered, hence making player-to-player communication secure and constant [4].

### UDP Usage
Conversely, UDP is ideal under circumstances where urgency and high rates of processing are more important than sheer perfection. This is especially true in time-sensitive, real-time networked games such as first-person shooters (FPS), strategy, and role-playing games (RPG), where players' positions, actions, and game states change frequently and must be broadcast to all participants nearly instantly. In such games, minor packet loss and out-of-order delivery are acceptable sacrifices for low latency and better gameplay. Using UDP provides a fast transfer of small, often changing data, which is important for maintaining the synchronization of all players' views on the world. Although some data can be lost or received out of order, the game developers normally use special error correction and state reconciliation mechanisms implemented on top of UDP to handle these problems in a minimal way. This may involve prediction algorithms to anticipate player movements or fallback strategies to compensate for missed updates, ensuring the gameplay is smooth and responsive even in the presence of occasional packet drops [4].


***

## Conclusion
The discussion about TCP and UDP in terms of online gaming and server configuration highlights the subtler concerns that developers must pay attention to so as to get better network communication. However, with the changing digital landscape, emerging technologies and protocols might present new possibilities to improve game networking. However, with the continuous innovations in network infrastructure particularly 5G wireless technology will further minimize latency and offer a more dependable mobile gaming experience. Furthermore, the emergence of application-specific protocols built on top of UDP such as QUIC is another indication that the industry continuously seeks to unite UDP-like fastness with reliability mechanisms often attributed to TCP. The above trends address the fluid adoption of network protocol implementation in gaming, and this implies that an adaptive or hybrid approach may soon be popular, depending on the specific needs posed by a game’s architecture design as well as gameplay experience.
	In addition, the implementation of artificial intelligence (AI) and machine learning (ML) in network management might change the game servers’ adjustment to the alterations of real-time network conditions making it possible to provide ideal player experience on dynamic internet quality. Through forecasting network congestions and dynamically tuning protocol parameters or even triggering TCP to UDP mode switching whenever necessary, AI capable servers could offer consistent quality of experience for a wide range of games’ genres under varying network scenarios. This anticipatory view will only promote further research and innovation in the area of network protocol design and implementation, thus highlighting once again the importance of adaptive intelligent networking solutions for the future of online gaming.



***

## References
1.	 Beginner's Guide to Game Networking, 08 Sep 2019 by pierre
https://pvigier.github.io/2019/09/08/beginner-guide-game-networking.html
2.	 TCP vs UDP, Dec 24, 2020 by Megh Agarwal 
https://meghagarwal.medium.com/tcp-vs-udp-c3dedd91f66d 
3.	 TCP vs UDP: What’s the Difference and Which Protocol Is Better?
[https://www.avast.com/c-tcp-vs-udp-difference#](https://www.avast.com/c-tcp-vs-udp-difference)
4.	 UDP vs TCP: Why to Run Gaming Servers Separate from Chat, Nov 29, 2023 by PubNub
https://medium.com/@PubNub/udp-vs-tcp-why-to-run-gaming-servers-separate-from-chat-f8e64dbf3952 
5.	An Empirical Evaluation of TCP Performance in Online Games by Kuan-Ta Chen, Chun-Ying Huang, Polly Huang, and Chin-Laung Lei https://homepage.iis.sinica.edu.tw/~swc/pub/tcp_in_games.html 
6.	Performance comparison between TCP and udp protocols in different simulation scenarios, by Al-Dhief et al., https://www.researchgate.net/publication/329944111_Performance_comparison_between_TCP_and_udp_protocols_in_different_simulation_scenarios