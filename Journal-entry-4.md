<html>
<body>
<!--StartFragment--><p data-start="406" data-end="465">.</p>
<hr data-start="467" data-end="470">
<h1 data-start="472" data-end="497">📘 Tech Journal Entry</h1>
<h1 data-start="498" data-end="538">Lab 3-3 — DHCP Server in Packet Tracer</h1>
<hr data-start="540" data-end="543">
<h2 data-start="545" data-end="558">🎯 Purpose</h2>
<p data-start="560" data-end="690">Configure a DHCP Server in Packet Tracer to dynamically assign IP addresses to VLANs instead of manually configuring every client.</p>
<hr data-start="692" data-end="695">
<h2 data-start="697" data-end="740">🏗️ Creating DHCP Pools in Packet Tracer</h2>
<h3 data-start="742" data-end="751">Steps</h3>
<ol data-start="753" data-end="847">
<li data-start="753" data-end="772">
<p data-start="756" data-end="772">Click <strong data-start="762" data-end="772">Server</strong></p>
</li>
<li data-start="773" data-end="798">
<p data-start="776" data-end="798">Go to <strong data-start="782" data-end="798">Services Tab</strong></p>
</li>
<li data-start="799" data-end="817">
<p data-start="802" data-end="817">Select <strong data-start="809" data-end="817">DHCP</strong></p>
</li>
<li data-start="818" data-end="847">
<p data-start="821" data-end="847">Turn DHCP Service → <strong data-start="841" data-end="847">ON</strong></p>
</li>
</ol>
<hr data-start="849" data-end="852">
<h2 data-start="854" data-end="885">🔹 Working With <code data-start="873" data-end="885">serverPool</code></h2>
<ul data-start="887" data-end="998">
<li data-start="887" data-end="925">
<p data-start="889" data-end="925"><code data-start="889" data-end="901">serverPool</code> is the <strong data-start="909" data-end="925">default pool</strong></p>
</li>
<li data-start="926" data-end="952">
<p data-start="928" data-end="952">It <strong data-start="931" data-end="952">cannot be deleted</strong></p>
</li>
<li data-start="953" data-end="998">
<p data-start="955" data-end="974">Typically used for:</p>
<ul data-start="977" data-end="998">
<li data-start="977" data-end="998">
<p data-start="979" data-end="998">VLAN 1 (Management)</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1000" data-end="1014">Key Fields</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Field | What To Enter
-- | --
Default Gateway | Router IP for that VLAN
Start IP Address | First assignable host (ex: .100)
Subnet Mask | Must match VLAN subnet
DNS | 0.0.0.0 (unless specified)
Maximum Users | Size of scope

