## Introduction
Network engineering is a cornerstone of information technology. It merges hardware and software to build and manage networks, ensuring their efficiency, reliability, and scalability. Network engineering involves the application of engineering principles to the network design process, aiming to optimize network performance and security. Specifically, network engineers are responsible for designing network infrastructure, configuring and troubleshooting devices, and safeguarding systems. While many different models attempt to break down network engineering into a theoretical framework, the OSI model is the most pivotal. The OSI model is renowned for clarifying network functions, enhancing interoperability across diverse systems, and enabling a secure network making it a foundational element in network design and problem-solving. In this article, we deeply explore one powerful use of the OSI model, its ability to improve a network's security due to its layered framework. Security is a top priority because we rely so heavily on networks to communicate with each other reliably and safely to make important decisions around the world and in our daily lives.  

## The OSI Model
The Open Systems Interconnection (OSI) model, was proposed by the International Organization for Standardization (ISO) in 1978 as a way to create a framework that technology companies could use as the basis of their networking technologies. The model splits network architecture into seven distinct layers, each serving unique functions. This standardization ensures interoperability across diverse network technologies.

<img src="https://github.com/ECE-180D-WS-2024/Wiki-Knowledge-Base/blob/main/Images/David-Petrosian.png" width="600">

_**Detailed Layer Exploration**_
1. Physical Layer: It deals with the raw transmission of data over a physical medium, laying the foundation for data communication. For instance, it governs the electrical and physical specifications of devices and media. 
2. Data Link Layer: This layer ensures reliable node-to-node data transfer, manages errors from the physical layer, and controls how data is framed and addressed. Most switches operate at Layer 2, making decisions based on the MAC (Media Access Control) addresses of incoming packets. These switches are responsible for forwarding packets between devices on the same network (LAN).
3. Network Layer: Responsible for data routing, packet forwarding, and addressing, it's pivotal in determining how data is transmitted between network devices. Some switches also now have the potential to operate at layer 3, performing routing functions by making forwarding decisions based on IP addresses. Firewalls traditionally operate at layer 3, either allowing or blocking traffic between networks based on IP address rules. Routers primarily operate at layer 3, they are responsible for forwarding packets between different networks, using IP addresses for routing decisions. Routers use routing tables and protocols to determine the best path for packet delivery across multiple networks, connecting LANs to wide area networks (WANs) or the internet.
4. Transport Layer: It provides transparent data transfer across networks, ensuring reliable data transfer with error checking and flow control, pivotal for end-to-end communication. Some firewalls can operate at layer 4, inspecting transport layer information. This allows for more granular control that enables or blocks traffic based on specific services or applications.
5. Session Layer: This layer establishes, manages, and terminates connections between applications, facilitating continuous data exchange.
6. Presentation Layer: It translates data formats to ensure seamless communication between different systems, handling data encryption, compression, and translation.
7. Application Layer: The interface for end-users, enabling interactions like email, file transfers, and web browsing, directly engaging with software applications. “Next Generation Firewalls” operate at layer 7 and inspect, identify, and block traffic based on application-level protocols and content.

## The OSI Models Influence on Innovation and Technology
The OSI model has profoundly influenced the landscape of network engineering, serving as a cornerstone for the design, implementation, and standardization of network protocols. Its structured approach has enabled a level of abstraction and modularity crucial for the ongoing evolution in networking technologies. This section explores the model's pivotal role in shaping modern networking.

_**Facilitating Protocol Standardization**_

The OSI model's clear delineation of networking functions into seven distinct layers has been instrumental in standardizing protocols across the networking industry. This standardization ensures that devices from different manufacturers can interoperate seamlessly, promoting a competitive technological ecosystem. It's the backbone behind the universality of internet protocols like TCP/IP, ensuring consistent and reliable data exchange across disparate network environments.

_**Enabling Technological Abstraction**_

Abstraction, a key feature enabled by the OSI model, allows network engineers to focus on the specific functionality of layers without getting entangled in the overall complexity of the network. This layer-by-layer decomposition has catalyzed innovation, as improvements or changes in one layer can occur independently of others, facilitating rapid technological advancements and troubleshooting without necessitating a complete system overhaul.

