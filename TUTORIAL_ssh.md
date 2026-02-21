<html><head></head><body><p>Below is a clear, step‑by‑step tutorial for setting up an SSH server on Ubuntu, based on the most up‑to‑date and authoritative sources available. This will get you from zero to a fully working, secure SSH setup.</p>
<hr>
<h1><strong>How to Set Up an SSH Server on Ubuntu</strong></h1>
<p>SSH (Secure Shell) lets you remotely access and administer your Ubuntu machine over an encrypted connection. Ubuntu uses <strong>OpenSSH</strong>, the most widely used SSH implementation.</p>
<hr>
<h2><strong>1. Update Your System</strong></h2>
<p>Keeping your system updated ensures you have the latest security patches.</p>
<pre><code class="language-bash">sudo apt update
sudo apt upgrade
</code></pre>
<p><a href="https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04">LinuxConfig.org</a></p>
<hr>
<h2><strong>2. Install the OpenSSH Server Package</strong></h2>
<p>Ubuntu Desktop does <strong>not</strong> include the SSH server by default, so you must install it.</p>
<pre><code class="language-bash">sudo apt install openssh-server
</code></pre>
<p>This installs the SSH daemon (<code>sshd</code>), which listens for incoming SSH connections.<br>
<a href="https://itsfoss.com/set-up-ssh-ubuntu/">It's FOSS</a>  <a href="https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/">nixCraft</a></p>
<hr>
<h2><strong>3. Verify SSH Service Status</strong></h2>
<p>After installation, SSH usually starts automatically. Check its status:</p>
<pre><code class="language-bash">sudo systemctl status ssh
</code></pre>
<p>If it’s not running, start it:</p>
<pre><code class="language-bash">sudo systemctl start ssh
</code></pre>
<p>Enable it to start on boot:</p>
<pre><code class="language-bash">sudo systemctl enable ssh
</code></pre>
<p><a href="https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04">LinuxConfig.org</a></p>
<hr>
<h2><strong>4. Allow SSH Through the Firewall (UFW)</strong></h2>
<p>If UFW is enabled, you must allow SSH traffic:</p>
<pre><code class="language-bash">sudo ufw allow ssh
sudo ufw enable
</code></pre>
<p>This opens port <strong>22</strong>, the default SSH port.<br>
<a href="https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04">LinuxConfig.org</a></p>
<hr>
<h2><strong>5. Test SSH Locally</strong></h2>
<p>Before connecting remotely, test SSH from the same machine:</p>
<pre><code class="language-bash">ssh localhost
</code></pre>
<p>If you get a shell prompt, SSH is working.<br>
<a href="https://linuxcapable.com/how-to-install-ssh-on-ubuntu-linux/">LinuxCapable</a></p>
<hr>
<h2><strong>6. Connect From Another Machine</strong></h2>
<p>From another Linux, macOS, or Windows (PowerShell) machine:</p>
<pre><code class="language-bash">ssh username@server-ip
</code></pre>
<p>Example:</p>
<pre><code class="language-bash">ssh john@192.168.1.50
</code></pre>
<p><a href="https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/">nixCraft</a></p>
<hr>
<h2><strong>7. (Optional) Basic Security Hardening</strong></h2>
<p>You can modify SSH settings in:</p>
<pre><code>/etc/ssh/sshd_config
</code></pre>
<p>Common improvements:</p>
<ul>
<li><strong>Disable root login</strong>  <br>
<code>PermitRootLogin no</code></li>
<li><strong>Use key‑based authentication</strong> instead of passwords</li>
<li><strong>Change the default port</strong> (e.g., 2222)</li>
</ul>
<p>After changes, test configuration:</p>
<pre><code class="language-bash">sudo sshd -t
</code></pre>
<p>Then restart SSH:</p>
<pre><code class="language-bash">sudo systemctl restart ssh
</code></pre>
<p><a href="https://documentation.ubuntu.com/server/how-to/security/openssh-server/">documentation.ubuntu.com</a></p>
<hr>
<h1><strong>Quick Summary Table</strong></h1>