</div></div>
<hr data-start="2605" data-end="2608">
<h2 data-start="2610" data-end="2641">🔎 Commands to Review Config</h2>
<p data-start="2643" data-end="2653">On router:</p>
<pre class="overflow-visible! px-0!" data-start="2655" data-end="2720"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">show</span></span><span> ip interface brief
</span><span><span class="hljs-keyword">show</span></span><span> </span><span><span class="hljs-keyword">running</span></span><span><span class="hljs-operator">-</span></span><span>config
</span><span><span class="hljs-keyword">show</span></span><span> ip route
</span></span></code></div></div></pre>
<p data-start="2722" data-end="2732">On switch:</p>
<pre class="overflow-visible! px-0!" data-start="2734" data-end="2779"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">show</span></span><span> vlan brief
</span><span><span class="hljs-keyword">show</span></span><span> interfaces trunk
</span></span></code></div></div></pre>
<hr data-start="2781" data-end="2784">
<h1 data-start="2786" data-end="2811">📘 Tech Journal Entry</h1>
<h1 data-start="2812" data-end="2851">Lab 4-1 — Cisco MLS / Catalyst Switch</h1>
<hr data-start="2853" data-end="2856">
<h2 data-start="2858" data-end="2871">🎯 Purpose</h2>
<ul data-start="2873" data-end="2957">
<li data-start="2873" data-end="2903">
<p data-start="2875" data-end="2903">Access Cisco MLS via console</p>
</li>
<li data-start="2904" data-end="2934">
<p data-start="2906" data-end="2934">Clear existing configuration</p>
</li>
<li data-start="2935" data-end="2957">
<p data-start="2937" data-end="2957">Prepare clean switch</p>
</li>
</ul>
<hr data-start="2959" data-end="2962">
<h2 data-start="2964" data-end="2997">🔌 Console Access to Cisco MLS</h2>
<h3 data-start="2999" data-end="3019">In Packet Tracer</h3>
<ol data-start="3021" data-end="3144">
<li data-start="3021" data-end="3059">
<p data-start="3024" data-end="3059">Connect rollover cable (light blue)</p>
</li>
<li data-start="3060" data-end="3091">
<p data-start="3063" data-end="3091">PC → RS-232 → Switch Console</p>
</li>
<li data-start="3092" data-end="3113">
<p data-start="3095" data-end="3113">Desktop → Terminal</p>
</li>
<li data-start="3114" data-end="3144">
<p data-start="3117" data-end="3144">Accept defaults (9600 baud)</p>
</li>
</ol>
<hr data-start="3146" data-end="3149">
<h2 data-start="3151" data-end="3195">🧹 Clearing Configuration (Factory Reset)</h2>
<p data-start="3197" data-end="3219">Enter privileged mode:</p>
<pre class="overflow-visible! px-0!" data-start="3221" data-end="3235"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">enable</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3237" data-end="3258">Erase startup config:</p>
<pre class="overflow-visible! px-0!" data-start="3260" data-end="3288"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>erase startup-config
</span></span></code></div></div></pre>
<p data-start="3290" data-end="3292">OR</p>
<pre class="overflow-visible! px-0!" data-start="3294" data-end="3313"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">write</span></span><span> </span><span><span class="hljs-built_in">erase</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3315" data-end="3327">Then reload:</p>
<pre class="overflow-visible! px-0!" data-start="3329" data-end="3343"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">reload</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3345" data-end="3359">When prompted:</p>
<pre class="overflow-visible! px-0!" data-start="3361" data-end="3419"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">System</span></span><span> </span><span><span class="hljs-keyword">configuration</span></span><span> has been modified. Save? → </span><span><span class="hljs-keyword">no</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3421" data-end="3434">After reload:</p>
<pre class="overflow-visible! px-0!" data-start="3436" data-end="3502"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Would you </span><span><span class="hljs-keyword">like</span></span><span> </span><span><span class="hljs-keyword">to</span></span><span> enter initial </span><span><span class="hljs-keyword">configuration</span></span><span> dialog? → </span><span><span class="hljs-keyword">no</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3504" data-end="3524">Switch is now clean.</p>
<hr data-start="3526" data-end="3529">
<h2 data-start="3531" data-end="3558">🔎 Verification Commands</h2>
<pre class="overflow-visible! px-0!" data-start="3560" data-end="3647"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">show</span></span><span> </span><span><span class="hljs-keyword">running</span></span><span><span class="hljs-operator">-</span></span><span>config
</span><span><span class="hljs-keyword">show</span></span><span> startup</span><span><span class="hljs-operator">-</span></span><span>config
</span><span><span class="hljs-keyword">show</span></span><span> vlan brief
</span><span><span class="hljs-keyword">show</span></span><span> ip interface brief
</span></span></code></div></div></pre>
<hr data-start="3649" data-end="3652">
<h2 data-start="3654" data-end="3678">⚠️ Issues Encountered</h2>
<h3 data-start="3680" data-end="3709">VLAN 1 Interface Disabled</h3>
<p data-start="3711" data-end="3721">To enable:</p>
<pre class="overflow-visible! px-0!" data-start="3723" data-end="3766"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>conf t
</span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">vlan</span></span><span> 1
no shutdown
</span></span></code></div></div></pre>
<hr data-start="3768" data-end="3771">
<h3 data-start="3773" data-end="3807">Switch Not Responding to Pings</h3>
<p data-start="3809" data-end="3815">Check:</p>
<pre class="overflow-visible! px-0!" data-start="3817" data-end="3848"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>show ip </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">brief</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3850" data-end="3860">Make sure:</p>
<ul data-start="3861" data-end="3925">
<li data-start="3861" data-end="3884">
<p data-start="3863" data-end="3884">VLAN interface has IP</p>
</li>
<li data-start="3885" data-end="3925">
<p data-start="3887" data-end="3925">Interface is not administratively down</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>