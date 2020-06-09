   HSTCP vs Standard TCP(Tcp Reno)

   For Standard TCP, a(w) = 1 and b(w) = 1/2, regardless of the value of w.

   HighSpeed TCP uses the same values of a(w) and b(w) for w <= Low_Window(i.e. 38) And
   following relationship between a(w) and b(w) for larger values of  w = High_Window:

        a(w) = High_Window^2 * High_P * 2 * b(w)/(2-b(w)). 

   From [FRS02], we let b(w) vary linearly as the log of w, as follows:

        b(w) = (High_Decrease - 0.5) (log(w)-log(W)) / (log(W_1)-log(W)) + 0.5,

   for W = Low_window and W_1 = High_window.


[Variables in HSTCP](https://github.com/mohdrahil7/High-Speed/wiki/Variables-in-HSTCP)