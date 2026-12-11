* Define:
    * "Scheduling policy": how a queue decides which packet to send out first. By default, this is FIFO.
    * "Drop policy": how a queue decides when to drop a packet.
* FIFO minimizes {{per-packet average latency}}, but it does not distinguish between flows.
* "Drop tail": Dropping the newest packet. This is the default. Problems:
    * If one flow greedily hogs the whole queue, everybody's packets get dropped, not just the greedy evil flow's packets.
    * With random arrivals, flows get about the same {{drop rate}}, so FIFO + drop tail preserves the {{ratio of their input demand}} instead of splitting bandwidth evenly.
    * It takes longer for hosts to detect congestion if we drop the tail from the queue (late packets) rather than the head from the queue (early packets).
* "Round robin": scheduling policy where you {{alternate sending one packet from each flow}}.
    * This fixes the greedy-flow problem, because {{each flow gets its own turn}} instead of all flows sharing one FIFO.
    * But it still has two problems:
        * {{Variable packet sizes}}: alternating whole packets gives more bandwidth to the flow with bigger packets. You need to send more packets from flows with smaller packets.
        * {{Packets arriving late}}: a flow whose packets were not there when its turn came gets no credit for the missed turn. Ex. A2 arrives at time 2.1, just after B2 starts sending at time 2.0, so flow A has missed the turn it could have used.
* "Alternate bit ordering": scheduling policy built on a theoretical model where you {{split each packet into individual bits and alternate one bit from each flow}}.
    * The idea: figure out what the finish times would look like if bit-by-bit sending were possible, then {{send whole packets in the order of those finish times}}.
    * Ex. A1 (2 bits), A2 (1 bit), A3 (2 bits), B1 (4 bits), B2 (1 bit) finish bit-by-bit at steps {{3, 5, 9, 8, and 10}}, so the whole-packet order is {{A1, A2, B1, A3, B2}}.
    * Sending those packets whole gives actual finish times {{A1 = 2, A2 = 3, B1 = 7, A3 = 9, B2 = 10}}.
    * "Virtual time": In order to implement this, you track by round number rather than by step number. A round is {{one bit from each pending flow}}, so the number of steps per round {{varies with the number of active flows}}.
        * Rounds are uneven because flows finish and stop taking turns. Ex. A1 and C1 can both finish in round 2 even though their finish steps are {{4 and 6}}.
        * The round number is a weird clock that {{slows down when more flows are pending}}. It is less precise than step counts, but {{easier to compute}}.
        * But that means we can compute a virtual finish time for the overall packet on each packet's arrival. This means we can simply send packets in their entirety in order of {{lowest virtual finish time}} (calculated by emulating bit-by-bit round robin).
        * The virtual time algorithm:
            * Track {{the virtual start time of the last sent packet}} and {{the virtual finish time of the last packet of each flow}}.
            * On receiving a packet: virtual start time = {{the max of the virtual finish time of the last packet in the same flow and the virtual start time of the last sent packet (plus adjustment for how much was sent)}}. Virtual finish time = {{virtual start time + packet size}}.
            * When sending, send the packet with the {{lowest virtual finish time}}.
        * For calculating finish times when queueing needs to be weighted: {{divide the packet size by the flow's weight}}. Virtual finish time = virtual start time + size/weight, so sending N bits from a flow with weight w takes {{N/w rounds}}.
        * Exact weighted fair queueing gets complex with lots of flows, so approximations like {{deficit round robin}} are common. Deficit round robin takes turns between flows while keeping count of {{extra turns owed because of packet sizes}}.
* "Priority queue": scheduling policy where you {{assign priorities to flows}} and always serve the highest-priority flow first.
    * When the queue is full, {{drop a packet from the lowest-priority flow}}. On ties, {{use another drop strategy}}.
    * Strict priority is all-or-nothing: if the higher-priority flow can use the full link, the lower-priority flow gets {{no bandwidth}}.
* "Random Early Detection" (RED): active queue management policy that {{drops packets with a probability based on the average queue length}} instead of waiting for the queue to fill up.
    * Use a {{moving average}} of queue length instead of the instantaneous value, so short bursts matter less and the dropping signal is spread among active connections.
    * Below {{MinThresh}}, drop nothing. Between MinThresh and MaxThresh, the drop probability ramps up to {{MaxP}}. Above {{MaxThresh}}, drop everything.
    * It is "early" because {{hosts get the congestion signal before the queue overflows}}, and "random" because {{every flow faces the dice, so a greedy flow cannot hog the queue}}.
    * "Active queue management": queue algorithms that go beyond {{FIFO + drop tail}}, like RED and fair queueing.

## Exercises
![alt text](image27.png){size=medium}
* Consider the image above. If we use a FIFO scheduling policy and drop-tail drop policy:
    * How many packets/ms will the top flow get out? The bottom flow? {{3.5 pkts/ms; 1.5 pkts/ms}}
    * Under min-max fairness, how many packets/ms out does the top flow deserve? The bottom flow? {{2.5 pkts/ms each}}
* Weighted fair queueing: A gets 3 shares and B gets 1 share. At time 0, A1-A5 arrive (2000 bits each), plus B1 (500 bits), B2 (600 bits), B3 (500 bits), and B4 (400 bits). What is the best order? {{B1, A1, B2, A2, B3, then A3 and B4 in either order, then A4, A5}}
