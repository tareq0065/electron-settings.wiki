<h3>
<a id="user-content-table-of-contents" class="anchor" href="#table-of-contents" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Table of Contents</h3>
<ul>
<li>
<a href="#electron-settings">Electron Settings</a>
<ul>
<li>
<a href="#class-settings">Class: <code>Settings</code></a>
<ul>
<li><a href="#has"><code>has()</code></a></li>
<li><a href="#set"><code>set()</code></a></li>
<li><a href="#setall"><code>setAll()</code></a></li>
<li><a href="#get"><code>get()</code></a></li>
<li><a href="#getall"><code>getAll()</code></a></li>
<li><a href="#delete"><code>delete()</code></a></li>
<li><a href="#deleteall"><code>deleteAll()</code></a></li>
<li><a href="#watch"><code>watch()</code></a></li>
<li><a href="#setpath"><code>setPath()</code></a></li>
<li><a href="#clearpath"><code>clearPath()</code></a></li>
<li><a href="#file"><code>file()</code></a></li>
</ul>
</li>
<li>
<a href="#class-observer">Class: <code>Observer</code></a>
<ul>
<li><a href="#dispose"><code>dispose()</code></a></li>
</ul>
</li>
</ul>
</li>
</ul>
<hr>
<br>
<h1>
<a id="user-content-electron-settings" class="anchor" href="#electron-settings" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Electron Settings</h1>
<br>
<br>
<h2>
<a id="user-content-class-settings" class="anchor" href="#class-settings" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Class: Settings</h2>
<br>
<h3>
<a id="user-content-has" class="anchor" href="#has" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>has()</h3>
<p><strong><code>settings.has(keyPath):boolean</code></strong></p>
<p>Returns a boolean indicating whether the settings object contains the given key path.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>keyPath</code></strong> <em>String</em>
</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Checks if the settings contains the key path <code>"foo.bar"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">has</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; true</span></pre></div>
<p>Checks if the settings contains the key path <code>"qux"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">has</span>(<span class="pl-s"><span class="pl-pds">'</span>qux<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; false</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-set" class="anchor" href="#set" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>set()</h3>
<p><strong><code>settings.set(keyPath, value[, options]):Settings</code></strong></p>
<p>Sets the value at the given key path and returns the <a href="#class-settings">Settings</a> instance. Chainable. See also: <a href="#setall"><code>setAll()</code></a>.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>keyPath</code></strong> <em>String</em> - The path to the key whose value we wish to set. This key need not already exist.</li>
<li>
<strong><code>value</code></strong> <em>Any</em> - The value to set the key at the chosen key path to. This must be a data type supported by JSON: an object, array, string, number, boolean, or <code>null</code>.</li>
<li>
<strong><code>options</code></strong> <em>Object</em> (optional)
<ul>
<li>
<code>prettify</code> <em>Boolean</em> (optional) - Prettify the JSON output. Defaults to <code>false</code>.</li>
</ul>
</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Changes the value at the key path <code>"foo.bar"</code> from <code>"baz"</code> to <code>"qux"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">set</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>qux<span class="pl-pds">'</span></span>);

<span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; "qux"</span></pre></div>
<p>Sets the value at the key path <code>"nice"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">set</span>(<span class="pl-s"><span class="pl-pds">'</span>nice<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>aqpw<span class="pl-pds">'</span></span>);

<span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>nice<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; "hotness"</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-setall" class="anchor" href="#setall" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>setAll()</h3>
<p><strong><code>settings.setAll(obj[, options]):Settings</code></strong></p>
<p>Sets all settings and returns the <a href="#class-settings">Settings</a> instance. Chainable. See also: <a href="#set"><code>set()</code></a>.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>obj</code></strong> <em>Object</em> - The new settings object.</li>
<li>
<strong><code>options</code></strong> <em>Object</em> (optional)
<ul>
<li>
<code>prettify</code> <em>Boolean</em> (optional) - Prettify the JSON output. Defaults to <code>false</code>.</li>
</ul>
</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Sets all settings.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-en">setAll</span>({ new<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>hotness<span class="pl-pds">'</span></span> });

