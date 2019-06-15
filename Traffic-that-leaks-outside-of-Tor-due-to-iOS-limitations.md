Due to limitations in UIWebView* and iOS, some types of network traffic are handled outside of the scope of the UIWebView (which Onion Browser configures for Tor) or even outside the scope of the app.

(*Note: we cannot use WKWebView as the method currently used to route traffic over Tor [is not supported in the newer framework](https://github.com/OnionBrowser/OnionBrowser/issues/47).)

---

1. Media files, such as `<audio>` and `<video>` tags or direct HTTP(S) requests to media files that iOS can play natively. When playing the media, the request for the file is made over the clear web, and not via Tor.
2. WebRTC
3. [OCSP certificate verification](https://github.com/OnionBrowser/OnionBrowser/wiki/2019-178:-sites-with-EV-HTTPS-certificates-leak-information-via-OCSP). OCSP verification is only triggered when visiting an EV "green bar" HTTPS site and is handled by iOS itself. [See full description here.](https://github.com/OnionBrowser/OnionBrowser/wiki/2019-178:-sites-with-EV-HTTPS-certificates-leak-information-via-OCSP)

(1) and (2) can be disabled by setting "Strict" mode (in Host Settings), which disables JavaScript and embedded media.

There is no currently-known way to bypass (3).

This is not a comprehensive list; this is the current knowledge of the community and more HTML5 or iOS features may cause similar behavior. Enabling "Strict" mode, as noted above, disables JavaScript should provide adequate protection against JavaScript-based vectors not listed here.