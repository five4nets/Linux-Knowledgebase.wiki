<html><head></head><body><p>Below is a full, practical, hands-on tutorial for using <strong>speedtest-cli</strong> on Ubuntu. It’s written to match the way you like to learn: clear explanations, real commands, and enough depth to understand what’s happening under the hood.</p>
<hr>
<h1><strong>Ubuntu speedtest‑cli Tutorial</strong></h1>
<h2><strong>1. What speedtest‑cli Is</strong></h2>
<p>speedtest‑cli is a Python-based command‑line tool that uses the <strong>Speedtest.net</strong> infrastructure to measure:</p>
<ul>
<li>Download speed</li>
<li>Upload speed</li>
<li>Latency (ping)</li>
<li>Server selection</li>
</ul>
<p>It’s ideal for home labs, servers, headless systems, or automated network monitoring.</p>
<hr>
<h1><strong>2. Installing speedtest‑cli on Ubuntu</strong></h1>
<p>Ubuntu provides two common installation paths:</p>
<hr>
<h2><strong>Option A: Install from Ubuntu’s official repositories</strong></h2>
<p>This is the simplest method.</p>
<pre><code class="language-bash">sudo apt update
sudo apt install speedtest-cli
</code></pre>
<p>Check installation:</p>
<pre><code class="language-bash">speedtest-cli --version
</code></pre>
<p>Pros:</p>
<ul>
<li>Quick and easy</li>
<li>No external repos</li>
</ul>
<p>Cons:</p>
<ul>
<li>Sometimes older than the official Ookla version</li>
</ul>
<hr>
<h2><strong>Option B: Install the official Ookla Speedtest CLI</strong></h2>
<p>This version is more accurate and matches the GUI Speedtest app.</p>
<pre><code class="language-bash">sudo apt install curl gnupg
curl -s https://packagecloud.io/install/repositories/ookla/speedtest-cli/script.deb.sh | sudo bash
sudo apt install speedtest
</code></pre>
<p>Run it:</p>
<pre><code class="language-bash">speedtest
</code></pre>
<hr>
<h1><strong>3. Running Your First Speed Test</strong></h1>
<h3><strong>Basic test</strong></h3>
<pre><code class="language-bash">speedtest-cli
</code></pre>
<p>or for the official version:</p>
<pre><code class="language-bash">speedtest
</code></pre>
<p>You’ll see output like:</p>
<ul>
<li>Ping</li>
<li>Download Mbps</li>
<li>Upload Mbps</li>
<li>Server used</li>
</ul>
<hr>
<h1><strong>4. Useful speedtest‑cli Options</strong></h1>
<h2><strong>4.1. Simple output (no ASCII progress bar)</strong></h2>
<pre><code class="language-bash">speedtest-cli --simple
</code></pre>
<p>Outputs only:</p>
<ul>
<li>Ping</li>
<li>Download</li>
<li>Upload</li>
</ul>
<p>Great for scripts.</p>
<hr>
<h2><strong>4.2. List all available servers</strong></h2>
<pre><code class="language-bash">speedtest-cli --list
</code></pre>
<p>This prints thousands of servers with IDs. Useful when you want to test against a specific ISP or city.</p>
<hr>
<h2><strong>4.3. Test against a specific server</strong></h2>
<p>Find a server ID using <code>--list</code>, then:</p>
<pre><code class="language-bash">speedtest-cli --server &lt;ID&gt;
</code></pre>
<p>Example:</p>
<pre><code class="language-bash">speedtest-cli --server 1782
</code></pre>
<hr>
<h2><strong>4.4. Suppress upload test</strong></h2>
<pre><code class="language-bash">speedtest-cli --no-upload
</code></pre>
<hr>
<h2><strong>4.5. Suppress download test</strong></h2>
<pre><code class="language-bash">speedtest-cli --no-download
</code></pre>
<hr>
<h2><strong>4.6. Output in JSON format</strong></h2>
<p>Perfect for logging or dashboards.</p>
<pre><code class="language-bash">speedtest-cli --json
</code></pre>
<p>You can redirect it to a file:</p>
<pre><code class="language-bash">speedtest-cli --json &gt; result.json
</code></pre>
<hr>
<h2><strong>4.7. CSV output</strong></h2>
<pre><code class="language-bash">speedtest-cli --csv
</code></pre>
<hr>
<h2><strong>4.8. Share results with a Speedtest.net URL</strong></h2>
<pre><code class="language-bash">speedtest-cli --share
</code></pre>
<p>This generates a public image link showing your results.</p>
<hr>
<h1><strong>5. Automating speed tests</strong></h1>
<h2><strong>5.1. Run a test every hour with cron</strong></h2>
<p>Edit your cron table:</p>
<pre><code class="language-bash">crontab -e
</code></pre>
<p>Add:</p>
<pre><code>0 * * * * /usr/bin/speedtest-cli --json &gt;&gt; /var/log/speedtest.log
</code></pre>
<p>This logs hourly results in JSON format.</p>
<hr>
<h2><strong>5.2. Graph your speeds with Grafana + InfluxDB</strong></h2>
<p>Many home lab builders push JSON output into:</p>
<ul>
<li>InfluxDB</li>
<li>Prometheus</li>
<li>Telegraf</li>
</ul>
<p>Then visualize in Grafana.</p>
<p>Example Telegraf input:</p>
<pre><code class="language-toml">[[inputs.exec]]
  commands = ["speedtest-cli --json"]
  data_format = "json"
