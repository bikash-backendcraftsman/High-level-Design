# Basics of the Transport Layer

Transport protocols sit at layer 4 of the OSI model. They decide how data moves between two processes: whether the delivery is reliable, ordered, and connection-based, or fast and best-effort.

The choice matters for a Spring Boot API, a Go service, and a low-level design. A chat socket, a file upload, and a live video call do not want the same guarantees.

## Types of transport protocols

| Protocol | Full name | Characteristics | Best for |
| --- | --- | --- | --- |
| TCP | Transmission Control Protocol | Connection-oriented, reliable, ordered delivery, error-checked. Heavier overhead from handshakes and acknowledgments. | Web browsing (HTTP/HTTPS), email (SMTP), file transfers (FTP), WebSocket. |
| UDP | User Datagram Protocol | Connectionless. No guarantee of delivery or order. Minimal overhead, so it is very fast. | Live video and audio, DNS, online gaming, WebRTC. |
| SCTP | Stream Control Transmission Protocol | Message-oriented and reliable. Multi-homing (more than one IP address). Preserves message boundaries. | Telecom signaling, WebRTC data channels (carried over UDP). |
| QUIC | Quick UDP Internet Connections | Built on UDP, then adds reliability, TLS 1.3 encryption, and multiplexing. The connection is established in less time than a classic TCP plus TLS handshake. | HTTP/3 and modern high-performance web traffic. |

## How to choose

| You need | Start with |
| --- | --- |
| Every byte arrives, in order | TCP. HTTP, database clients, and WebSocket use this. |
| The newest sample matters more than a missing one | UDP. Live audio, video, games, and DNS. |
| Separate messages, not one byte stream, and more than one network path | SCTP. WebRTC data channels use this idea on top of UDP. |
| Reliable web traffic with less handshake delay and no head-of-line blocking across streams | QUIC. That is HTTP/3. |

TCP spends time confirming the connection and each segment. UDP sends the datagram and moves on. QUIC keeps UDP's speed and puts the reliability and encryption in the protocol itself, which is why HTTP/3 can open a secure connection faster than HTTP/1.1 or HTTP/2 on TCP.
