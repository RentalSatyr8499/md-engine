* "Socket": the operating-system handle a program uses to send and receive network {{data}}.
    * A port number identifies which program or service on a host should receive a {{packet}}.
    * A TCP connection is identified by a 5-tuple: protocol, source IP, source port, destination IP, and destination {{port}}.
    * The same server port can handle many clients because each connection has a different client {{port}}.
    * `netstat`-style tools list sockets so you can see which programs are listening or {{connected}}.
* BSD sockets are a generic interface, so similar calls work for TCP, UDP, IPv4, IPv6, and local {{sockets}}.
    * `socket` creates a socket and chooses its address family and {{type}}.
    * `bind` attaches a socket to a local address and {{port}}.
    * `connect` sets the remote endpoint, and for TCP it also starts the connection {{handshake}}.
    * `getaddrinfo` turns a hostname and service name into address structures the program can try in {{order}}.
    * Programs should not hard-code IPv4 when a name may resolve to IPv6 {{addresses}}.
* UDP sockets can be unconnected, meaning each send names its destination {{address}}.
    * `sendto` sends one datagram to a chosen destination, and `recvfrom` reports who sent the received {{datagram}}.
    * A connected UDP socket remembers one peer, so plain `send` and `recv` work and unrelated packets are {{filtered}} out.
    * UDP preserves message boundaries, so one receive gets at most one {{datagram}}.
    * If the receive buffer is too small, the extra part of a UDP datagram is {{lost}}.
* TCP sockets present a byte stream, not separate {{messages}}.
    * `read` or `recv` may return fewer bytes than requested even when more are coming {{later}}.
    * `write` or `send` may accept only part of the buffer, so programs must loop until everything is {{sent}}.
    * Application protocols over TCP need their own framing, like lengths or delimiters, to know where one message {{ends}}.
    * Closing a TCP socket sends end-of-stream after queued data, and the peer reads {{0}} bytes at EOF.
    * A reset, or RST, aborts a connection abruptly instead of closing it {{gracefully}}.
* A server socket is a listening socket that waits for new {{connections}}.
    * The usual server pattern is `socket`, `bind`, `listen`, then repeated {{accept}} calls.
    * `listen` marks the socket passive and sets how many pending connections can {{queue}}.
    * `accept` returns a new connected socket for one client, while the listening socket stays open for the next {{client}}.
    * Servers often handle each accepted connection in a thread, process, or event {{loop}}.
* Broadcast sends one packet to all hosts on a local network, while multicast sends to a subscribed {{group}}.
    * Broadcast and multicast are useful for discovery, but they can waste bandwidth if over{{used}}.
    * Multicast DNS lets devices find local services under `.local` without a central DNS {{server}}.
* Local sockets use filesystem paths instead of IP addresses and only work on the same {{machine}}.
    * Socket options tune behavior like address reuse, timeouts, and whether small writes are delayed by Nagle's {{algorithm}}.
    * Nagle's algorithm reduces tiny packets by waiting briefly to combine small {{writes}}.
