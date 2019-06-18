This is tracked in [issue 117](https://github.com/OnionBrowser/OnionBrowser/issues/117).

[WebRTC](https://en.wikipedia.org/wiki/WebRTC) is a browser feature that is used by websites to provide real-time communication (chatrooms, in-browser audio calls, video calls, P2P features) in a more robust way than previous browser technologies allowed.

iOS handles WebRTC connections specially, which means that these connections cannot be controlled by Onion Browser ([like several other iOS-handled connections](https://github.com/OnionBrowser/OnionBrowser/wiki/Traffic-that-leaks-outside-of-Tor-due-to-iOS-limitations)). Unfortunately, this means that all WebRTC connections will use the normal internet connection of the device -- this traffic is not routed over Tor, and any site using such features would know your real IP address.

---

**Notes:**

* If you use a VPN, the IP address revealed will be your VPN address and not your native IP address.

* The only known way to prevent WebRTC features from being utilized is to set "Strict" security mode in Onion Browser. This will disable Javascript and prevent WebRTC code from being executed.
  * Please see here for screenshots & instructions on how to set Strict security mode: https://github.com/OnionBrowser/OnionBrowser/issues/117#issuecomment-500170915