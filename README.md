<h1>Enterprise Campus Network Architecture (Cisco Packet Tracer)</h1>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/topology%20no%20interfaces.png)

<p>This repository contains the configuration blueprint, IP addressing schemes, and architectural documentation for a redundant, multi-layer enterprise campus network built in Cisco Packet Tracer.</p>
<p>The topology is documented using a <b>bottom-up approach</b>—starting from end-user connectivity at the Access Layer and building up through the Distribution, Core, Edge, and Wireless layers.</p>
<h2>Table of Contents</h2>

- <a href="#1-global-vlan-and-ip-addressing-plan"><b>1. Global VLAN and IP Addressing Plan</b></a>
- <a href="#2-layer-1-access-layer-asw1-asw2"><b>2. Layer 1: Access Layer (ASW1, ASW2)</b></a>
- <a href="#3-layer-2-distribution-layer-dsw1-dsw2"><b>3. Layer 2: Distribution Layer (DSW1, DSW2)</b></a>
- <a href="#4-layer-3-core-layer-csw1-csw2"><b>4. Layer 3: Core Layer (CSW1, CSW2)</b></a>
- <a href="#5-layer-4-edge-layer-er1-er2"><b>5. Layer 4: Edge Layer (ER1, ER2)</b></a>
- <a href="#6-wireless-autonomous-ap"><b>6. Wireless / Autonomous AP's</b></a>
- <a href="#7-verification-and-testing-checklist"><b>7. Verification and Testing Checklist</b></a>

<h2 id="1-global-vlan-and-ip-addressing-plan">1. Global VLAN and IP Addressing Plan</h2>
<p>All campus user, voice, and management traffic is segmented using the following VLAN and subnet structure:</p>
<table>
  <tr>
    <th>VLAN ID</th>
    <th>Name</th>
    <th>Subnet</th>
    <th>HSRP Virtual IP</th>
    <th>DSW1 IP</th>
    <th>DSW2 IP</th>
    <th>Role in Topology</th>
  </tr>
  <tr>
    <td><b>10</b></td>
    <td><code>Staff</code></td>
    <td><code>10.10.10.0/24</code></td>
    <td><code>10.10.10.1</code></td>
    <td><code>10.10.10.2</code></td>
    <td><code>10.10.10.3</code></td>
    <td>Wired PCs and Staff wireless SSID</td>
  </tr>
  <tr>
    <td><b>20</b></td>
    <td><code>Students</code></td>
    <td><code>10.10.20.0/23</code></td>
    <td><code>10.10.20.1</code></td>
    <td><code>10.10.20.2</code></td>
    <td><code>10.10.20.3</code></td>
    <td>Student wired/wireless clients (.20.x–.21.x)</td>
  </tr>
  <tr>
    <td><b>30</b></td>
    <td><code>Voice</code></td>
    <td><code>10.10.30.0/24</code></td>
    <td><code>10.10.30.1</code></td>
    <td><code>10.10.30.2</code></td>
    <td><code>10.10.30.3</code></td>
    <td>IP Phones (<code>switchport voice vlan 30</code>)</td>
  </tr>
  <tr>
    <td><b>40</b></td>
    <td><code>Printers</code></td>
    <td><code>10.10.40.0/24</code></td>
    <td><code>10.10.40.1</code></td>
    <td><code>10.10.40.2</code></td>
    <td><code>10.10.40.3</code></td>
    <td>Network printers (<code>Printer1</code>, <code>Printer2</code>)</td>
  </tr>
  <tr>
    <td><b>50</b></td>
    <td><code>Guest-WiFi</code></td>
    <td><code>10.10.50.0/23</code></td>
    <td><code>10.10.50.1</code></td>
    <td><code>10.10.50.2</code></td>
    <td><code>10.10.50.3</code></td>
    <td>Guest wireless SSID via WLC (.50.x–.51.x)</td>
  </tr>
  <tr>
    <td><b>91</b></td>
    <td><code>WAN-ISP1</code></td>
    <td><code>198.51.100.0/30</code></td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>ER1 to ISP-1 WAN Transit (<code>198.51.100.2</code>)</td>
  </tr>
  <tr>
    <td><b>92</b></td>
    <td><code>WAN-ISP2</code></td>
    <td><code>198.51.100.4/30</code></td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>ER2 to ISP-2 WAN Transit (<code>198.51.100.6</code>)</td>
  </tr>
  <tr>
    <td><b>99</b></td>
    <td><code>Mgmt</code></td>
    <td><code>10.10.99.0/24</code></td>
    <td><code>10.10.99.1</code></td>
    <td><code>10.10.99.2</code></td>
    <td><code>10.10.99.3</code></td>
    <td>Switch, WLC (<code>10.10.99.10</code>), and AP management</td>
  </tr>
  <tr>
    <td><b>999</b></td>
    <td><code>Native</code></td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>Dedicated unused Native VLAN for trunk security</td>
  </tr>