**_Spurring Innovation_**

The OSI model has spurred technological innovation by providing a clear framework for understanding network interactions. Innovators can concentrate on enhancing individual layers, leading to advancements such as more secure encryption protocols at the Presentation layer or more efficient routing algorithms at the Network layer. This structured yet flexible approach has paved the way for significant breakthroughs in networking, including the development of faster, more reliable wireless communication protocols and the expansion of network capabilities to support the Internet of Things (IoT).

**_Impacting Modern Networking Trends_**

The principles laid out by the OSI model continue to influence emerging trends and technologies in networking, such as Software-Defined Networking (SDN), Network Functions Virtualization (NFV), and the integration of AI in network management. By providing a foundational blueprint, the OSI model supports the adaptation of networks to new technologies and challenges, fostering an environment ripe for continuous innovation and growth in the digital age.
The OSI model's structured approach to network design has not only standardized the communication protocols across different layers but also fostered a culture of innovation, enabling the development of new technologies and the efficient adaptation of networks to meet evolving demands.

### Security Implications of the OSI Model

The OSI model’s layered framework not only guides the way for modern networking but also provides a structured framework for network engineers to implement security measures at multiple points in our system instead of just one holistic systems approach, greatly enhancing our network security. However, it is still important to address security at a system-wide level and from different models because of the ever-evolving nature of threats that could undermine the OSI model. This section addresses the unique security challenges at each layer and current security measures that allow network engineers to build resilient networks that protect against a wide range of threats, ensuring the integrity, confidentiality, and availability of networks and our data.

#### Physical Layer Security

Tampering or physical damage at this layer can disrupt or cause malicious network communication. Therefore, security at this layer involves protecting the physical infrastructure of the network, including cables, switches, and routers against theft, vandalism, natural disasters and more. 

Physical security measures include controlling access to network hardware, using secure cabling, and employing surveillance systems to prevent unauthorized physical access. Environmental controls, such as maintaining optimal temperature and humidity, are also essential to prevent hardware failures. In addition, implementing redundant paths and backup power supplies can enhance the resilience of the physical infrastructure.

#### Data Link Layer Security
At this layer, security measures focus on protecting our local network (LAN) against malicious individuals from gaining access. Common attacks include MAC address spoofing and Address Resolution Protocol poisoning. 

MAC address filtering and port security features on switches help prevent unauthorized devices from connecting to the network. Even when a hacker gains access, the layer can utilize encryption methods, such as Wi-Fi Protected Access 3, to prevent eavesdropping. Employing Virtual Local Area Networks can also segment networks to minimize the effect of a hack on the whole network. 

#### Network Layer Security
Network layer security involves ensuring packets are routed properly even in the event of an attack. Common attacks include routing attacks like Border Gateway Protocol hijacking and attacks that provide unauthorized access like IP spoofing and DDoS (Distributed Denial of Service) attacks. 

Firewalls filter traffic based on IP addresses and protocols, providing a critical line of defense against unauthorized access and routing attacks. Moreover, Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) monitor network traffic for suspicious activities and potential threats.

However, IP spoofing can bypass these measures because the attacker is imitating an authorized user. We can combat this by implementing IPsec (Internet Protocol Security), which authenticates and encrypts each IP packet in a data stream, to ensure secure IP communications.

#### Transport Layer Security
The transport layer is vulnerable to attacks involving malicious end-to-end connections and unauthorized access to data. Common attacks include TCP SYN (Transmission Control Protocol Synchronize) flooding, which can overwhelm a network with connection requests, and MITM (man-in-the-middle) attacks, where malicious users can alter the data in a conversation. 

The most commonly used security measure is TLS (Transport Layer Security) to encrypt data in transit and ensure secure communications between applications. TLS prevents the TCP SYN floods by filtering malicious users and MITM attacks through data encryption. Thus, ensuring proper configuration of TLS, including using up-to-date certificates and strong cipher suites, is essential for maintaining secure communications.

