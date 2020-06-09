Remember 2 imp formula :
* for increasing cwnd

 
  cwnd = cwnd \+ a\(cwnd\)


* during congestion, 


  _cwnd = (1 − b(cwnd)) \* cwnd_


* if _cwnd ≤ Low_Window_ , 
  
  use standard TCP , a\(cwnd\)=1 and b\(cwnd\)=0.5

* if (_cwnd \> Low_Window_ ) \^ (_cwnd ≤ High_Window_ )


  b(cwnd) = _(High_Decrease − 0.5) \*(log(cwnd)−log(Low_Window ))\/{(log(High_Window )−log(Low_Window ))_ \+ 0.5


  a(cwnd) = w<sup>2</sup> \* p(cwnd) \* 2 \* b(cwnd)\/(2 - b(cwnd))


  p(cwnd) = 0.078/w<sup>1.2</sup>


* if(cwnd > High_Window)

  b(cwnd) = High_Decrease

  a(cwnd) = High_Window<sup>2</sup> \* High_P \* 2 \* b(w )/(2 − b(w ))


[Graph comparison: HSTCP in Linux vs HSTCP in ns3](https://github.com/mohdrahil7/High-Speed/wiki/Graph-comparison:-HSTCP-in-Linux-vs-HSTCP-in-ns3)