## Overview
TLS Renegotiation is a feature of [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) that allows a both sides of a secure connection to renegotiate the terms.  This feature is one of the most problematic and fragile parts of TLS, and infamously resulted in the 2009 [SSL/TLS Renegotiation Attack (CVE-2009-3555)](https://nvd.nist.gov/vuln/detail/cve-2009-3555).  Renegotiation was completely removed in the latest version of TLS (v1.3).   However, the Logbook server relies on this feature to function.   It may be possible to use the new TLSv1.3 Post-Handshake Authentication (PHA) instead at some point in the future, but at the moment PHA appears to be poorly supported.

Problems relating to Renegotiation seem to crop up with every Logbook server or client upgrade.  Renegotiation is needed to allow the logbook server to use one-way TLS for most of the server, but allow two-way TLS for a single resource path (/incoming).  TLS Renegotiation occurs when a TLS session upgrades from one-way to two-way.  In summary:

 - To submit a log entry an HTTP PUT request is sent to the logbooks server at path /incoming
 - To ensure only authorized users are making log entries the PUT request is required to be done using two-way TLS (with client certificates)
 - The wrinkle is that the logbook server only requires one-way TLS for all URL paths EXCEPT that one special path /incoming
 

## Problems
TLS Renegotiation turns out to be a very dark seedy corner of how TLS works and has historically been very problematic. It results in a two-step process where first the client app must establish a one-way TLS connection with the logbook server, then perform a renegotiation to two-way.  The exact details of how this works changes depending on TLS version, HTTP version, and server and client versions (Apache httpd server and Java client libraries).

Early implementations of TLS Renegotiation attempted to minimize back and forth requests by simply holding the original PUT request in a cache server side while the renegotiation occurred.  This turned out to be very problematic because the request could be very large and [overflow the server cache/buffer](https://stackoverflow.com/questions/14281628/ssl-renegotiation-with-client-certificate-causes-server-buffer-overflow/15394058#15394058). 

An HTTP/1.1 Expect header was introduced to help with the cache overflow problem.

Starting with TLSv1.3 TLS Renegotiation is not supported.  TLSv1.3 introduced Post-Handshake Authentication (HPA), which supersedes use of TLS Renegotiation, but this does not play nice with Java and HTTP/2.


Other common issues that may get in the way while troubleshooting:
 - The client cert expires periodically
 - The client cert key size (encryption) may be too weak with a newer more strict logbook server (this was the case this time)