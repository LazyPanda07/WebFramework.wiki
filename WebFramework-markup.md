Every executor must be described as follow:

<pre>
&lt;executor&gt;
	&lt;executor-name&gt;Executor Name&lt;/executor-name&gt;
	&lt;route&gt;/&lt;/route&gt;
	&lt;load-type&gt;initialization&lt;/load-type&gt;
	&lt;init-param&gt;
		&lt;param-name&gt;Parameter Name&lt;/param-name&gt;
		&lt;param-value&gt;Parameter Value&lt;/param-value&gt;
	&lt;/init-param&gt;
	&lt;init-param&gt;
		&lt;param-name&gt;Next Parameter Name&lt;/param-name&gt;
		&lt;param-value&gt;Next Parameter Value&lt;/param-value&gt;
	&lt;/init-param&gt;
&lt;/executor&gt;
</pre>

<pre>&lt;executor&gt; - start executor description</pre>
<pre>&lt;executor-name&gt; - executor class name(must be inline)</pre>
<pre>&lt;route&gt; - route for executor calling(must be inline)</pre>
<pre>&lt;load-type&gt; - load type for executor(can be initialization or dynamic).
If executor inherited from BaseStatelessExecutor it must be initialization, else dynamic(must be inline)</pre>
<pre>&lt;init-param&gt; - start executor's parameters description</pre>
<pre>&lt;param-name&gt; - name of parameter(must be inline)</pre>
<pre>&lt;param-value&gt; - value of parameter(must be inline)</pre>
<pre>&lt;/init-param&gt; - end executor's parameters description</pre>
<pre>&lt;/executor&gt; - end executor description</pre>