</code></pre>
<hr>
<h1><strong>6. Troubleshooting</strong></h1>
<h2><strong>6.1. “Cannot retrieve speedtest configuration”</strong></h2>
<p>Often caused by:</p>
<ul>
<li>DNS issues</li>
<li>Firewall blocking outbound ports</li>
<li>Using a VPN</li>
</ul>
<p>Try:</p>
<pre><code class="language-bash">ping www.speedtest.net
</code></pre>
<p>If DNS fails, fix <code>/etc/resolv.conf</code> or your router DNS.</p>
<hr>
<h2><strong>6.2. Slow results compared to browser</strong></h2>
<p>CLI uses different test servers than the GUI. Try specifying a server:</p>
<pre><code class="language-bash">speedtest-cli --list | grep -i "your city"
speedtest-cli --server &lt;ID&gt;
</code></pre>
<hr>
<h2><strong>6.3. Python version conflicts</strong></h2>
<p>If installed via pip:</p>
<pre><code class="language-bash">pip uninstall speedtest-cli
pip3 install speedtest-cli
</code></pre>
<hr>
<h1><strong>7. speedtest-cli vs. Ookla speedtest (official)</strong></h1>

Feature | speedtest‑cli (Python) | Ookla speedtest (official)
-- | -- | --
Accuracy | Good | Excellent
Matches GUI results | Not always | Yes
JSON output | Yes | Yes
Server list | Yes | Yes
Install method | apt/pip | Official repo
Best for | Scripts, quick tests | Reliable benchmarking


<p>If you want the most accurate numbers, use the official version.</p>
<hr>
<h1><strong>8. Practical Examples</strong></h1>
<h2><strong>8.1. Log speeds with timestamps</strong></h2>
<pre><code class="language-bash">echo "$(date) - $(speedtest-cli --simple)" &gt;&gt; ~/speedlog.txt
</code></pre>
<h2><strong>8.2. Test only latency</strong></h2>
<pre><code class="language-bash">speedtest-cli --no-download --no-upload
</code></pre>
<h2><strong>8.3. Test using a specific interface</strong></h2>
<p>Use <code>--source</code>:</p>
<pre><code class="language-bash">speedtest-cli --source 192.168.10.10
</code></pre>
<p>Great for VLAN or multi-NIC home labs.</p>
<hr>
<h1><strong>9. Uninstalling</strong></h1>
<h2><strong>Remove Ubuntu repo version</strong></h2>
<pre><code class="language-bash">sudo apt remove speedtest-cli
</code></pre>
<h2><strong>Remove Ookla version</strong></h2>
<pre><code class="language-bash">sudo apt remove speedtest
</code></pre>
<hr>
<p>If you want, I can also build you:</p>
<ul>
<li>A <strong>Grafana dashboard</strong> for speedtest data</li>
<li>A <strong>Bash script</strong> that logs and rotates results</li>
<li>A <strong>systemd service</strong> to run periodic tests</li>
</ul>
<p>Just tell me which direction you want to take this.</p>
</body></html>