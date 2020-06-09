  
## Motivation for Highspeed

   *  Achieve high per-connection throughput without requiring
      unrealistically low packet loss rates.
   *  Reach high throughput reasonably quickly when in slow-start.
   *  Reach high throughput without overly long delays when recovering
      from multiple retransmit timeouts, or when ramping-up from a
      period with small congestion windows.
   *  No additional feedback or support required from routers
   *  No additional feedback required from TCP receivers.
   *  TCP-compatible performance in environments with moderate or high
      congestion (e.g., packet drop rates of 1% or higher)
   *  Performance at least as good as Standard TCP in environments with
      moderate or high congestion.
   *  Acceptable transient performance, in terms of increases in the
      congestion window in one round-trip time, responses to severe
      congestion, and convergence times to fairness.


  Ref. [RFC 3649](https://tools.ietf.org/html/rfc3649)


[How is TCP is different from HSTCP](https://github.com/mohdrahil7/High-Speed/wiki/How-HSTcp-different-from-Standard-Tcp)





