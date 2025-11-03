## Networks in the wild
- https://blog.cloudflare.com/measuring-network-connections-at-scale/

## Website Delivery
0. Optimizing for worst case delivery means using the default protocols (TCP/TLS over IPv4) with either default or more
   restrictive parameters. No QUIC or generous buffer sizes are considered in this analysis;
1. The default congestion window for TCP on most Linux distros/servers/CDNs (`initcwnd` on sysconf) is 10 packets;
2. The maximum size of a non-jumbo Ethernet Frame is 1500. [IPv4 overhead](https://en.wikipedia.org/wiki/IPv4#Packet_structure)
   will eat 16 bytes out of this, and [TCP will eat another 24 bytes](https://en.wikipedia.org/wiki/Transmission_Control_Protocol#TCP_segment_structure);
3. This means that in the best case scenario we have 1460 usable bytes per packet to deliver our website;
4. A more conservative estimate, taking into account restrictive links with lower MTUs as well as encapsulation overhead that
   other protocols might add, would be something like 1200 usable bytes per packet;
5. This means that within a standard congestion window, we have between 12000 and 14600 bytes to fit our website;
6. If the website needs to be bigger than this, the you should try to fit everything that sits [above the fold](https://en.wikipedia.org/wiki/Above_the_fold) within the congestion window;
7. This budget needs to account for all uncompressed HTTP headers + a possibly compressed body;

### References
0. https://hpbn.co/building-blocks-of-tcp/#slow-start
0. https://endtimes.dev/why-your-website-should-be-under-14kb-in-size/
0. https://www.cdnplanet.com/blog/initcwnd-settings-major-cdn-providers/


## Caching
- https://hazelweakly.me/blog/cache-me-not-cache-me-cache-me-not/
- https://calpaterson.com/ttl-hell.html


## kTLS
- Maybe this can be used to add TLS to Varnish
- Maybe this can be used to enable eBPF visibility into TLSed Redbean traffic

### References
0. https://docs.kernel.org/networking/tls-offload.html
0. https://github.com/oracle/ktls-utils (userland handshake agent)


# Solution Handbooks
## [Envoy](https://github.com/envoyproxy/envoy)
## [Varnish](https://varnish-cache.org/)
## [Redbean](https://redbean.dev/)