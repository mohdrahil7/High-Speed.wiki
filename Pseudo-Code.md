Remember 2 imp formula :
* for increasing cwnd, 
  cwnd = cwnd + a(cwnd)
* during congestion, cwnd = (1 − b(cwnd)) × cwnd
* if cwnd ≤ Low _Window,  use standard TCP , a(cwnd)=1 and b(cwnd)=0.5
* if (cwnd > Low _Window ) ∧ (cwnd ≤ High_Window )
 b(cwnd) = (log (cwnd)−log (Low _Window ))(High_Decrease − 0.5) (log (High_Window )−log (Low _Window )) + 0.5a(cwnd) = w 2 × p(cwnd) × 2 × b(cwnd)/(2 − b(cwnd))
p(cwnd) = 0.078/w^1.2
* ifcwnd > High_Window
b(cwnd) = High_Decrease
a(cwnd) = High_Window 2 × High_P × 2 × b(w )/(2 − b(w ))