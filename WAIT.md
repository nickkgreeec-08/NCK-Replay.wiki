<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WAIT</h1><p><code inline="">WAIT</code> is the final OpCode added in V1. It is among the more commonly used OpCodes since delays are really important for macros!</p><p>This OpCode doesn't need much explaining since it's easy to use and adapt to.</p><blockquote><p><strong>NOTE:</strong> The V1 recorder does not fully support the <code inline="">WAIT</code> OpCode yet. This will be changed in a future update!</p></blockquote><h3>Syntax</h3><pre><code class="language-text">WAIT 0 1
</code></pre><p>As mentioned, it doesn't really need much explaining since it's pretty straightforward:</p>
Argument | Description
-- | --
0 | Decides when the OpCode runs
1 | Decides how long the macro will wait

<p>So, for example:</p><pre><code class="language-text">WAIT 5 2
</code></pre><p>means that at <strong>5 seconds</strong>, NRS will pause the macro for <strong>2 seconds</strong> before continuing.</p></body></html><!--EndFragment-->
</body>
</html>