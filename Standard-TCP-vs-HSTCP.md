A standard TCP flow in congestion avoidance increases its
window by at most one packet per round-trip time and a multiplicative decrease of halving the current congestion
window but in case of HSTCP : the congestion window increase by a(cwnd) segments per
round-trip time in the absence of congestion.
cwnd = cwnd + a(cwnd), where a(w) is 1 for standard TCP. In case of congestion the congestion window is reduced by
b(cwnd) as:
cwnd = (1 − b(cwnd)) ∗ cwnd, where b(w) is 0.5 for standard TCP.