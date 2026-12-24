1. What is a computer network, and what are its core goals?
2. Why do we use a layered architecture, and what happens during encapsulation?​ 
3. What's the difference between TCP and UDP — when would you choose each?​
4. What's connectionless in network layer? How can it work connectionlessly but could find its route?
5. We know that the CPU can transfer data via its I/O system which owns enough compatibility and superior latency，so why we need PCH/Chipset to expand I/O instead of all-in-one design?
6. Notice that V (signal levels) appears in Nyquist's formula, but disappears in Shannon's. On a real, noisy Wi-Fi link, why can't engineers just keep increasing the number of signal levels (V) to get infinite data speed?
7.  Define what is a bus topology and how is collisions resolved when two or more devices transmit data simultaneously.
8. Define what is symmetric and asymmetric encryption and tell me what part do they play in the TLS handshake. 
9. Choose one of the CPU algorithms give me its definition, its type(preemptive or non-preemptive) and the advantage and disadvantage compared to other algorithms.
10. Why many terminal share one clock,is it fast enough?
A:The clock is mannaged by the operating system.It's fast enough.
11. How a program become a process? Please simply describe the procedure(five steps).
A:1.Create a process.
2.Allocate system resources.
3.Load the program into memory.
4.Initialize the process.
5.Enter the ready queue and wait for CPU scheduling.
12. How the socket and pipe work? Expalain the diffrence between these two and shared memory.
A:
-Pipe:Transfers data between processes through a data channel.
-Socket:Allows processes to communicate locally or over a network.
-Shared Memory:Allows multiple processes to access the same memory area.
What's more,their differences are:
Pipe is more simple,while Socket supports network communication,and Shared Memory is usually the fastest because it could reduce data copying.
