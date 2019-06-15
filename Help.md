This page details some common issues in Onion Browser, and what you can do if you have any problems.

Please see https://github.com/OnionBrowser/OnionBrowser/issues for a current list of known bugs, other known issues, and new features in development.

##### Table of Contents  
FAQs:
* [I'm stuck on the loading screen](#stuck)  
* [Can I use this to access &lt;Netflix, Pandora, BBC streaming, other streaming service, etc.&gt;?](#streaming)  
* [How do I access &lt;Silk Road, BlackMarket, other onion site, etc.&gt;?](#hidserv)  
* [I'm having trouble accessing &lt;name of hidden service&gt;.](#onion_trouble)  

Settings:
* [Using Bridges](#bridges)

[force_quit]: http://support.apple.com/kb/ht5137

---

<a name="stuck"/>
  
## I'm stuck on the loading screen

Try [force-quitting the app][force_quit] and opening it again.

(Your network provider may be blocking connections to Tor. If you are an advanced Tor user and would like to try using "bridge" nodes to access Tor: see the [**Using Bridges**](#bridges) section below.)

---

<a name="streaming"/>

## Can I use this to access &lt;Netflix, Pandora, BBC streaming, other streaming service, etc.&gt;?

**No.** These services generally require using a dedicated app (instead of a web browser) to access streaming content on mobile devices. Using Onion Browser to access these streams is not supported, and attempts to use these sites may reveal your real IP address.

<a name="hidserv"/>

## How do I access &lt;Silk Road, BlackMarket, other onion site, etc.&gt;?

Due to the secrecy of some onion sites and the <a href="https://trac.torproject.org/projects/tor/wiki/doc/HiddenServiceNames">semi-random &ldquo;.onion&rdquo; domain name</a>, it is often hard to know the real address of the onion site, and if the site you’re going to is real or a fake.

We do not provide a directory for &ldquo;.onion&rsquo; websites and cannot direct you to the onion site you are asking about. For what it’s worth, Onion Browser does come with several built-in bookmarks, including several well-known onion sites.

<a name="onion_trouble"/>

## I'm having trouble accessing &lt;name of hidden service&gt;.

First make sure your iOS device is updating it's time automatically (Settings&rarr;General&rarr;Date &amp; Time&rarr;Set Automatically), since connections to .onion sites require accurate system time.

Second, try accessing another hidden service &mdash; such as the <a href="http://idnxcnkne4qt76tg.onion/">hidden service for the Tor Project website</a> (<code>idnxcnkne4qt76tg.onion</code>) &mdash; to see if it's an issue with the hidden service you're trying to use. If you can connect to other services, the onion site you are trying to access may actually be offline. <a href="https://blog.torproject.org/blog/tor-weekly-news-%E2%80%94-january-29th-2014">The Tor Help Desk</a> has previously said that "hidden services are solely under the responsibility of their operators and they are the only one that can do something when a hidden service goes offline."

---

<a name="bridges"/>

## Using Bridges

If you are in an area where Tor traffic might be blocked, bridges <i>might</i> help with connection issues. (Note, networks and countries that block Tor via <a href="https://blog.torproject.org/category/tags/deep-packet-inspection">deep packet inspection</a> will still render the app unusable.) For more information, read <a href="https://www.torproject.org/docs/bridges.html">the Tor Project's documentation on bridges</a>.

---

## Other issues

Please see https://github.com/OnionBrowser/OnionBrowser/issues for a current list of known bugs, other known issues, and new features in development.