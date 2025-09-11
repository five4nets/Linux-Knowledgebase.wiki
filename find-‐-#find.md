<html contenteditable="false"><head><style>a{text-decoration:none;color:#464feb}</style></head><body><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><p>Here’s a <strong>detailed tutorial</strong> on the <code>find</code> command in Linux, one of the most powerful tools for locating files and directories based on a wide range of criteria.</p>
<hr>
<h2 id="whatisthefindcommand">🧭 What is the <code>find</code> Command?</h2>
<p>The <code>find</code> command searches for files and directories in a directory hierarchy. It can filter results based on name, type, size, permissions, modification time, and more.</p>
<hr>
<h2 id="basicsyntax">🔧 Basic Syntax</h2>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find [path] [expression]\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find [path] [expression]
</code></pre><span></span><p></p>
<ul>
<li><strong><code>[path]</code></strong>: Where to start the search (e.g., <code>/</code>, <code>.</code>, <code>/home/user</code>)</li>
<li><strong><code>[expression]</code></strong>: Criteria to match (e.g., <code>-name</code>, <code>-type</code>, <code>-size</code>)</li>
</ul>
<hr>
<h2 id="commonexamples">📂 Common Examples</h2>
<h3 id="1findbyname">1. <strong>Find by Name</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -name \&quot;file.txt\&quot;\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -name "file.txt"
</code></pre><span></span><p></p>
<p>🔍 Searches for <code>file.txt</code> in the current directory and subdirectories.</p>
<ul>
<li>Case-insensitive:
<span><span></span><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -iname \&quot;file.txt\&quot;\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -iname "file.txt"
</code></pre><span></span></span></li>
</ul>
<h3 id="2findbyfiletype">2. <strong>Find by File Type</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find /var/log -type f\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find /var/log -type f
</code></pre><span></span><p></p>
<p>📄 Finds all regular files in <code>/var/log</code>.</p>
<ul>
<li>Directories:
<span><span></span><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -type d\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -type d
</code></pre><span></span></span></li>
</ul>
<h3 id="3findbyextension">3. <strong>Find by Extension</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -name \&quot;*.log\&quot;\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -name "*.log"
</code></pre><span></span><p></p>
<p>🧾 Finds all <code>.log</code> files.</p>
<h3 id="4findbysize">4. <strong>Find by Size</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -size +100M\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -size +100M
</code></pre><span></span><p></p>
<p>📦 Finds files larger than 100 MB.</p>
<ul>
<li>Smaller than 1 KB:
<span><span></span><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -size -1k\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -size -1k
</code></pre><span></span></span></li>
</ul>
<h3 id="5findbymodificationtime">5. <strong>Find by Modification Time</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -mtime -7\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -mtime -7
</code></pre><span></span><p></p>
<p>🕒 Finds files modified in the last 7 days.</p>
<ul>
<li>Modified more than 30 days ago:
<span><span></span><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -mtime +30\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -mtime +30
</code></pre><span></span></span></li>
</ul>
<h3 id="6findbypermissions">6. <strong>Find by Permissions</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -perm 644\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -perm 644
</code></pre><span></span><p></p>
<p>🔐 Finds files with exact permission <code>644</code>.</p>
<ul>
<li>Executable by owner:
<span><span></span><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -perm -u=x\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -perm -u=x
</code></pre><span></span></span></li>
</ul>
<hr>
<h2 id="combiningwithactions">🔄 Combining with Actions</h2>
<h3 id="7deletefoundfiles">7. <strong>Delete Found Files</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -name \&quot;*.tmp\&quot; -delete\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -name "*.tmp" -delete
</code></pre><span></span><p></p>
<p>⚠️ Deletes all <code>.tmp</code> files. Use with caution!</p>
<h3 id="8executeacommandoneachfile">8. <strong>Execute a Command on Each File</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -name \&quot;*.log\&quot; -exec gzip {} \\;\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -name "*.log" -exec gzip {} \;
</code></pre><span></span><p></p>
<p>📦 Compresses each <code>.log</code> file using <code>gzip</code>.</p>
<ul>
<li>Safer with confirmation:
<span><span></span><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -name \&quot;*.log\&quot; -ok gzip {} \\;\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -name "*.log" -ok gzip {} \;
</code></pre><span></span></span></li>
</ul>
<hr>
<h2 id="advancedusage">🧠 Advanced Usage</h2>
<h3 id="9findemptyfilesordirectories">9. <strong>Find Empty Files or Directories</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -empty\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -empty
</code></pre><span></span><p></p>
<h3 id="10findfilesownedbyauser">10. <strong>Find Files Owned by a User</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find /home -user shawn\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find /home -user shawn
</code></pre><span></span><p></p>
<h3 id="11findandprintfiledetails">11. <strong>Find and Print File Details</strong></h3>
<p><span><span></span></span></p><pre loop-creation-data="{&quot;dataType&quot;:&quot;Code&quot;,&quot;data&quot;:{&quot;codeLanguage&quot;:&quot;Shell&quot;,&quot;code&quot;:&quot;find . -type f -exec ls -lh {} \\;\n&quot;}}" unfurl="true" lang="en-us"><code preview="Code" class="language-Shell">find . -type f -exec ls -lh {} \;
</code></pre><span></span><p></p>
<hr>
<h2 id="testbeforeyouact">🧪 Test Before You Act</h2>
<p>Always test your <code>find</code> command without <code>-delete</code> or <code>-exec</code> first to ensure it matches the right files.</p>
<hr>
<h2 id="summarytable">📘 Summary Table</h2>

Option | Description
-- | --
-name | Match file name
-type | Match file type (f, d, etc.)
-size | Match file size
-mtime | Match modification time
-perm | Match file permissions
-user | Match file owner
-exec | Run command on each result
-delete | Delete matching files


<hr>
<p>Would you like this tutorial as a <strong>printable PDF</strong> or a <strong>cheat sheet</strong> version?</p></div></body></html>