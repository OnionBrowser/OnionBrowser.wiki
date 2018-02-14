##### Table of Contents  
[I'm stuck on the loading screen](#stuck)  
[Using Bridges](#bridges)  
[Can I use this to access &lt;Netflix, Pandora, BBC streaming, other streaming service, etc.&gt;?](#streaming)  
[How do I access &lt;Silk Road, BlackMarket, other onion site, etc.&gt;?](#hidserv)  
[I'm having trouble accessing &lt;name of hidden service&gt;.](#onion_trouble)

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

Due to the secrecy of some onion sites and the <a href="https://trac.torproject.org/projects/tor/wiki/doc/HiddenServiceNames">semi-random &ldquo;.onion&rdquo; domain name</a>, it is often hard to know the address of the site you&rsquo;re looking for and if the site you’re going to is the real deal or if it’s a fake.

We do not provide a directory for &ldquo;.onion&rsquo; websites and cannot direct you to the onion site you are asking about. For what it’s worth, Onion Browser does come with several built-in bookmarks, including several well-known onion sites.

<a name="onion_trouble"/>
## I'm having trouble accessing &lt;name of hidden service&gt;.

First make sure your iOS device is updating it's time automatically (Settings&rarr;General&rarr;Date &amp; Time&rarr;Set Automatically), since connections to .onion sites require accurate system time.

Second, try accessing another hidden service &mdash; such as <a href="http://tigas3l7uusztiqu.onion/onionbrowser/">the hidden service for the Onion Browser website</a> (<code>tigas3l7uusztiqu.onion/onionbrowser</code>) or the <a href="http://idnxcnkne4qt76tg.onion/">hidden service for the Tor Project website</a> (<code>idnxcnkne4qt76tg.onion</code>) &mdash; to see if it's an issue with the hidden service you're trying to use. If you can connect to other services, the one you are trying to access may actually be offline &mdash; which is not an Onion Browser issue.

As mentioned <a href="https://blog.torproject.org/blog/tor-weekly-news-%E2%80%94-january-29th-2014">the Tor Help Desk Roundup in this post,</a> "Hidden services are solely under the responsibility of their operators and they are the only one that can do something when a hidden service goes offline."

---

<a name="bridges"/>
## Using Bridges

<p>If you are in an area where Tor traffic might be blocked, bridges <i>might</i> help with connection issues. (Note, networks and countries that block Tor via <a href="https://blog.torproject.org/category/tags/deep-packet-inspection">deep packet inspection</a> will still render the app unusable.) For more information, read <a href="https://www.torproject.org/docs/bridges.html">the Tor Project's documentation on bridges</a>.</p>
<p>You can add bridges to Onion Browser in a couple ways::</p>
<ul>
<li><b>The first time you open Onion Browser</b>: Press "Use Bridges" on the screen that mentions bridges.</li>
<li><b>While connecting as the app starts up</b>: Press the gear icon in the upper-right of the loading screen.</li>
<li><b>Any time after the app has initially connected</b>: Press the "options" button in the toolbar and click on "Bridge Configuration".</li>
</ul>
<p>We recommend the use of the built-in "obfs4" and "meek" bridges. If you still can't connect, you can try using custom bridges that you can get from the Tor Project website:</p>
<ol>
<li>Visit <a href="https://bridges.torproject.org/">https://bridges.torproject.org/</a> and complete the CAPTCHA on the page. You will then see a page (like the image below) that contains several "bridge lines". You can copy this text and send it to yourself. Alternatively, you can click the "Show QR Code" button and open and use your iPhone camera to use the QR code (in step 4 below).<br>
<a href="https://raw.githubusercontent.com/wiki/mtigas/OnionBrowser/files/bridges_0.png"><img style="border:1px solid #000;width:50px" src="https://raw.githubusercontent.com/wiki/mtigas/OnionBrowser/files/bridges_0.png"></a></li>
<li>Open the Bridges menu as per the bullet points above.</li>
<li>Select "Custom Bridges" in the main bridge menu:<br>
<a href="https://raw.githubusercontent.com/wiki/mtigas/OnionBrowser/files/bridges_1.png"><img width="50" src="https://raw.githubusercontent.com/wiki/mtigas/OnionBrowser/files/bridges_1.png"></a></li>
<li>Paste the bridge lines into the lower text box (like the gray example text). Alternatively, you can click the camera icon in the upper-right and take a picture of the QR code from the page in step 1<br>
<a href="https://raw.githubusercontent.com/wiki/mtigas/OnionBrowser/files/bridges_2.png"><img width="50" src="https://raw.githubusercontent.com/wiki/mtigas/OnionBrowser/files/bridges_2.png"></a></li>

</ol>
<p>If you find that the app still gets stuck while conncting, go back to the bridges menu, double-check your work, and then restart the app. You can also try switching back to "No Bridges" or try another one of the built-in bridge types.</p>