</table>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/topology%20with%20interfaces.png)

<h2 id="2-layer-1-access-layer-asw1-asw2">2. Layer 1: Access Layer (ASW1, ASW2)</h2>
<p>The Access Layer provides physical network connectivity to end-user devices, IP phones, printers, and Lightweight Access Points (LAP-PT).</p>
<h3>Key Configurations</h3>

- <b>Configured access trunks:</b> Set up trunk links to connect access switches to the distribution layer and carry required campus VLANs.

- <b>Hardened edge and endpoint ports:</b> Configured access ports for end devices, assigned voice VLANs where needed, and applied port hardening such as PortFast, BPDU Guard, and port security.

- <b>Distribution Uplinks:</b> Redundant 802.1Q trunk links (<code>switchport mode trunk</code>) to <b>DSW1</b> and <b>DSW2</b> with explicit allowed VLAN lists (<code>10,20,30,40,50,99</code>) and dedicated Native VLAN <code>999</code> (<code>switchport trunk native vlan 999</code>).

- <b>Endpoint and Voice Ports:</b> Standard access ports (<code>switchport mode access</code>) assigned to data VLANs (<code>10</code>, <code>20</code>, <code>40</code>), voice-enabled ports configured with <code>switchport voice vlan 30</code> for daisy-chained PCs and IP phones, and access/trunk ports for Lightweight Access Points (<code>LAP-PT</code>).

- <b>Spanning Tree Hardening:</b> Running <b>Rapid PVST+</b> (<code>spanning-tree mode rapid-pvst</code>) with <code>spanning-tree portfast</code> and <code>spanning-tree bpduguard enable</code> on all end-device edge ports.
  
<h2 id="3-layer-2-distribution-layer-dsw1-dsw2">3. Layer 2: Distribution Layer (DSW1, DSW2)</h2>
<p>The Distribution Layer acts as the boundary between the Layer 2 switched access domain and the Layer 3 routed core.</p>
<h3>Key Configurations</h3>

- <b>Built distribution trunks and EtherChannel:</b> Configured trunk links down to the access layer and bundled an EtherChannel link directly between the distribution switches for redundancy and bandwidth.

- <b>Created redundant uplinks to the core:</b> Provisioned point-to-point connections using <code>/30</code> subnets (<code>10.10.240.0/24</code> block) between the distribution switches and <b>CSW1</b> and <b>CSW2</b>.

- <b>Configured Layer 3 SVIs and HSRP:</b> Created Switched Virtual Interfaces (SVIs) for campus VLANs (including VLANs 10, 20, 30, 40, 50, and 99) and configured HSRP virtual IPs and priorities for gateway redundancy.

- <b>Enabled OSPF routing:</b> Advertised campus and point-to-point transit networks into OSPF so internal switches can dynamically route traffic.

- <b>Configured DHCP relay (IP helper):</b> Added <code>ip helper-address</code> entries on client-facing SVIs (specifically VLANs 10, 20, 50, and 99) pointing to the <b>ER1</b> loopback address (<code>10.10.255.1</code>).

- <b>Applied distribution ACLs:</b> Configured access control lists on the distribution layer to enforce traffic boundaries—including blocking student wireless/VLAN traffic from reaching the Staff VLAN (<b>VLAN 10</b>) and Printers (<b>VLAN 40</b>).
  