#### Session Layer Security
We must ensure that sessions are properly authenticated, encrypted and protected against session hijacking at the session layer level. Implementing strong authentication mechanisms, such as multi-factor authentication (MFA) and secure tokens helps verify the identity of users and devices initiating sessions. Regularly monitoring and logging session activities also aids in detecting and responding to suspicious behavior like logins from a different location. Timeouts prevent session hijacking by reducing the time of open sessions.

#### Presentation Layer Security
The presentation layer security involves proper encryption and decryption to present reliable, accurate data. Employing robust encryption standards, such as AES (Advanced Encryption Standard), protects data from being intercepted and altered by unauthorized parties. Data integrity checks and digital signatures ensure that data has not been tampered with during transmission like in a MITM attack that could alter texts between users.

#### Application Layer Security

The Application Layer interacts directly with end-user applications, making it a common target for attacks. Maintaining a secure network is especially difficult at the application layer because a human is involved in making the decisions and requires measures to combat human error. Common attacks include SQL injection, cross-site scripting (XSS), and malware. These attacks are all used to gain data about an end-user through malicious methods to trick a user.

Web Application Firewalls (WAF) provide a vital defense by filtering and monitoring HTTP requests to and from web applications preventing the leakage of private data. Secure coding practices and the use of security frameworks are vital in enhancing the protection of applications. In addition, regular application security assessments, including code reviews and vulnerability scanning, help catch mistakes that could be made in the process of application creation.

#### Cross-Layer Security Strategies

While securing each OSI layer is essential, cross-layer threats are also a security concern and a comprehensive multi-layer security strategy must be implemented. Network segmentation, using techniques like VLANs (Virtual Local Area Networks) and subnetting, reduces the attack surface and limits the spread of potential intrusions. Implementing a Zero Trust security model, which requires continuous verification of users and devices regardless of their location is also a crucial measure.

Outside of layer security strategies, the whole network can be protected by regular security trainings that make all users aware of the latest threats and security best practices. For network engineers, employing security information and event management (SIEM) systems provides centralized monitoring and analysis of security events across the network, enabling rapid detection and response to incidents.

## Conclusion
Network engineering is vital in shaping the digital infrastructure that powers our connected world. By integrating hardware and software, network engineers ensure networks are efficient, secure, and scalable. The OSI model, with its seven-layered framework, is crucial for standardizing and troubleshooting network operations, promoting interoperability, guiding technological advancements and enhancing our network security. The field of network engineering is evolving with advancements like Software-Defined Networking (SDN) and Network Function Virtualization (NFV), which are reshaping network management and architecture. These innovations benefit from the OSI model's layered framework, which provides a clear structure for understanding and implementing network functionalities. For instance, SDN utilizes the separation between the control layer and the data layer, aligning with the OSI model’s distinction between different network functions. Similarly, Network Function Virtualization NFV and advancements in 5G and IoT technologies leverage the modularity of the OSI model, allowing developers and engineers to innovate within specific layers. As the field evolves and embraces next-generation technologies and protocols, the principles of the OSI model ensure the continued development of robust and efficient communication systems that are secure in all aspects of a network. Therefore, network engineering stands at the forefront of fostering a secure, interconnected digital future, underpinning the seamless operation of both everyday internet usage and complex enterprise environments.

## Sources
https://en.wikipedia.org/wiki/OSI_model

https://www.freecodecamp.org/news/osi-model-networking-layers-explained-in-plain-english/

https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/

https://gofortress.com/blog/osi-model-7-layers-of-security/#:~:text=A%20layer%2Dby%2Dlayer%20approach,network%20and%20prevent%20cyber%20attacks.

https://www.indusface.com/blog/what-is-syn-synchronize-attack-how-the-attack-works-and-how-to-prevent-the-syn-attack/

https://cyberw1ng.medium.com/the-osi-model-for-cyber-security-a-comprehensive-guide-to-securing-network-communications-b8b0170675dd