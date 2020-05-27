Welcome to the High-Speed wiki!

**Introduction**:- HSTCP (HighSpeed TCP) is a congestion control algorithm protocol defined in the [RFC 3649](https://tools.ietf.org/html/rfc3649) for Transfer Control Protocol. The HighSpeed TCP which is a modification to TCP's congestion control mechanism and it's proposed for TCP connections that deal with 
large congestion windows sizes.

Some of the characteristics of the standard TCP are as follows

    The average congestion window for Standard TCP is approximately 1.2/sqrt(p) segments, where p stands for the packet loss rate.

    However, this estimation is quite unrealistic as it does not meet the requirements of current networks. This is due to the fact that such an estimation of the congestion window expects a bit error of 2*10^(-14)(hence avoiding re-transmissions and thus increased congestion).
[Motivation for High Speed](https://github.com/mohdrahil7/High-Speed/wiki/_new)
[How is TCP is different from HSTCP](https://github.com/mohdrahil7/High-Speed/wiki/_new)
