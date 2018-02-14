<h3 id="stuck">The browser is stuck: links don't work &amp; typing in an address doesn't do anything.</h3>
<p>Try <a href="http://support.apple.com/kb/ht5137">force-quitting the app</a> and opening it again.</p>

<p>(The way Tor is is implemented in this app can conflict with the way iOS handles "sleeping" apps. This problem sometimes happens when the phone goes to sleep or if you go to another app and then come back.)</p>
<h3>The app is stuck on &ldquo;Connecting&hellip;&rdquo;</h3>
<p>Try <a href="http://support.apple.com/kb/ht5137">force-quitting the app</a> and opening it again.</p>


<p>(Your network provider may be blocking connections to Tor. If you are an advanced Tor user and would like to try using "bridge" nodes to access Tor:  see the "<b>Using Bridges</b>" section below.)</p>

<hr />

<h3 id="streaming">Can I use this to access &lt;Netflix, Pandora, BBC streaming, other streaming service, etc.&gt;?</h3>
<p><b>No.</b> These services generally require using a dedicated app (instead of a web browser) to access streaming content on mobile devices. Using Onion Browser to access these streams is not currently supported.</p>

<h3 id="hidserv">How do I access &lt;Silk Road, BlackMarket, other hidden service, etc.&gt;?</h3>
<p>Due to the secrecy of these sites and the <a href="https://trac.torproject.org/projects/tor/wiki/doc/HiddenServiceNames">semi-random &ldquo;.onion&rdquo; domain name</a>, it is often hard to know the address of the site you&rsquo;re looking for and if the site you’re going to is the real deal or if it’s a fake.</p>
<p>But I&rsquo;m not a qualified directory for &ldquo;.onion&rsquo; websites and likely don&rsquo;t use the hidden website you are asking about. For what it’s worth, Onion Browser does come with several built-in bookmarks that I&rsquo;ve selected and some of these do contain links to a variety of ".onion" sites, curated by folks around the internet. &ldquo;The Cleaned Hidden Wiki&rdquo; and &ldquo;Reddit /r/onions&rdquo; are both good places to start.</p>
<p>Searching the internet (via <a href="https://duckduckgo.com/">DuckDuckGo</a> or Google) or checking Wikipedia (for more prominent sites) will be your best bet.</p>

<h3 id="onion_trouble">I'm having trouble accessing &lt;name of hidden service&gt;.</h3>
<p>First make sure your iOS device is updating it's time automatically (Settings&rarr;General&rarr;Date &amp; Time&rarr;Set Automatically), since connections to .onion sites require accurate system time.</p>
<p>Second, try accessing another hidden service &mdash; such as <a href="http://tigas3l7uusztiqu.onion/onionbrowser/">the hidden service for the Onion Browser website</a> (<code>tigas3l7uusztiqu.onion/onionbrowser</code>) or the <a href="http://idnxcnkne4qt76tg.onion/">hidden service for the Tor Project website</a> (<code>idnxcnkne4qt76tg.onion</code>) &mdash; to see if it's an issue with the hidden service you're trying to use. If you can connect to other services, the one you are trying to access may be down. As mentioned <a href="https://blog.torproject.org/blog/tor-weekly-news-%E2%80%94-january-29th-2014">the Tor Help Desk Roundup in this post,</a> "Hidden services are solely under the responsibility of their operators and they are the only one that can do something when a hidden service goes offline."</blockquote>

<hr />

<h3 id="refund">Still doesn’t work. Can I get a refund?</h3>
<p>Apple can give you a refund if the app isn’t working for you. <a href="http://www.imore.com/how-to-get-refund-itunes-app-store">Click here for info on how to request a refund.</a></p>
<p>There's no guarantee that Apple will provide a refund in every case, but it’s still worth trying if you’ve tried everything else. Other issues with the App Store or your Apple ID should <a href="http://www.apple.com/support/itunes/contact/">go to Apple iTunes Support</a>.</p>
</section>
<section id="bridges">
<h3>Using Bridges</h3>
<p>In a nutshell, bridges allow you to connect to Tor via unpublished relays &mdash; if you are in an area where Tor traffic might be blocked, this <i>might</i> help with connection issues. (Note, networks and countries that block Tor via <a href="https://blog.torproject.org/category/tags/deep-packet-inspection">deep packet inspection</a> will still render the app unusable.) For more information, read <a href="https://www.torproject.org/docs/bridges.html">the Tor Project's documentation on bridges</a>.</p>
<p>Onion Browser has a (very rough) interface for configuring the use of Tor bridges. There are two ways to access this menu:</p>
<ul><li><b>While &ldquo;Connecting&hellip;&rdquo; as the app starts up</b>: Press the "options" button in the toolbar.</li>
<li><b>Any time after the app has initially connected</b>: Press the "options" button in the toolbar to bring up the Settings menu. Scroll down to the bottom and press the button to access the bridges menu.</li>
</ul>
<p>How to configure bridges:</p>
<ol>
<li>Visit <a href="https://bridges.torproject.org/">https://bridges.torproject.org/</a> and complete the CAPTCHA on the page. You will then see a page (like the image below) that contains several "bridge lines". Write this down somewhere or keep this page on-hand somewhere. (If you have trouble with this page and have a GMail or Yahoo e-mail address, you can follow the alternative instructions on that page to receive "bridge lines" via e-mail.)<br>
<img style="border:1px solid #000" src="https://cdn.tig.as/files/20120909/bridges000.png"></li>
<li>Open the Bridges menu as per the bullet points above.<br>
<a href="https://cdn.tig.as/files/20120909/bridges001.png"><img style="border:1px solid #000;width:50px" src="https://cdn.tig.as/files/20120909/bridges001-sm.png"></a></li>
<li>Tap "Edit" to and then the "+" sign to add a line to this menu.<br>
<a href="https://cdn.tig.as/files/20120909/bridges002.png"><img style="border:1px solid #000;width:50px" src="https://cdn.tig.as/files/20120909/bridges002-sm.png"></a></li>
<li>Tap the item you just created to edit it.<br>
<a href="https://cdn.tig.as/files/20120909/bridges003.png"><img style="border:1px solid #000;width:50px" src="https://cdn.tig.as/files/20120909/bridges003-sm.png"></a></li>
<li>Go back to the "bridge lines" you got in Step 1. For the first "bridge line", copy the address and port portion of the line &mdash; basically everything after the word "bridge" into the text box.<br>
<a href="https://cdn.tig.as/files/20120909/bridges004.png"><img style="border:1px solid #000;width:50px" src="https://cdn.tig.as/files/20120909/bridges004-sm.png"></a></li>
<li>Press "Done". Repeat steps 3-5 for each "bridge line" you got. The result should be something like the following screenshot. Press "Back". Restarting the app is optional but highly recommended to make sure you are actually using the newly-configured bridges.<br>
<a href="https://cdn.tig.as/files/20120909/bridges005.png"><img style="border:1px solid #000;width:50px" src="https://cdn.tig.as/files/20120909/bridges005-sm.png"></a></li>

</ol>
<p>If you find that the app gets stuck at "Connecting..." and it did not before, go back to the bridges menu, double-check your work, and then restart the app. If this still happens, remove all bridge lines and then restart the app.</p>
