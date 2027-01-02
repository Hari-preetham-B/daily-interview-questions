# 2027-01-02 AM — CSE Core (Medium)

## Question
Describe how TCP uses flow control and congestion control together to manage data transmission. Explain the role of the sliding window, slow start, and congestion avoidance algorithms.

## Hint
Consider the two distinct purposes of flow control and congestion control and how they are implemented in the TCP window mechanism.

## Answer
TCP flow control limits the amount of data a sender can transmit before receiving acknowledgments, using the receiver’s advertised window size to avoid overwhelming the receiver’s buffer. Congestion control limits the amount of data a sender can inject into the network, independent of the receiver, to prevent network congestion. The sliding window protocol combines both by letting the sender transmit up to the minimum of the receiver’s window and the congestion window (cwnd). In slow start, cwnd grows exponentially (by one segment per ACK) until it reaches a threshold, after which congestion avoidance increases cwnd linearly (by roughly one segment per RTT). This combination ensures efficient use of bandwidth while protecting both the receiver from buffer overflow and the network from congestion collapse.
