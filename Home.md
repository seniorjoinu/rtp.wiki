RTP stands for Reliable Transmission Protocol

RTP transmitter should provide the next features:
1. Take advantage of non-blocking IO using futures/promises/coroutines
2. Consume only one port identifier no matter how much connections are online
3. Multiplex connections - make progress on every connection no matter how much connections are online
4. Be able to cancel some particular transmission
5. Be able to cooperate to increase the transmission speed
6. Be able to detect MTU automatically
7. Be able to perform secure transmission
8. Be able to perform ordered and unordered transmission
9. Be able to take advantage of multiple network interfaces
10. Be faster than TCP (at least when packets drop)