Task | Command
-- | --
Install SSH server | sudo apt install openssh-server
Check service status | sudo systemctl status ssh
Enable on boot | sudo systemctl enable ssh
Allow firewall | sudo ufw allow ssh
Connect remotely | ssh user@ip


<hr>
<p>If you want, I can also walk you through <strong>setting up SSH key authentication</strong>, <strong>changing the default port</strong>, or <strong>hardening your server for production</strong>—just tell me what direction you want to go next.</p>
</body></html>Below is a clear, step‑by‑step tutorial for setting up an SSH server on Ubuntu, based on the most up‑to‑date and authoritative sources available. This will get you from zero to a fully working, secure SSH setup.

---

# **How to Set Up an SSH Server on Ubuntu**

SSH (Secure Shell) lets you remotely access and administer your Ubuntu machine over an encrypted connection. Ubuntu uses **OpenSSH**, the most widely used SSH implementation.

---

## **1. Update Your System**
Keeping your system updated ensures you have the latest security patches.

```bash
sudo apt update
sudo apt upgrade
```

  [[LinuxConfig.org](https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04)](https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04)

---

## **2. Install the OpenSSH Server Package**
Ubuntu Desktop does **not** include the SSH server by default, so you must install it.

```bash
sudo apt install openssh-server
```

This installs the SSH daemon (`sshd`), which listens for incoming SSH connections.  
  [[It's FOSS](https://itsfoss.com/set-up-ssh-ubuntu/)](https://itsfoss.com/set-up-ssh-ubuntu/)  [[nixCraft](https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/)](https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/)

---

## **3. Verify SSH Service Status**
After installation, SSH usually starts automatically. Check its status:

```bash
sudo systemctl status ssh
```

If it’s not running, start it:

```bash
sudo systemctl start ssh
```

Enable it to start on boot:

```bash
sudo systemctl enable ssh
```

  [[LinuxConfig.org](https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04)](https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04)

---

## **4. Allow SSH Through the Firewall (UFW)**
If UFW is enabled, you must allow SSH traffic:

```bash
sudo ufw allow ssh
sudo ufw enable
```

This opens port **22**, the default SSH port.  
  [[LinuxConfig.org](https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04)](https://linuxconfig.org/quick-guide-to-enabling-ssh-on-ubuntu-24-04)

---

## **5. Test SSH Locally**
Before connecting remotely, test SSH from the same machine:

```bash
ssh localhost
```

If you get a shell prompt, SSH is working.  
  [[LinuxCapable](https://linuxcapable.com/how-to-install-ssh-on-ubuntu-linux/)](https://linuxcapable.com/how-to-install-ssh-on-ubuntu-linux/)

---

## **6. Connect From Another Machine**
From another Linux, macOS, or Windows (PowerShell) machine:

```bash
ssh username@server-ip
```

Example:

```bash
ssh john@192.168.1.50
```

  [[nixCraft](https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/)](https://www.cyberciti.biz/faq/ubuntu-linux-install-openssh-server/)

---

## **7. (Optional) Basic Security Hardening**
You can modify SSH settings in:

```
/etc/ssh/sshd_config
```

Common improvements:

- **Disable root login**  
  `PermitRootLogin no`
- **Use key‑based authentication** instead of passwords
- **Change the default port** (e.g., 2222)

After changes, test configuration:

```bash
sudo sshd -t
```

Then restart SSH:

```bash
sudo systemctl restart ssh
```

  [[documentation.ubuntu.com](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)

---

# **Quick Summary Table**

| Task | Command |
|------|---------|
| Install SSH server | `sudo apt install openssh-server` |
| Check service status | `sudo systemctl status ssh` |
| Enable on boot | `sudo systemctl enable ssh` |
| Allow firewall | `sudo ufw allow ssh` |
| Connect remotely | `ssh user@ip` |

---

If you want, I can also walk you through **setting up SSH key authentication**, **changing the default port**, or **hardening your server for production**—just tell me what direction you want to go next.