<h3>Distribution-to-Core /30 Subnet Allocation (10.10.240.0/30)</h3>
<table>
  <tr>
    <th>Link</th>
    <th>Subnet</th>
    <th>Mask</th>
    <th>Distribution IP</th>
    <th>Core IP</th>
  </tr>
  <tr>
    <td><b>DSW1 to CSW1</b></td>
    <td><code>10.10.240.0/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.240.1</code></td>
    <td><code>10.10.240.2</code></td>
  </tr>
  <tr>
    <td><b>DSW1 to CSW2</b></td>
    <td><code>10.10.240.4/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.240.5</code></td>
    <td><code>10.10.240.6</code></td>
  </tr>
  <tr>
    <td><b>DSW2 to CSW1</b></td>
    <td><code>10.10.240.8/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.240.9</code></td>
    <td><code>10.10.240.10</code></td>
  </tr>
  <tr>
    <td><b>DSW2 to CSW2</b></td>
    <td><code>10.10.240.12/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.240.13</code></td>
    <td><code>10.10.240.14</code></td>
  </tr>
</table>
<h2 id="4-layer-3-core-layer-csw1-csw2">4. Layer 3: Core Layer (CSW1, CSW2)</h2>
<p>The Core Layer provides a high-speed, fault-tolerant Layer 3 transit backbone between the Distribution and Edge layers.</p>
<h3>Key Configurations</h3>

- <b>Built core EtherChannel and distribution uplinks:</b> Configured an EtherChannel between the core switches and established point-to-point links to the distribution switches in the <code>10.10.241.x</code> range.

- <b>Enabled OSPF transit routing:</b> Configured OSPF across core links to provide fast, loop-free campus transit and path redundancy.

- <b>High-Speed Backbone:</b> <b>LACP EtherChannel</b> configured between <b>CSW1</b> and <b>CSW2</b> for high-bandwidth core redundancy, alongside redundant Layer 3 point-to-point uplinks to both Edge Routers (<b>ER1</b> and <b>ER2</b>).
  
- <b>OSPF Transit Routing:</b> Pure Layer 3 routed interfaces (<code>no switchport</code>) running <b>OSPF</b> across all links to <b>DSW1/2</b> and <b>ER1/2</b> for Equal-Cost Multi-Path (<b>ECMP</b>) load balancing and sub-second convergence.
  
<h3>Core-to-Edge /30 Subnet Allocation (10.10.241.0/30)</h3>
<table>
  <tr>
    <th>Link</th>
    <th>Subnet</th>
    <th>Mask</th>
    <th>Core IP</th>
    <th>Edge Router IP</th>
  </tr>
  <tr>
    <td><b>CSW1 to ER1</b></td>
    <td><code>10.10.241.0/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.241.1</code></td>
    <td><code>10.10.241.2</code></td>
  </tr>
  <tr>
    <td><b>CSW1 to ER2</b></td>
    <td><code>10.10.241.4/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.241.5</code></td>
    <td><code>10.10.241.6</code></td>
  </tr>
  <tr>
    <td><b>CSW2 to ER1</b></td>
    <td><code>10.10.241.8/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.241.9</code></td>
    <td><code>10.10.241.10</code></td>
  </tr>
  <tr>
    <td><b>CSW2 to ER2</b></td>
    <td><code>10.10.241.12/30</code></td>
    <td><code>255.255.255.252</code></td>
    <td><code>10.10.241.13</code></td>
    <td><code>10.10.241.14</code></td>
  </tr>
</table>
<h2 id="5-layer-4-edge-layer-er1-er2">5. Layer 4: Edge Layer (ER1, ER2)</h2>

<p>The Edge Layer connects the internal enterprise network to external Internet Service Providers (<b>ISP-1</b> and <b>ISP-2</b>), handling NAT/PAT, default route injection, and centralized DHCP services.</p>

<h3>Key Configurations</h3>

- <b>Established redundant core links and OSPF:</b> Built redundant links from the edge routers to the core switches and configured OSPF peering to exchange internal and default routes.

- <b>Configured DHCP and relay:</b> Set up DHCP excluded addresses and DHCP pools on <b>ER1</b>, configured DHCP relay on <b>ER2</b>, and created <code>Loopback0</code> (<code>10.10.255.1/32</code>) on <b>ER1</b> (with IP helper addresses pointing there from the distribution SVIs).

- <b>Configured ISP WAN VLANs and default routes:</b> Created WAN VLANs toward the ISPs—<b>VLAN 91</b> on <b>ER1</b> (<code>198.51.100.2</code> toward <code>198.51.100.1</code>) and <b>VLAN 92</b> on <b>ER2</b> (<code>198.51.100.6</code> toward <code>198.51.100.5</code>)—and set default routes.

