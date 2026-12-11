* "Firewall": a filter placed between networks to allow some traffic and block {{other}} traffic.
    * Placement matters because a firewall can only enforce policy on traffic that passes {{through}} it.
    * Zones of trust separate areas like the internet, a DMZ for public servers, and the internal {{network}}.
    * Default-deny rules are safer because anything not explicitly allowed is {{blocked}}.
    * Rule order matters when an early broad rule matches before a later specific {{rule}}.
* A "stateless firewall" judges each packet by fields like addresses, ports, protocol, and TCP {{flags}}.
    * Stateless rules can block unsolicited inbound connections while allowing replies only if the reply traffic matches a {{rule}}.
    * It cannot reliably tell whether an inbound packet belongs to an earlier outbound {{connection}}.
    * Fragmentation can hide transport headers in later fragments, making simple packet matching {{harder}}.
    * Ambiguous packets are dangerous when the firewall and endpoint interpret them {{differently}}.
* Higher-level filtering inspects application data, like HTTP requests, instead of only packet {{headers}}.
    * A web application firewall looks for attacks in URLs, headers, and request {{bodies}}.
    * "Request stuffing" or smuggling exploits disagreement about where one request ends and the next {{begins}}.
    * If a front-end and back-end split requests differently, an attacker can sneak a second request past the {{filter}}.
    * Encryption limits inspection unless the firewall terminates TLS and becomes a trusted {{endpoint}}.
* A "stateful firewall" tracks connections and allows packets that belong to known {{flows}}.
    * Connection tracking remembers the 5-tuple and state, like SYN seen, established, or {{closing}}.
    * Replies to outbound connections can be allowed without opening the same port to everyone {{else}}.
    * Related connections, like some FTP data channels, may be allowed because they are tied to an existing control {{connection}}.
    * State entries time out so idle or dead connections do not fill the table {{forever}}.
    * Keeping state costs memory and creates a target for SYN floods that open many half-finished {{connections}}.
    * SYN cookies let a server avoid storing full state until the client proves it can complete the {{handshake}}.
* "NAT": rewriting private internal addresses and ports into a public address and port so many hosts can share one public {{IP}}.
    * Outbound packets get a NAT table entry, and replies are rewritten back to the internal {{host}}.
    * Unsolicited inbound packets usually fail because there is no NAT entry telling the router where they should {{go}}.
    * Endpoint-independent mapping reuses the same public port for one internal socket talking to many {{destinations}}.
    * Mapping is about address translation, while filtering is about which outside hosts may use that {{mapping}}.
    * Running a server behind NAT needs port forwarding, a relay, or a protocol that asks the router to open a {{mapping}}.
    * NAT traversal tricks coordinate both sides to create mappings and learn each other's public {{endpoint}}.
    * Nested NATs make traversal harder because there are multiple translation layers to {{cross}}.
    * NAT breaks the simple end-to-end model because inside hosts are not directly reachable by their private {{addresses}}.
* "IDS" means intrusion detection system: it watches traffic or logs and alerts on suspicious {{behavior}}.
    * An IPS goes further and can block traffic inline instead of only sending an {{alert}}.
    * Signature rules match known attack patterns, while anomaly detection looks for unusual {{behavior}}.
    * More inspection can catch more attacks, but it also adds latency, cost, and false {{positives}}.
