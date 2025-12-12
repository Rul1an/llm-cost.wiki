<!DOCTYPE html>
<html>
<head>
<h1>llm-cost</h1>
</head>
<body>
<p><strong>The command-line tool for LLM Cost Engineering.</strong></p>
<blockquote>
<p>Calculate, simulate, and prevent cost spikes in your prompts.</p>
</blockquote>
<h2>Features</h2>
<ul>
<li><strong>Deterministic Estimation</strong>: Accurate token counting (tiktoken) and price calculation.</li>
<li><strong>CI/CD Gates</strong>: Block PRs that exceed budget or cost-increase thresholds.</li>
<li><strong>Resource IDs</strong>: Cryptographic identification of prompts for FinOps/Focus.
<li><strong>Secure</strong>: Verifies pricing database signatures (Minisign).</li>
</ul>
<h2>Installation</h2>
<h3>Mac / Linux</h3>
<pre><code class="language-bash">brew install Rul1an/tap/llm-cost
</code></pre>
<h3>From Source</h3>
<pre><code class="language-bash">git clone https://github.com/Rul1an/llm-cost
cd llm-cost
zig build -Doptimize=ReleaseSafe
</code></pre>
<h2>Quick Start</h2>
<pre><code class="language-bash">llm-cost init
llm-cost estimate src/prompts/
</code></pre>
</body>
</html>