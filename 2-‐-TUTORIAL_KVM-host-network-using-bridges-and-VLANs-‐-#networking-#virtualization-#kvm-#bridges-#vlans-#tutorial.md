<html><head></head><body><p>You’re speaking my language now—this is exactly where bridges, VLANs, and KVM all click together into a “real” data center on a single box.</p>
<p>Below is a <strong>complete KVM host network design</strong> using <strong>Linux bridges + VLANs</strong>, with concrete IPs, VLAN IDs, and configs you can adapt directly to your lab.</p>
<hr>
<h2>High-level design</h2>
<p>We’ll build a KVM host that:</p>
<ul>
<li>Uses <strong>one physical NIC</strong> as a <strong>VLAN trunk</strong> (e.g., <code>enp3s0</code>)</li>
<li>Terminates VLANs on <strong>Linux bridges</strong> (e.g., <code>br_mgmt</code>, <code>br_srv</code>, <code>br_dmz</code>)</li>
<li>Exposes those bridges to <strong>KVM/libvirt</strong> so VMs attach directly to the right VLAN</li>
<li>Keeps the host itself on a <strong>management VLAN</strong> (e.g., VLAN 10)</li>
<li>Leaves room for <strong>pfSense/OPNsense</strong> or other virtual appliances later</li>
</ul>
<h3>Example VLAN plan</h3>

VLAN | Name | Purpose | Subnet
-- | -- | -- | --
10 | MGMT | KVM host, infra mgmt | 10.10.10.0/24
20 | SRV | App/infra servers | 10.20.20.0/24
30 | DMZ | Exposed services / reverse proxy | 10.30.30.0/24
99 | NATIVE/LAB | Optional native / lab stuff | 10.99.99.0/24


<p>You can adjust IDs and subnets, but we’ll use these for concrete examples.</p>
<hr>
<h2>Physical and logical layout</h2>
<h3>Physical</h3>
<ul>
<li><strong>KVM host</strong>: Ubuntu Server (or similar)</li>
<li><strong>NIC</strong>: <code>enp3s0</code> connected to a <strong>managed switch</strong></li>
<li><strong>Switch port</strong>: configured as <strong>802.1Q trunk</strong>, allowed VLANs 10, 20, 30, 99</li>
</ul>
<h3>Logical on the KVM host</h3>
<ul>
<li><code>enp3s0</code> — trunk, no IP</li>
<li><code>enp3s0.10</code> — VLAN 10 subinterface → bridge <code>br_mgmt</code></li>
<li><code>enp3s0.20</code> — VLAN 20 subinterface → bridge <code>br_srv</code></li>
<li><code>enp3s0.30</code> — VLAN 30 subinterface → bridge <code>br_dmz</code></li>
</ul>
<p>Bridges:</p>
<ul>
<li><code>br_mgmt</code> — host IP here (10.10.10.10/24)</li>
<li><code>br_srv</code> — for server VMs</li>
<li><code>br_dmz</code> — for DMZ VMs</li>
</ul>
<hr>
<h2>Step 1: Configure switch port as trunk</h2>
<p>On your managed switch (Cisco-style example):</p>
<pre><code class="language-text">interface GigabitEthernet0/1
  description KVM_HOST
  switchport trunk encapsulation dot1q
  switchport mode trunk
  switchport trunk allowed vlan 10,20,30,99
</code></pre>
<p>On other vendors, same idea: trunk/tagged port with VLANs 10/20/30/99 allowed.</p>
<hr>
<h2>Step 2: Netplan configuration on the KVM host</h2>
<p>We’ll use <strong>Netplan</strong> with <code>networkd</code> to define VLAN subinterfaces and bridges.</p>
<p>Edit <code>/etc/netplan/01-kvm-bridges.yaml</code>:</p>
<pre><code class="language-yaml">network:
  version: 2
  renderer: networkd

  ethernets:
    enp3s0:
      dhcp4: no
      dhcp6: no

  vlans:
    enp3s0.10:
      id: 10
      link: enp3s0
    enp3s0.20:
      id: 20
      link: enp3s0
    enp3s0.30:
      id: 30
      link: enp3s0

  bridges:
    br_mgmt:
      interfaces: [enp3s0.10]
      addresses: [10.10.10.10/24]
      gateway4: 10.10.10.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
      parameters:
        stp: false
        forward-delay: 0

    br_srv:
      interfaces: [enp3s0.20]
      dhcp4: no
      parameters:
        stp: false
        forward-delay: 0

    br_dmz:
      interfaces: [enp3s0.30]
      dhcp4: no
      parameters:
        stp: false
        forward-delay: 0
