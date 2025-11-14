<html><head></head><body><p>Below is a <strong>comprehensive, in-depth tutorial on the Linux <code inline="">df</code> command</strong>, including concepts, flags, examples, best practices, and troubleshooting tips. This guide is designed for beginners and intermediate Linux users, but it also includes advanced usage patterns helpful in professional environments.</p>
<hr>
<h1>🧰 <strong>Linux <code inline="">df</code> Command — Complete Tutorial</strong></h1>
<p>The <code inline="">df</code> command (short for <strong>disk free</strong>) is a built-in Linux utility used to report the amount of disk space <strong>used</strong> and <strong>available</strong> on mounted filesystems. It is one of the first commands system administrators use when diagnosing storage issues or checking disk capacity.</p>
<hr>
<h1>📌 <strong>1. What <code inline="">df</code> Actually Reports</strong></h1>
<p><code inline="">df</code> does <strong>not</strong> show free disk space per directory or file. It reports information <strong>per filesystem</strong>, such as:</p>
<ul>
<li>
<p>Total size</p>
</li>
<li>
<p>Space used</p>
</li>
<li>
<p>Space available to non-root users</p>
</li>
<li>
<p>Percentage used</p>
</li>
<li>
<p>Mount point</p>
</li>
</ul>
<p>It reads metrics directly from the filesystem metadata, not by scanning individual files.</p>
<hr>
<h1>📌 <strong>2. Basic Syntax</strong></h1>
<pre><code class="language-bash">df [options] [file]
</code></pre>
<p>If run with no arguments, it displays all mounted filesystems.</p>
<hr>
<h1>📌 <strong>3. Basic Usage</strong></h1>
<h3>✔ Example: Show all mounted filesystems</h3>
<pre><code class="language-bash">df
</code></pre>
<p>You’ll see output similar to:</p>
<pre><code>Filesystem     1K-blocks     Used Available Use% Mounted on
/dev/sda2       20511356 10523612   8929456  55% /
tmpfs             812384        0    812384   0% /dev/shm
/dev/sda1         523248    11344    500904   3% /boot/efi
</code></pre>
<h3>Columns Explained</h3>

Column | Meaning
-- | --
Filesystem | Device or virtual FS
1K-blocks | Total filesystem size in 1K blocks
Used | Disk space currently used
Available | Disk space available to unprivileged users
Use% | Percent used (Used ÷ Total)
Mounted on | Mount point of filesystem


<hr>
<h1>🎉 <strong>Final Notes</strong></h1>
<p>The <code inline="">df</code> command is essential for:</p>
<ul>
<li>
<p>Monitoring system health</p>
</li>
<li>
<p>Debugging performance issues</p>
</li>
<li>
<p>Preventing system crashes</p>
</li>
<li>
<p>Writing monitoring scripts</p>
</li>
<li>
<p>Managing large-scale Linux environments</p>
</li>
</ul>
<p>Once you combine <code inline="">df</code> with other commands like <code inline="">du</code>, <code inline="">sort</code>, and <code inline="">awk</code>, it becomes a powerful diagnostic tool.</p>
<hr>
<p>If you'd like, I can also create:</p>
<p>✅ A PDF cheat sheet<br>
✅ A side-by-side comparison of <code inline="">df</code> vs <code inline="">du</code><br>
✅ Example scripts that send alerts when disk usage is high</p>
<p>Want any of those?</p></body></html>