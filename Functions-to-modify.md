* [tcp_output.c:852](https://github.com/sid1607/linux-3.14.65-src/blob/master/net/ipv4/tcp_output.c#L852) - tcp_transmit_skb - sock, sk_buff, clone_it, gfp_mask
    * Intercept this function to make it deadline aware

* Resources
    * Kernel atomic types - http://www.makelinux.net/books/lkd2/ch09lev1sec1
    * Kernel GDB - http://elinux.org/Debugging_The_Linux_Kernel_Using_Gdb
    * Kernel timers - http://www.ibm.com/developerworks/library/l-timers-list/