</code></pre>
<p>Apply:</p>
<pre><code class="language-bash">sudo netplan apply
</code></pre>
<p>Verify:</p>
<pre><code class="language-bash">ip addr show br_mgmt
ip addr show br_srv
ip addr show br_dmz
bridge link
</code></pre>
<p>You should see:</p>
<ul>
<li><code>br_mgmt</code> with IP <code>10.10.10.10/24</code></li>
<li><code>br_srv</code> and <code>br_dmz</code> with no IPs (pure L2 for VMs)</li>
<li>VLAN subinterfaces <code>enp3s0.10</code>, <code>.20</code>, <code>.30</code> enslaved to the bridges</li>
</ul>
<hr>
<h2>Step 3: Enable IP forwarding (optional but common)</h2>
<p>If this host will route between VLANs (or run virtual routers):</p>
<pre><code class="language-bash">sudo sed -i 's/#net.ipv4.ip_forward=1/net.ipv4.ip_forward=1/' /etc/sysctl.conf
sudo sysctl -p
</code></pre>
<p>If routing is handled by an external router/pfSense box, you can skip this.</p>
<hr>
<h2>Step 4: Integrate bridges with libvirt/KVM</h2>
<h3>4.1. Install KVM/libvirt stack</h3>
<p>If not already:</p>
<pre><code class="language-bash">sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients virt-manager bridge-utils
sudo systemctl enable --now libvirtd
</code></pre>
<p>You can leave <code>virbr0</code> (the default NAT bridge) or disable it later if you want everything on your VLANs.</p>
<h3>4.2. Define libvirt networks that map to Linux bridges</h3>
<p>Create XML definitions for each bridge.</p>
<h4>Management network (br_mgmt)</h4>
<p><code>br_mgmt.xml</code>:</p>
<pre><code class="language-xml">&lt;network&gt;
  &lt;name&gt;net-mgmt&lt;/name&gt;
  &lt;forward mode='bridge'/&gt;
  &lt;bridge name='br_mgmt'/&gt;
&lt;/network&gt;
</code></pre>
<h4>Server network (br_srv)</h4>
<p><code>br_srv.xml</code>:</p>
<pre><code class="language-xml">&lt;network&gt;
  &lt;name&gt;net-srv&lt;/name&gt;
  &lt;forward mode='bridge'/&gt;
  &lt;bridge name='br_srv'/&gt;
&lt;/network&gt;
</code></pre>
<h4>DMZ network (br_dmz)</h4>
<p><code>br_dmz.xml</code>:</p>
<pre><code class="language-xml">&lt;network&gt;
  &lt;name&gt;net-dmz&lt;/name&gt;
  &lt;forward mode='bridge'/&gt;
  &lt;bridge name='br_dmz'/&gt;
&lt;/network&gt;
</code></pre>
<p>Define and start them:</p>
<pre><code class="language-bash">sudo virsh net-define br_mgmt.xml
sudo virsh net-define br_srv.xml
sudo virsh net-define br_dmz.xml

sudo virsh net-autostart net-mgmt
sudo virsh net-autostart net-srv
sudo virsh net-autostart net-dmz

sudo virsh net-start net-mgmt
sudo virsh net-start net-srv
sudo virsh net-start net-dmz
</code></pre>
<p>Check:</p>
<pre><code class="language-bash">virsh net-list --all
</code></pre>
<p>You should see <code>net-mgmt</code>, <code>net-srv</code>, <code>net-dmz</code> active.</p>
<hr>
<h2>Step 5: Attach VMs to the right VLAN/bridge</h2>
<p>When creating a VM (via <code>virt-manager</code> or <code>virt-install</code>), choose the appropriate network:</p>
<ul>
<li><strong>Management VM</strong> (e.g., Ansible, monitoring):
<ul>
<li>Network: <code>net-mgmt</code> → gets L2 access to VLAN 10</li>
</ul></li>
<li><strong>Server VM</strong> (e.g., web, DB, app):
<ul>
<li>Network: <code>net-srv</code> → VLAN 20</li>
</ul></li>
<li><strong>DMZ VM</strong> (e.g., reverse proxy, public-facing service):
<ul>
<li>Network: <code>net-dmz</code> → VLAN 30</li>
</ul></li>
</ul>
<p>Example <code>virt-install</code> snippet:</p>
<pre><code class="language-bash">virt-install \
  --name web01 \
  --memory 4096 \
  --vcpus 2 \
  --disk size=40 \
  --cdrom /var/lib/libvirt/images/ubuntu-24.04.iso \
  --network network=net-srv,model=virtio
