🔹 Title
TCP and UDP Communication using ns-3

🔹 Overview
This project simulates single client-server communication using both UDP and TCP protocols in the ns-3 network simulator. It helps understand the behavioral differences between connectionless (UDP) and connection-oriented (TCP) communication.

🔹 Features
	• UDP-based packet transmission with real-time output
	• TCP-based reliable communication using application layer helpers
	• Simulation of point-to-point network
	• Analysis of packet transmission and data reception

🔹 Technologies Used
	• ns-3 Network Simulator
	• C++
	• Linux (WSL/Ubuntu)

🔹 How to Run
cd ns-allinone-3.39/ns-3.39
./ns3 run scratch/socket-client-server.cc

🔹 Output
UDP:
	• Displays packet-by-packet transmission and reception
TCP:
	• Displays total data received at the server

🔹 Key Concepts
	• UDP (User Datagram Protocol): Fast, connectionless, no reliability
	• TCP (Transmission Control Protocol): Reliable, connection-oriented
	• Client-Server Model
	• Packet Transmission in Networks

🔹 Conclusion
The experiment clearly shows that UDP provides faster but unreliable communication, while TCP ensures reliable and ordered data transfer at the cost of additional overhead.
<img width="798" height="1038" alt="image" src="https://github.com/user-attachments/assets/aad2068f-4ac3-4178-9656-7b38ea3cb442" />