- <b>Configured NAT/PAT and ping verification:</b> Set up NAT overload (PAT) using <code>ip nat inside source list NAT_INTERNAL interface GigabitEthernet0/1/1 overload</code> and prepared/ran ping tests across devices to verify reachability.

<h2 id="6-wireless-autonomous-ap">6. Wireless / Autonomous APs</h2>

- <b>Deployed Staff autonomous AP:</b> Configured an autonomous access point mapped to the Staff VLAN (<b>VLAN 10</b>) and Staff Wi-Fi SSID.

- <b>Deployed Student autonomous AP:</b> Configured a second autonomous access point mapped to the Student VLAN (<b>VLAN 20</b>) and Student Wi-Fi SSID, restricted by distribution ACLs so it cannot access the Staff VLAN (<b>VLAN 10</b>) or Printers (<b>VLAN 40</b>).

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/acl%20dist1%20student%20vlan.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/acl%20dist2%20student%20vlan.png)
<br />

<h2 id="7-verification-and-testing-checklist">7. Verification and Testing Checklist</h2>

- <b>End-to-End Connectivity and NAT:</b> Ping internal gateways, cross-VLAN hosts, and external ISP addresses (<code>198.51.100.2</code> / <code>198.51.100.6</code>) from end devices, and verify translations using <code>show ip nat translations</code> on <b>ER1</b> and <b>ER2</b>.

PC1 ipconfig /all<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/pc1%20ipconfig.png)
<br />

PC1 able to ping Printer1<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/pc1%20ping%20printer1.png)
<br />

PC1 able to ping default gateway of Staff VLAN 10.10.10.1<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/pc1%20ping%20staff%20default%20gateway.png)
<br />

PC1 able to ping loopback address on edge routers 10.10.255.1<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/pc1%20ping%20loopback%20address%20er1.png)
<br />

PC1 able to ping external address for ISP 198.51.100.2 <br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/pc1%20ping%20external%20isp%20address%20er1.png)
<br />

PC1 able to ping external address for ISP 198.51.100.6 <br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/pc1%20ping%20external%20isp%20address%20er2.png)
<br />

- <b>Layer 2 and EtherChannel:</b> Verify <code>show etherchannel summary</code> and <code>show interfaces trunk</code> across Access, Distribution, and Core switches (confirming Native VLAN <code>999</code> and no <code>err-disabled</code> ports).

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/dsw1%20etherchannel%20summary.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/dsw2%20etherchannel%20summary.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/csw1%20etherchannel%20summary.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/csw2%20etherchannel%20summary.png)
<br />

- <b>Gateway Redundancy:</b> Run <code>show standby brief</code> on <b>DSW1</b> and <b>DSW2</b> to confirm HSRP Active/Standby roles and virtual IPs.

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/dsw1%20standby%20brief.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/dsw2%20standy%20brief.png)
<br />

- <b>Dynamic Routing:</b> Check <code>show ip ospf neighbor</code> and <code>show ip route</code> across Distribution, Core, and Edge routers to verify full route propagation and <code>O*E2</code> default routes.

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/dsw1%20ip%20ospf%20neighbor.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/dsw2%20ip%20ospf%20neighbor.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/csw1%20ospf%20neighbor.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/csw2%20ospf%20neighbor.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/er1%20ospf%20neighbor.png)
<br />

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/er2%20ospf%20neighbor.png)
<br />

- <b>Tested Student autonomous AP & ACL isolation:</b> Verified a wireless client on the Student SSID receives a VLAN 20 lease (10.10.20.x–.21.x) and can reach its gateway/WAN, while confirming pings to Staff (VLAN 10) and Printers (VLAN 40) are blocked by the distribution ACLs.<br/>

Laptop 4 is able to ping the default gateway for the Student VLAN 10.10.20.1<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/laptop4%20ping%20studnet%20vlan%20default%20gateway.png)
<br />

Laptop 4 is unable to ping PC2<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/laptop4%20ping%20printer%20staff%20vlan.png)
<br />

Laptop 4 in also unable to ping Printer2 or PC1<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/laptop4%20ping%20printer2%20and%20pc1%20staff%20vlan.png)
<br />

Laptop 1 is able to ping Printer 1 and PC1<br/>

![](https://github.com/rbrianshutt/enterprise_campus_network_cisco/blob/main/laptop1%20ping%20printer%201%20and%20pc1%20staff%20vlan.png)
<br />







  

