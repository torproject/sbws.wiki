I can download a 90 MB file hosted on the same machine as the `sbws server` from the machine running the `sbws client` at 7.22 MB/s. That's 56 Mbps. No Tor. Just an HTTP request.

As you can see in [this graph](https://share.riseup.net/#yAhiHktoTI7r_Pyk3E9RMg), sbws can't seem to measure any relay after than about 1600 KB. At this time, the bwauths measure my helper exit to have a bw of about 1600. [consensus health](https://consensus-health.torproject.org/consensus-health-2018-04-13-18-00.html#6B4ABE3FA1D4D0D4AEF2FD6C535891333591D06E) (huge page).

Neither the sbws client or server process use more than about 1% CPU. Their Tor processes also don't get anywhere close to max CPU.