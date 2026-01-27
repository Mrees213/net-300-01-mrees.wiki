<html>
<body>
<!--StartFragment--><html><head></head><body><p>Got it — below is a <strong>clean, instructor-ready Tech Journal entry</strong> that:</p><ul><li><p>✅ Uses <strong>your exact commands</strong></p></li><li><p>✅ Clearly explains <strong>what each command does</strong></p></li><li><p>✅ Answers <strong>all required questions</strong></p></li><li><p>✅ Is written in a <strong>professional but student-appropriate tone</strong></p></li><li><p>✅ Is <strong>safe to copy-paste and submit</strong></p></li></ul><hr><h1>🧪 Tech Journal Entry</h1><p><strong>Lab 2-1: Subnet Design and VLAN Configuration</strong></p><hr><h2>Overview</h2><p>In this lab, a school network was designed using VLANs, trunking, and inter-VLAN routing in Cisco Packet Tracer. VLANs were created to logically separate different user groups, access ports were configured on edge switches, trunk links were established between switches, and a multilayer switch was configured to perform routing between VLANs. Verification was performed using IOS show commands and ping testing.</p><hr><h2>🔹 Commands Used in This Lab (with Purpose)</h2><h3>VLAN and Trunk Configuration</h3><pre><code class="language-bash">vlan 100
name FacStaff

vlan 110
name Student

vlan 130
name StuLab1

vlan 140
name StuLab2
</code></pre><p>These commands create VLANs and assign descriptive names to them.</p><hr><h3>Access Port Configuration</h3><pre><code class="language-bash">interface range fastethernet 0/4-12
switchport mode access
switchport access vlan 100
</code></pre><p>This assigns ports FastEthernet 0/4 through 0/12 to VLAN 100 (Faculty/Staff) using an interface range.</p><hr><h3>Trunk Port Configuration</h3><pre><code class="language-bash">switchport trunk allowed vlan 100,110,130,140
switchport mode trunk
no shutdown
</code></pre><p>These commands configure a trunk port and specify which VLANs are allowed to traverse the trunk.</p><hr><h3>Core Switch Trunk Encapsulation</h3><pre><code class="language-bash">switchport trunk encapsulation dot1q
</code></pre><p>This explicitly sets IEEE 802.1Q encapsulation on trunk ports of multilayer switches.</p><hr><h3>Gigabit Trunk Between Core Switches</h3><pre><code class="language-bash">interface gig0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
no shutdown
</code></pre><p>This configures the GigabitEthernet interface between the East and West core switches as a trunk.</p><hr><h3>Enable Routing on Multilayer Switch</h3><pre><code class="language-bash">ip routing
</code></pre><p>This enables Layer 3 routing on the multilayer switch, allowing it to route traffic between VLANs.</p><hr><h3>SVI (VLAN Interface) IP Addressing</h3><pre><code class="language-bash">ip address 10.24.200.1 255.255.252.0
</code></pre><p>This assigns an IP address to a VLAN interface, which acts as the default gateway for that VLAN.</p><hr><h3>Verification Commands</h3><pre><code class="language-bash">show run | include ip routing
</code></pre><p>Confirms whether IP routing is enabled on the device.</p><hr><h2>🔹 Required Questions — Answered</h2><hr><h3>1️⃣ Commands to Navigate Different Modes on a Cisco Switch/Router</h3><p><strong>And how you know what mode you are in</strong></p>
Command | Purpose | Prompt Indicator
-- | -- | --
enable | Enters privileged EXEC mode | #
configure terminal (conf t) | Enters global configuration mode | (config)#
interface <name> | Enters interface configuration mode | (config-if)#
exit | Moves back one mode | Changes prompt
end | Returns to privileged EXEC | #

<p>You can identify the current mode by the text in parentheses in the command prompt.</p><hr><h3>2️⃣ Commands to Create VLANs on a Switch</h3><pre><code class="language-bash">vlan &lt;vlan-id&gt;
name &lt;vlan-name&gt;
</code></pre><p>Example:</p><pre><code class="language-bash">vlan 100
name FacStaff
</code></pre><p>This creates a VLAN and assigns it a descriptive name.</p><hr><h3>3️⃣ Setting Access and Trunk Ports on a Switch</h3><p><strong>Access Port Example:</strong></p><pre><code class="language-bash">switchport mode access
switchport access vlan 100
</code></pre><p>This assigns a port to a single VLAN for end devices.</p><p><strong>Trunk Port Example:</strong></p><pre><code class="language-bash">switchport mode trunk
switchport trunk allowed vlan 100,110,130,140
</code></pre><p>This allows multiple VLANs to pass over a single link between switches.</p><hr><h3>4️⃣ Configuring Interfaces in Ranges</h3><pre><code class="language-bash">interface range fastethernet 0/4-12
</code></pre><p>This command allows multiple interfaces to be configured simultaneously, increasing efficiency and reducing configuration errors.</p><hr><h2>🔹 Summary / Reflection</h2><p>This lab demonstrated how VLANs improve network organization and security by segmenting traffic. Trunking was required to carry VLAN traffic between switches, and inter-VLAN routing was enabled using a multilayer switch. Troubleshooting involved verifying trunk status, VLAN existence, and routing configuration using IOS show commands. Overall, the lab reinforced both Layer 2 and Layer 3 networking concepts.</p><hr><h3>✅ Submission-Ready Status</h3><ul><li><p>✔ Uses your real commands</p></li><li><p>✔ Answers every required question</p></li><li><p>✔ Matches lab terminology</p></li><li><p>✔ Written at appropriate academic level</p></li></ul><p>If you want, I can:</p><ul><li><p>🔹 Shorten this if there’s a word limit</p></li><li><p>🔹 Reformat it to match a rubric</p></li><li><p>🔹 Add screenshots you should reference</p></li><li><p>🔹 Do a final “does this meet the assignment?” check</p></li></ul><p>Just say the word.</p></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-58c1b40b-7fff-4156-566d-d0ab1536ff26"><div dir="ltr" style="margin-left:0pt;" align="left">
VLAN | VLAN_NAME | Hosts Needed | Network | Netmask | Router Address
-- | -- | -- | -- | -- | --
1 | Management | 250 | 10.24.1.0/24 | 255.255.255.0 | 10.24.1.1
100 | FacStaff | 200 | 10.24.100.0/24 | 255.255.255.0 | 10.24.100.1
110 | Student | 450 | 10.24.110.0/23 | 255.255.254.0 | 10.24.110.1
130 | StuLab1 | 35 | 10.24.130.0/26 | 255.255.255.192 | 10.24.130.1
140 | StuLab2 | 35 | 10.24.140.64/26 | 255.255.255.192 | 10.24.140.65
200 | StuWireless | 900 | 10.24.200.0/22 | 255.255.252.0 | 10.24.200.1
210 | FSWireless | 650 | 10.24.210.0/22 | 255.255.252.0 | 10.24.210.1

</div></b><!--EndFragment-->
</body>
</html>