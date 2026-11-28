# OSI Layers

The OSI model is a factory assembly line. Each layer has one job and the protocols that do that job.

In modern software work, layers 5, 6, and 7 are usually treated as one Application layer. Layers 1 and 2 are usually treated as the Network Access layer.

| Layer | Name | Function (the job) | Protocol categories found here |
| --- | --- | --- | --- |
| 7 | Application | User interface, data formatting, API rules. | Web protocols, email, file transfer, messaging. |
| 6 | Presentation | Encryption, compression, data translation. | Encryption protocols (TLS/SSL). |
| 5 | Session | Establishing, managing, and terminating sessions. | Session management protocols. Often merged with layer 7 in modern apps. |
| 4 | Transport | End-to-end delivery, reliability, flow control. | The core transport protocols (TCP, UDP). |
| 3 | Network | Routing packets across different networks (IP addressing). | Routing protocols, IP addressing. |
| 2 | Data Link | Node-to-node delivery, MAC addressing, error detection. | Hardware and local network protocols. |
| 1 | Physical | Physical cables, radio waves, binary bits. | Hardware standards (Ethernet cables, Wi-Fi radio). |

## How engineers group them today

| OSI layers | Name used in practice | What you are responsible for |
| --- | --- | --- |
| 7, 6, 5 | Application layer | HTTP, APIs, email, file transfer, TLS as the app sees it, and the session those apps open. |
| 4 | Transport layer | TCP or UDP: reliability, ports, and flow control between two processes. |
| 3 | Network layer | IP addresses and the route a packet takes between networks. |
| 2, 1 | Network access layer | MAC addresses, frames, cables, and the Wi-Fi or Ethernet signal. |

A request your service sends still passes downward through these jobs, and the response passes back upward. The layer number is the position on that line, not a library you import.
