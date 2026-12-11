* "Multiple access": several nodes share one medium, so they need rules for who transmits {{when}}.
    * On a shared wire or wireless channel, overlapping transmissions can collide and corrupt both {{frames}}.
    * If nodes transmit randomly, more load means more collisions and more {{retransmissions}}.
    * Slotting time can reduce partial overlaps, but nodes still need to agree on slot {{timing}}.
    * Running a shared channel near full utilization is bad because queues and collisions grow {{fast}}.
* "Carrier sense" means listening before transmitting and waiting if the channel sounds {{busy}}.
    * Carrier sense multiple access, or CSMA, reduces collisions compared with transmitting {{blindly}}.
    * After a collision or busy channel, nodes back off for a random time before trying {{again}}.
    * Random backoff spreads retries out so the same nodes do not collide {{repeatedly}}.
* "Collision detection" means noticing while transmitting that another signal is interfering with {{yours}}.
    * Wired Ethernet can detect collisions because the sender can compare what it hears with what it {{sent}}.
    * Detection takes time, so frames must last long enough for a collision signal to return before transmission {{ends}}.
    * Wireless radios usually cannot reliably detect collisions while transmitting because their own signal is much {{stronger}}.
    * Wi-Fi therefore relies more on acknowledgments to learn whether a frame {{arrived}}.
* Wireless signals weaken with distance, obstacles, and interference from other {{transmitters}}.
    * Signal-to-noise ratio compares useful signal power with background {{noise}}.
    * Higher SNR can support higher bitrates, while weak signals need slower, more robust {{encoding}}.
    * Rate control adapts the bitrate to current channel {{conditions}}.
* The "hidden terminal" problem is when two senders cannot hear each other but both reach the same {{receiver}}.
    * Carrier sense fails there because each sender thinks the channel is {{free}}.
    * The "exposed terminal" problem is the opposite: a node waits even though its transmission would not hurt the nearby {{receiver}}.
    * Request-to-send and clear-to-send reserve the channel around the receiver before data is {{sent}}.
    * Nodes overhearing clear-to-send stay quiet, which helps with hidden {{terminals}}.
    * RTS/CTS adds overhead, so it is most useful for longer frames or crowded {{channels}}.
* Multipath means copies of a signal arrive by different paths and can interfere with each {{other}}.
    * MIMO uses multiple antennas to turn multipath into separate spatial {{streams}}.
    * More antennas can increase throughput or reliability when the paths are sufficiently {{different}}.
* In Wi-Fi infrastructure mode, clients associate with an access point that bridges them to the wired {{network}}.
    * Access points send beacons so clients can discover available {{networks}}.
    * Clients can also probe for networks and get probe {{responses}}.
    * Association is the process of joining one access point and agreeing on connection {{parameters}}.
    * Moving between access points requires reassociation, ideally without dropping the {{connection}}.
    * Several access points can share one network name while covering different physical {{areas}}.
* Cellular networks divide space into cells served by base stations connected to a core {{network}}.
    * Handoff moves a phone between cells as it moves or as signal quality {{changes}}.
    * Mesh networks relay traffic through multiple wireless hops, trading bandwidth for {{coverage}}.
    * Scheduled wireless systems assign transmission times centrally, avoiding many collisions at the cost of coordination {{overhead}}.
