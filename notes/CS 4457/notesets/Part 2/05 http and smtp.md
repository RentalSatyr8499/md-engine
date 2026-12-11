* "URL" or "URI": the name for a web resource, with parts like scheme, host, port, path, and {{query}}.
    * The scheme says which protocol to use, like `http` or {{https}}.
    * The host names the server, and DNS turns that name into an IP {{address}}.
    * The path selects a resource on that server, while the query carries extra {{parameters}}.
* HTTP is a request-response protocol where a client sends a request and a server sends a {{response}}.
    * An HTTP/1.1 request starts with a method, target, and version, followed by {{headers}}.
    * Headers carry metadata like `Host`, `Content-Type`, cookies, and cache {{rules}}.
    * A blank line ends the headers, and the body, if any, comes {{after}} it.
    * The `Host` header lets one IP address serve many websites by naming the intended {{site}}.
    * Status codes summarize the result, like 200 for success, 404 for not found, and 500 for server {{error}}.
    * Redirects tell the client to ask again at a different {{URL}}.
* HTTP methods describe what the client wants to do to a {{resource}}.
    * `GET` retrieves a resource and should be safe, meaning it should not change server {{state}}.
    * `HEAD` is like `GET` but returns headers without the {{body}}.
    * `POST` submits data for processing and may create or change {{state}}.
    * Idempotent methods can be repeated with the same effect, which makes retries {{safer}}.
    * HTML forms use `GET` for searchable queries and `POST` for larger or state-changing {{submissions}}.
* HTTP/1.1 keep-alive reuses one TCP connection for multiple requests instead of reconnecting every {{time}}.
    * Chunked transfer coding sends a body in pieces when the total length is not known in {{advance}}.
    * Pipelining sends several requests before responses arrive, but responses still have to come back in {{order}}.
    * HTTP/2 multiplexes many streams over one connection so one slow response blocks the others {{less}}.
    * HTTP/3 runs over QUIC/UDP to reduce connection setup and head-of-line {{blocking}}.
* HTTP caching stores responses so later requests can avoid going back to the origin {{server}}.
    * Fresh cached responses can be reused until they become {{stale}}.
    * Validators like `ETag` let a cache ask whether its copy is still {{current}}.
    * A conditional request can get `304 Not Modified`, meaning the cached body is still {{good}}.
    * `Cache-Control` tells caches what may be stored, for how long, and whether it must be {{revalidated}}.
* HTTP itself is stateless, so cookies and session IDs are how servers remember a {{client}}.
    * A server sends `Set-Cookie`, and the browser returns the cookie on later requests to that {{site}}.
    * Third-party cookies helped track users across sites, so browsers increasingly {{restrict}} them.
* A forward proxy sits near clients and makes requests on their {{behalf}}.
    * A reverse proxy sits near servers and hides or balances the real backend {{servers}}.
    * `CONNECT` asks a proxy to open a raw TCP tunnel, often for {{HTTPS}}.
    * "REST" is a style where resources are named by URLs and manipulated with standard HTTP {{methods}}.
* Email separates composing, submitting, relaying, storing, and reading {{messages}}.
    * The "MUA" is the user's mail program, where mail is read and {{written}}.
    * The submission server accepts outgoing mail from authenticated users and hands it to the relay {{system}}.
    * An "MTA" relays mail toward the recipient domain by looking up its {{MX}} records.
    * The receiving system stores mail until the recipient's MUA fetches it with IMAP or {{POP3}}.
* SMTP is the protocol MTAs use to transfer mail between {{servers}}.
    * `MAIL FROM` gives the envelope sender used for bounce {{messages}}.
    * `RCPT TO` gives an envelope recipient, separate from the visible `To` {{header}}.
    * `DATA` starts the message headers and body, ending with a line containing only a {{dot}}.
    * `Received` headers are added by relays and help trace the path a message {{took}}.
    * Temporary SMTP errors mean retry later, while permanent errors usually produce a {{bounce}}.
* IMAP keeps mail on the server and syncs folders across devices, while POP3 traditionally downloads mail to one {{client}}.
    * SPF lets a domain list which servers may send mail for its envelope {{domain}}.
    * DKIM adds a cryptographic signature so receivers can verify selected headers and the {{body}}.
    * DMARC ties SPF/DKIM results to the visible `From` domain and tells receivers what to do with {{failures}}.
    * Greylisting temporarily rejects unknown senders, betting real MTAs will retry and spam bots often will {{not}}.
    * SMTP over TLS encrypts the hop between servers, but each relay can still read the {{message}}.