</code></pre>
<p>Inside the VM, you just configure IPs as if it’s on a normal LAN:</p>
<ul>
<li><code>web01</code> on <code>10.20.20.50/24</code>, gateway <code>10.20.20.1</code>, etc.</li>
</ul>
<hr>
<h2>Step 6: Optional—pfSense/OPNsense as virtual router/firewall</h2>
<p>If you want to go full lab mode:</p>
<ul>
<li>Create a <strong>pfSense VM</strong></li>
<li>Give it:
<ul>
<li>One NIC on <code>net-mgmt</code> (or a dedicated WAN VLAN)</li>
<li>One NIC on <code>net-srv</code></li>
<li>One NIC on <code>net-dmz</code></li>
</ul></li>
</ul>
<p>Example:</p>
<pre><code class="language-bash">virt-install \
  --name pfsense \
  --memory 4096 \
  --vcpus 2 \
  --disk size=20 \
  --cdrom /var/lib/libvirt/images/pfsense.iso \
  --network network=net-mgmt,model=virtio \
  --network network=net-srv,model=virtio \
  --network network=net-dmz,model=virtio
</code></pre>
<p>Then in pfSense:</p>
<ul>
<li>Assign interfaces:
<ul>
<li><code>em0</code> → MGMT (10.10.10.1/24)</li>
<li><code>em1</code> → SRV (10.20.20.1/24)</li>
<li><code>em2</code> → DMZ (10.30.30.1/24)</li>
</ul></li>
<li>Configure firewall rules, NAT, etc.</li>
</ul>
<p>Your KVM host (10.10.10.10) uses pfSense as gateway (10.10.10.1), and VMs in SRV/DMZ use their respective gateways.</p>
<hr>
<h2>Step 7: Testing and validation</h2>
<h3>7.1. From the KVM host</h3>
<ul>
<li><strong>Check bridge membership:</strong></li>
</ul>
<pre><code class="language-bash">bridge link
</code></pre>
<ul>
<li><strong>Ping gateway:</strong></li>
</ul>
<pre><code class="language-bash">ping -c 4 10.10.10.1
</code></pre>
<ul>
<li><strong>Check VLAN subinterfaces:</strong></li>
</ul>
<pre><code class="language-bash">ip -d link show enp3s0.10
ip -d link show enp3s0.20
ip -d link show enp3s0.30
</code></pre>
<h3>7.2. From a VM on SRV VLAN</h3>
<ul>
<li>IP: <code>10.20.20.50/24</code>, gateway <code>10.20.20.1</code></li>
<li>Test:</li>
</ul>
<pre><code class="language-bash">ping -c 4 10.20.20.1
ping -c 4 10.10.10.10
ping -c 4 8.8.8.8
</code></pre>
<p>If pfSense is in the path, confirm firewall rules allow it.</p>
<hr>
<h2>Step 8: Common pitfalls and quick fixes</h2>
<ul>
<li><p><strong>Host loses connectivity after Netplan change</strong></p>
<ul>
<li>Use <code>sudo netplan try</code> instead of <code>apply</code> when remote.</li>
<li>Make sure the host IP moved from <code>enp3s0</code> to <code>br_mgmt</code>.</li>
</ul></li>
<li><p><strong>VMs don’t get DHCP</strong></p>
<ul>
<li>Ensure your DHCP server is on the correct VLAN.</li>
<li>If pfSense is DHCP server, confirm interface + scope.</li>
</ul></li>
<li><p><strong>No traffic on a VLAN</strong></p>
<ul>
<li>Check switch trunk config (allowed VLANs).</li>
<li>Verify VLAN IDs in Netplan match switch config.</li>
<li>Confirm the VM is attached to the correct libvirt network.</li>
</ul></li>
<li><p><strong>Double-tagging issues</strong></p>
<ul>
<li>Don’t tag VLANs inside the VM if the bridge is already terminating VLANs.</li>
<li>If you want VLANs inside a VM, then pass a trunk to the VM and handle tagging there—but that’s a different design.</li>
</ul></li>
</ul>
<hr>
<h2>Step 9: How this scales in your lab</h2>
<p>This design gives you:</p>
<ul>
<li>A <strong>clean separation</strong> of MGMT, SRV, DMZ, etc.</li>
<li>A <strong>repeatable pattern</strong>: add <code>enp3s0.&lt;VID&gt;</code> + <code>br_&lt;name&gt;</code> + libvirt network.</li>
<li>A foundation for:
<ul>
<li>OpenStack Neutron</li>
<li>Kubernetes worker nodes on specific VLANs</li>
<li>Dedicated storage VLANs (e.g., VLAN 40 for iSCSI/NFS)</li>
<li>Multi-tenant lab environments</li>
</ul></li>
</ul>
<hr>
<p>If you tell me:</p>
<ul>
<li>Your actual NIC names</li>
<li>Your existing VLAN IDs and subnets</li>
<li>Whether you’re already running pfSense or a physical router</li>
</ul>
<p>…I can turn this into a <strong>drop-in Netplan + libvirt config set</strong> tailored exactly to your current home lab, so you can paste, apply, and start spinning VMs on proper VLANs.</p>
</body></html>