<span class="pl-smi">settings</span>.<span class="pl-c1">getAll</span>();
<span class="pl-c"><span class="pl-c">//</span> =&gt; { "new": "hotness" }</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-get" class="anchor" href="#get" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>get()</h3>
<p><strong><code>settings.get(keyPath[, defaultValue]):any</code></strong></p>
<p>Returns the value at the given key path, or sets the value at that key path to the default value, if provided, if the key does not exist. See also: <a href="#getall"><code>getAll()</code></a>.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>keyPath</code></strong> <em>String</em>
</li>
<li>
<strong><code>defaultValue</code></strong> <em>Any</em> - The value to apply if the setting does not already exist.</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Gets the value at <code>"foo"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; { "bar": "baz" }</span></pre></div>
<p>Gets the value at <code>"foo.bar"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; "baz"</span></pre></div>
<p>Gets the value at <code>"qux"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>qux<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; undefined</span></pre></div>
<p>Gets the value at <code>"aqpw"</code>, with a default fallback.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>aqpw<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>nice<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; "nice"</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-getall" class="anchor" href="#getall" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>getAll()</h3>
<p><strong><code>settings.getAll():Object</code></strong></p>
<p>Returns all settings. See also: <a href="#get"><code>get()</code></a>.</p>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Gets all settings.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">getAll</span>();
<span class="pl-c"><span class="pl-c">//</span> =&gt; { "foo": { "bar": "baz" } }</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-delete" class="anchor" href="#delete" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>delete()</h3>
<p><strong><code>settings.delete(keyPath[, options]):Settings</code></strong></p>
<p>Deletes the key and value at the given key path and returns the <a href="#class-settings">Settings</a> instance. Chainable. See also: <a href="#deleteall"><code>deleteAll()</code></a>.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>keyPath</code></strong> <em>String</em>
</li>
<li>
<strong><code>options</code></strong> <em>Object</em> (optional)
<ul>
<li>
<code>prettify</code> <em>Boolean</em> (optional) - Prettify the JSON output. Defaults to <code>false</code>.</li>
</ul>
</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Deletes <code>"foo.bar"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">delete</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>);

<span class="pl-smi">settings</span>.<span class="pl-c1">get</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>);
<span class="pl-c"><span class="pl-c">//</span> =&gt; {}</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-deleteall" class="anchor" href="#deleteall" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>deleteAll()</h3>
<p><strong><code>settings.deleteAll([options]):Settings</code></strong></p>
<p>Deletes all settings and returns the <a href="#class-settings">Settings</a> instance. Chainable. See also: <a href="#delete"><code>delete()</code></a>.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>options</code></strong> <em>Object</em> (optional)
<ul>
<li>
<code>prettify</code> <em>Boolean</em> (optional) - Prettify the JSON output. Defaults to <code>false</code>.</li>
</ul>
</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Deletes all settings.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-en">deleteAll</span>();

