<hr>
<h2>📘 Join Worker Nodes to Elasticsearch Cluster</h2>
<p>This playbook automates the process of joining Elasticsearch worker nodes to an existing cluster using an enrollment token generated on the master node.</p>
<h3>📂 File: <code>join-each-node.yml</code></h3>
<hr>
<h3>🔍 Purpose</h3>
<p>This playbook is used to:</p>
<ul>
<li>
<p>Automatically generate a secure enrollment token from the Elasticsearch master node.</p>
</li>
<li>
<p>Use that token to enroll each node in the <code>elasticsearch_nodes</code> group into the cluster.</p>
</li>
<li>
<p>Gracefully stop and start the Elasticsearch service during the process.</p>
</li>
</ul>
<hr>
<h3>🛠️ Hosts</h3>
<ul>
<li>
<p><strong>Target group</strong>: <code>elasticsearch_nodes</code></p>
</li>
<li>
<p><strong>Delegated host for token generation</strong>: First host in the <code>elasticsearch_master</code> group</p>
</li>
</ul>
<hr>
<h3>⚙️ Variables</h3>

Variable | Description | Default
-- | -- | --
es_bin_dir | Path to the Elasticsearch binary directory | /usr/share/elasticsearch/bin


<hr>
<h3>🧩 Tasks Breakdown</h3>
<ol>
<li>
<p><strong>Generate Token from Master</strong></p>
<ul>
<li>
<p>Delegates command execution to the first host in <code>elasticsearch_master</code> group.</p>
</li>
<li>
<p>Runs <code>elasticsearch-create-enrollment-token</code> with <code>-s node</code> to generate a secure token.</p>
</li>
<li>
<p>Stores the output in the <code>enrollment_token</code> variable.</p>
</li>
</ul>
</li>
<li>
<p><strong>Show Token (for Debugging)</strong></p>
<ul>
<li>
<p>Prints the generated token to standard output using <code>debug</code>.</p>
</li>
<li>
<p>Useful for troubleshooting or verification during development.</p>
</li>
</ul>
</li>
<li>
<p><strong>Stop Elasticsearch</strong></p>
<ul>
<li>
<p>Stops the Elasticsearch service on the target worker node to prepare for reconfiguration.</p>
</li>
</ul>
</li>
<li>
<p><strong>Join Node to Cluster</strong></p>
<ul>
<li>
<p>Uses <code>elasticsearch-reconfigure-node</code> along with the enrollment token to securely join the node to the cluster.</p>
</li>
<li>
<p>The command is prefixed with <code>printf "y\n"</code> to automatically accept prompts.</p>
</li>
</ul>
</li>
<li>
<p><strong>Start Elasticsearch</strong></p>
<ul>
<li>
<p>Starts and enables the Elasticsearch service again to apply the configuration.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3>🔐 Security Considerations</h3>
<ul>
<li>
<p>The enrollment token is short-lived and valid only for secure node joining.</p>
</li>
<li>
<p>Token is obtained from the master node to avoid manual secret sharing.</p>
</li>
</ul>
<hr>
<h3>🧪 Example Inventory</h3>
<pre><code class="language-ini">[elasticsearch_master]
192.168.100.10

[elasticsearch_nodes]
192.168.100.11
192.168.100.12
</code></pre>
<hr>
<h3>✅ Prerequisites</h3>
<ul>
<li>
<p>Passwordless SSH connectivity to all nodes.</p>
</li>
<li>
<p>Elasticsearch must be pre-installed on all nodes.</p>
</li>
<li>
<p>Master node must already be initialized.</p>
</li>
</ul>
<hr>
<h3>🚀 Usage</h3>
<p>Run the playbook with:</p>
<pre><code class="language-bash">ansible-playbook -i inventory.ini playbooks/join-each-node.yml
</code></pre>