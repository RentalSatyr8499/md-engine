* "Encapsulation": wrapping one protocol's data inside another protocol so it can cross a network that would not carry it {{directly}}.
    * Tunnels make distant networks look adjacent by carrying packets between tunnel {{endpoints}}.
    * Encapsulation can add privacy, reachability, or a virtual topology on top of the physical {{network}}.
    * Every layer of wrapping adds overhead and can shrink the usable {{MTU}}.
    * The outer headers guide delivery to the tunnel endpoint, and the inner headers guide delivery after {{decapsulation}}.
* A transparent tunnel or proxy intercepts traffic without each application being configured for the {{proxy}}.
    * Transparency is convenient, but it can break assumptions about the real client {{address}}.
    * Forcing traffic through a cache or auditor is easier at a router than by configuring every {{host}}.
    * Encryption limits transparent proxies because they cannot read or modify protected {{content}}.
* Lower-layer encapsulation is easier to make transparent because applications do not need to {{change}}.
    * A TUN device gives the operating system a virtual IP interface whose packets go to a {{program}}.
    * A TAP device gives a virtual Ethernet interface, including link-layer {{frames}}.
    * Full-tunnel routing sends most traffic through the tunnel, while split tunneling sends only selected {{prefixes}}.
    * Split tunneling is faster for local traffic but may leak traffic outside the protected {{path}}.
* Transport-layer proxies terminate or relay TCP/UDP connections for applications that know to use {{them}}.
    * "SOCKS" is a proxy protocol where a client asks the proxy to connect to a destination {{host}}.
    * SOCKS can carry TCP and, with extra setup, UDP {{datagrams}}.
    * SSH port forwarding carries one TCP connection inside an encrypted SSH {{session}}.
    * Socket-in-socket tricks work by making an application connect to localhost while a helper forwards the {{connection}}.
* "Tor" routes traffic through several relays so no single relay knows both client and {{destination}}.
    * Each relay removes one layer of encryption and learns only the previous and next {{hop}}.
    * Tor resists traffic analysis better than a single proxy, but it is slower and still vulnerable to timing {{correlation}}.
    * Application-layer tells, like logging into a personal account, can identify a user despite network {{anonymity}}.
* GRE is a simple tunneling protocol that can carry many packet types inside IP {{packets}}.
    * IPsec adds authentication and encryption for IP traffic between {{endpoints}}.
    * TCP-in-TCP can perform badly because inner and outer TCP both retransmit and back off after {{loss}}.
* "VLAN": a virtual LAN that separates one physical Ethernet network into isolated broadcast {{domains}}.
    * VLAN tags in Ethernet frames say which virtual network a frame belongs {{to}}.
    * Switches keep VLAN traffic separate unless a router or firewall connects the {{networks}}.
* "MPLS": forwarding by short labels instead of longest-prefix IP {{lookup}}.
    * Routers swap labels hop by hop along a label-switched {{path}}.
    * Label distribution protocols tell neighbors which label to use for a {{destination}}.
    * MPLS tunnels can steer traffic along chosen paths for traffic engineering and fast {{failover}}.
    * A label stack allows nested tunnels, with outer labels for transport and inner labels for {{services}}.
    * MPLS is mostly used inside provider networks, not as the public internet's end-to-end {{protocol}}.
* Choosing an encapsulation depends on what must be carried, who must be fooled, and how much overhead is {{acceptable}}.
    * Higher-layer proxies understand applications better, while lower-layer tunnels carry more kinds of {{traffic}}.
    * NAT-friendly designs often start from inside with outbound connections because inbound reachability is {{limited}}.