<span class="pl-smi">settings</span>.<span class="pl-c1">getAll</span>();
<span class="pl-c"><span class="pl-c">//</span> =&gt; {}</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-watch" class="anchor" href="#watch" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>watch()</h3>
<p><strong><code>settings.watch(keyPath, handler):Observer</code></strong></p>
<p>Returns an <a href="#class-observer">Observer</a> instance which watches the given key path for changes and calls the given handler if the value changes. To unsubscribe from changes, call <a href="#dispose"><code>observer.dispose()</code></a>.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>keyPath</code></strong> <em>String</em> - The path to the key that we wish to watch for changes.</li>
<li>
<strong><code>handler</code></strong> <em>Function</em> - The callback that will be invoked if the value at the chosen key path changes. The context of this callback is that of the observer instance. The handler passes the following as arguments:
<ul>
<li>
<code>newValue</code> <em>Any</em>
</li>
<li>
<code>oldValue</code> <em>Any</em>
</li>
</ul>
</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Given:</p>
<div class="highlight highlight-source-json"><pre>{
  <span class="pl-s"><span class="pl-pds">"</span>foo<span class="pl-pds">"</span></span>: {
    <span class="pl-s"><span class="pl-pds">"</span>bar<span class="pl-pds">"</span></span>: <span class="pl-s"><span class="pl-pds">"</span>baz<span class="pl-pds">"</span></span>
  }
}</pre></div>
<p>Watch the key path <code>"foo.bar"</code>.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">watch</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>, (<span class="pl-smi">newValue</span>, <span class="pl-smi">oldValue</span>) <span class="pl-k">=&gt;</span> {
  <span class="pl-en">console</span>.<span class="pl-c1">log</span>(newValue);
  <span class="pl-c"><span class="pl-c">//</span> =&gt; "qux"</span>
});

<span class="pl-smi">settings</span>.<span class="pl-c1">set</span>(<span class="pl-s"><span class="pl-pds">'</span>foo.bar<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>qux<span class="pl-pds">'</span></span>);</pre></div>
<p>Dispose the key path watcher after it is created.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-k">const</span> <span class="pl-c1">observer</span> <span class="pl-k">=</span> <span class="pl-smi">settings</span>.<span class="pl-c1">watch</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>, <span class="pl-smi">newValue</span> <span class="pl-k">=&gt;</span> {
  <span class="pl-c"><span class="pl-c">//</span> body...</span>
});

<span class="pl-smi">observer</span>.<span class="pl-en">dispose</span>();</pre></div>
<p>Dispose the key path watcher once the key is deleted.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">watch</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>, <span class="pl-k">function</span> <span class="pl-en">handler</span>(<span class="pl-smi">newValue</span>) {
  <span class="pl-k">if</span> (newValue <span class="pl-k">===</span> <span class="pl-c1">undefined</span>) {
    <span class="pl-c1">this</span>.<span class="pl-en">dispose</span>();
  }
});

<span class="pl-smi">settings</span>.<span class="pl-c1">delete</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>);</pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-setpath" class="anchor" href="#setpath" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>setPath()</h3>
<p><strong><code>settings.setPath(filePath):Settings</code></strong></p>
<p>Sets a custom settings file path. By default, the settings file is stored in your app's <a href="http://electron.atom.io/docs/api/app/#appgetpathname" rel="nofollow">user data directory</a> in a file called <code>Settings</code>, but this method allows you to change this.</p>
<p><strong>Note:</strong> This method should be used cautiously, as it may have unintended consequences. In general, this method should only be used for debug purposes, and <em>not</em> in production apps.</p>
<hr>
<p><strong>Parameters</strong></p>
<ul>
<li>
<strong><code>filePath</code></strong> <em>String</em> - An absolute path to the settings file where the user data will be saved.</li>
</ul>
<hr>
<p><strong>Examples</strong></p>
<p>Get the path to the settings file.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-en">setPath</span>(<span class="pl-s"><span class="pl-pds">'</span>/Users/Nathan/Sites/tmp/custom.json<span class="pl-pds">'</span></span>);

<span class="pl-smi">settings</span>.<span class="pl-c1">file</span>();
<span class="pl-c"><span class="pl-c">//</span> =&gt; /Users/Nathan/Sites/tmp/custom.json</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-clearpath" class="anchor" href="#clearpath" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>clearPath()</h3>
<p><strong><code>settings.clearPath():Settings</code></strong></p>
<p>Clears the custom settings file path, if it exists. See <a href="#setpath"><code>setPath()</code></a>.</p>
<hr>
<p><strong>Examples</strong></p>
<p>Get the path to the settings file.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-en">clearPath</span>();

