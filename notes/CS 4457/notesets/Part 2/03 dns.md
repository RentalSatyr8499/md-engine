* "Internet exchange" (IX): a shared local network where many ASes connect so they can {{peer}} with each other in one place.
    * Without an exchange, n networks might need about {{n squared}} separate connections to all peer with each other.
    * A "route server" is run by the exchange and collects routes from participants, so each participant needs only {{one}} BGP session to hear many peers' routes.
    * The route server does not usually forward the data itself; packets still go directly to the {{next hop}} named in the route.
* BGP mistakes and hijacking happen because BGP historically trusted announcements about who owned an IP {{prefix}}.
    * A fat-finger mistake is an accidental announcement, while hijacking is announcing someone else's prefix on {{purpose}}.
    * A bad announcement can win because routers prefer the most {{specific}} route, so a longer prefix can steal traffic even with a worse path.
    * Route registries and filters help catch mistakes by checking whether an AS is expected to announce that {{prefix}}.
    * "RPKI" uses public-key signatures to check that a prefix was originated by the authorized {{AS}}.
    * RPKI does not prove every intermediate AS will forward packets {{correctly}}, only that the origin announcement is authorized.
* "DNS": the distributed database that maps human-readable names to records like IP {{addresses}}.
    * Names are hierarchical, read from most specific on the left to the {{root}} on the right.
    * A "zone" is a part of the name tree managed together, like `cs.virginia.edu` under `virginia.edu`, with its own authoritative {{servers}}.
    * Delegation means a parent zone points to child zone servers with {{NS}} records instead of answering for the child itself.
    * An "authoritative" server is the official source for a zone, not a server repeating a {{cached}} answer.
    * A "recursive resolver" does the chasing for a client, asking root, TLD, and authoritative servers until it finds the {{answer}}.
    * Resolvers cache answers for the record's {{TTL}}, which makes DNS fast but means changes can take time to appear.
    * Root servers mostly give referrals to the right {{TLD}} servers, like `.edu`, rather than final answers.
    * Anycast lets many physical root servers share one IP address, so queries go to a nearby {{instance}}.
* DNS records have a name, type, class, TTL, and record {{data}}.
    * `A` and `AAAA` records map a name to an IPv4 or IPv6 {{address}}.
    * `CNAME` makes one name an alias for another {{name}}, and resolvers then look up the target.
    * `NS` records name the authoritative servers for a delegated {{zone}}.
    * `MX` records name mail servers for a domain, with a preference number where lower is {{better}}.
    * `TXT` records carry arbitrary text and are often used for verification and mail {{policy}}.
    * `SRV` records say which host and port provide a named {{service}}.
    * Primary and secondary authoritative servers copy zone data so one server failure does not make the zone {{unreachable}}.
* DNS messages contain a header plus question, answer, authority, and additional {{sections}}.
    * The question section asks for a name and record {{type}}.
    * The answer section contains records that directly answer the {{question}}.
    * The authority section can point to the servers responsible for the relevant {{zone}}.
    * The additional section carries helpful extra records, like addresses for named {{servers}}.
    * Name compression replaces a repeated suffix with a pointer to where that suffix appeared {{earlier}} in the message.
    * DNS usually runs over UDP for speed, but large answers may need TCP or EDNS to avoid {{truncation}}.
* Reverse DNS maps an IP address back to a {{name}} using special zones like `in-addr.arpa`.
    * Reverse records are controlled by whoever controls the address block, not necessarily by the owner of the forward {{name}}.
* "Internationalized domain names" let names use non-ASCII characters by encoding them into ASCII labels starting with {{xn--}}.
    * Homograph attacks use lookalike characters from different scripts to make a fake name look {{real}}.
* "Cache poisoning" tricks a resolver into caching a fake record, so later clients get the attacker's {{answer}}.
    * The attacker races the real authoritative server and guesses details like the query ID and source {{port}}.
    * Random query IDs and source ports make forged replies harder to {{guess}}.
    * "DNSSEC" signs records so a validating resolver can check that answers really came from the zone {{owner}}.
    * DNSSEC gives authenticity and integrity, but it does not hide queries with {{encryption}}.
