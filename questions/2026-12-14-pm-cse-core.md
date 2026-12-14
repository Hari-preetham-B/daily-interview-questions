# 2026-12-14 PM — CSE Core (Medium)

## Question
Explain how Path MTU Discovery (PMTUD) works in IP networks, including the roles of ICMP messages and how hosts avoid fragmentation when sending packets larger than the path's MTU.

## Hint
Think about the sender sending a packet and how an ICMP message tells it the limit of the path.

## Answer
Path MTU Discovery is a technique used in IP networks to determine the largest packet size that can traverse a path from source to destination without fragmentation. The sender starts by sending a packet of a large size with the DF (Don’t Fragment) flag set. If any router along the path cannot forward the packet because it exceeds the router’s MTU, the router drops the packet and sends back an ICMP "Destination Unreachable – Fragmentation Needed" message that includes the next‑higher MTU it can handle. The sender receives this ICMP and reduces the packet size (or uses a smaller MTU value) and retries. This process repeats until a packet can pass all hops without fragmentation. Once the path MTU is learned, all subsequent packets are sent at or below that size, ensuring no fragmentation occurs. If an ICMP message is never received, the sender may fall back to a conservative MTU or use TCP's own fragmentation handling.