<span class="pl-smi">settings</span>.<span class="pl-c1">file</span>();
<span class="pl-c"><span class="pl-c">//</span> =&gt; /Users/Nathan/Library/Application\ Support/MyApp/Settings</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h3>
<a id="user-content-file" class="anchor" href="#file" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>file()</h3>
<p><strong><code>settings.file():string</code></strong></p>
<p>Returns the absolute path to where the settings file is or will be stored.</p>
<p>In general, the settings file is stored in your app's <a href="http://electron.atom.io/docs/api/app/#appgetpathname" rel="nofollow">user data directory</a> in a file called <code>Settings</code>. The default user data directory for your system can be found below.</p>
<ul>
<li>
<p><strong>MacOS</strong></p>
<p>If you're running macOS, your app's default user data directory is <code>~/Library/Application\ Support/&lt;Your App&gt;</code>.</p>
</li>
<li>
<p><strong>Windows</strong></p>
<p>If you're running Windows, your app's default user data directory is <code>%APPDATA%/&lt;Your App&gt;</code>.</p>
</li>
<li>
<p><strong>Linux</strong></p>
<p>If you're running Linux, your app's default user data directory is either <code>$XDG_CONFIG_HOME/&lt;Your App&gt;</code> or <code>~/.config/&lt;Your App&gt;</code>.</p>
</li>
</ul>
<br>
<p>If you wish, you may change your app's default user data directory by calling Electron's <a href="https://electron.atom.io/docs/api/app/#appsetpathname-path" rel="nofollow"><code>app.setPath()</code></a> method before the <code>ready</code> event of the <code>app</code> module is emitted, but this is <strong>not recommended</strong>, as it will likely cause unintended consequences. You may also change the location of the settings file path by using <a href="#setpath"><code>setPath()</code></a>.</p>
<hr>
<p><strong>Examples</strong></p>
<p>Get the path to the settings file.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">file</span>();
<span class="pl-c"><span class="pl-c">//</span> =&gt; /Users/Nathan/Application\ Support/MyApp/Settings</span></pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>
<br>
<h2>
<a id="user-content-class-observer" class="anchor" href="#class-observer" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Class: Observer</h2>
<br>
<h3>
<a id="user-content-dispose" class="anchor" href="#dispose" aria-hidden="true"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>dispose()</h3>
<p><strong><code>observer.dispose():void</code></strong></p>
<p>Disposes of this Observer instance. Has no return value.</p>
<hr>
<p><strong>Examples</strong></p>
<p>Spawns a new key path Observer, then disposes of it once the value has changed.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-smi">settings</span>.<span class="pl-c1">watch</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>, <span class="pl-k">function</span> <span class="pl-en">handler</span>(<span class="pl-smi">newValue</span>) {
  <span class="pl-c"><span class="pl-c">//</span> Do something...</span>
  <span class="pl-c1">this</span>.<span class="pl-en">dispose</span>();
});</pre></div>
<p>Spawns a new key path Observer, then disposes of it after ten seconds.</p>
<div class="highlight highlight-source-js"><pre><span class="pl-k">const</span> <span class="pl-c1">observer</span> <span class="pl-k">=</span> <span class="pl-smi">settings</span>.<span class="pl-c1">watch</span>(<span class="pl-s"><span class="pl-pds">'</span>foo<span class="pl-pds">'</span></span>, <span class="pl-smi">newValue</span> <span class="pl-k">=&gt;</span> {
  <span class="pl-c"><span class="pl-c">//</span> Do something...</span>
});

<span class="pl-c1">setTimeout</span>(() <span class="pl-k">=&gt;</span> {
  <span class="pl-smi">observer</span>.<span class="pl-en">dispose</span>();
}, <span class="pl-c1">1000</span> <span class="pl-k">*</span> <span class="pl-c1">10</span>)</pre></div>
<hr>
<p><a href="#table-of-contents">Back to Top</a></p>
<br>