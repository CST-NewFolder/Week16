1. What is a computer network, and what are its core goals?  
**A: A computer network is a big linking system that interconnects multiple autonomous 
devices, allowing themselves to share resources and data.  
As for its core goals, it provide access for those devices to share and exchange resources
data, communicate with each other, and distribute services and applications etc.**
2. Why do we use a layered architecture, and what happens during encapsulation?​  
**A: Since the entire network system is too complex, we need to use many layers to divide
different services and structures while running. Through the layered architecture, we are able
to offer different services to the above layer, deploying the whole system structurally, while 
hiding the actual implements of each layer, enhancing the reusability and security of the 
network.  
As for encapsulation, during the process, each layer (mostly protocols) will add its unique
header and trailer to the data from the lower layer.**
3. What's the difference between TCP and UDP — when would you choose each?​  
**A: TCP has a three-way handshake process before devices starting to communicate useful data, 
while UDP does not have this process. In addition, UDP is connectionless, while TCP is 
connection-oriented. Moreover, UDP does not have congestion control and order added function,
while TCP has these functions.  
As for the application, since UDP is connectionless and without too many adding functions, it
is suitable for environment which requires low-latency and high-speed. On behalf of TCP, with its added functions and handshake process, it is more suitable for environment which requires
reliability and accuracy, without error.**
4. What's connectionless in network layer? How can it work connectionlessly but could find its route?
5. We know that the CPU can transfer data via its I/O system which owns enough compatibility and superior latency，so why we need PCH/Chipset to expand I/O instead of all-in-one design?
6. Notice that V (signal levels) appears in Nyquist's formula, but disappears in Shannon's. On a real, noisy Wi-Fi link, why can't engineers just keep increasing the number of signal levels (V) to get infinite data speed?
7.  Define what is a bus topology and how is collisions resolved when two or more devices transmit data simultaneously.
8. Define what is symmetric and asymmetric encryption and tell me what part do they play in the TLS handshake. 
9. Choose one of the CPU algorithms give me its definition, its type(preemptive or non-preemptive) and the advantage and disadvantage compared to other algorithms.
10. Why many terminal share one clock,is it fast enough?
11. How a program become a process? Please simply describe the procedure(five steps).
12. How the socket and pipe work? Expalain the diffrence between these two and shared memory.