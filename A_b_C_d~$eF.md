doc file name

<dl>
<dt>term</dt>
<dd>def</dd>
</dl>

<section id="layout-content">

			<div class="refentry">

					<div class="show-hide-labels" style="">
		<span class="controls">
			<a>[?]</a>
		</span>
		<ul style="display: none">
			<li><a data-key="modifier">modifiers</a>
			</li><li class="has-classsynopsis" style="">[<a data-key="modifier" data-value="public">public</a></li>
			<li class="has-classsynopsis" style=""><a data-key="modifier" data-value="protected" class="strikethrough">protected</a></li>
			<li class="has-classsynopsis" style=""><a data-key="modifier" data-value="private" class="strikethrough">private</a>]</li>
			<li><a data-key="type">types</a></li>
			<li><a data-key="initializer">initializers</a></li>
		</ul>
	</div>
	
					<div class="refnamediv">
		<h1 class="refname">Cookie</h1>
		<p class="refpurpose"><span class="dc-title">Class Cookie</span></p>	</div>
	
				
					<div class="section" id="synopsis">
		<h3 class="title">Synopsis</h3>
													<div class="classsynopsis">
			<div class="classsynopsisinfo">
													<span class="modifier">abstract</span>
								class <span class="ooclass"><strong class="classname">Cookie</strong></span>
									<span class="ooclass"><span class="modifier">extends </span>CookieHeaders</span>
													<span class="oointerface">implements <span class="interfacename">\SomeOther</span></span>
								{
			</div>

			<div class="classsynopsisinfo classsynopsisinfo_comment">/* Traits */</div><div class="methodsynopsis">use CurlProxyTrait, CurlProxyTrait2;</div>
							<div class="classsynopsisinfo classsynopsisinfo_comment">/* Constants */</div>
				<div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT1"><strong><var class="varname">CONSTANT1</var></strong></a></var> <span class="initializer"> = <strong><code>123</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT2"><strong><var class="varname">CONSTANT2</var></strong></a></var> <span class="initializer"> = <strong><code>456</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT3"><strong><var class="varname">CONSTANT3</var></strong></a></var> <span class="initializer"> = <strong><code>789</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis"><span class="modifier">public</span> <span class="type">array</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT4"><strong><var class="varname">CONSTANT4</var></strong></a></var> <span class="initializer"> = <strong><code>'constant value 4'</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis"><span class="modifier">public</span> <span class="type">array</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT5"><strong><var class="varname">CONSTANT5</var></strong></a></var> <span class="initializer"> = <strong><code>'constant value 5'</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis"><span class="modifier">public</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT6"><strong><var class="varname">CONSTANT6</var></strong></a></var> <span class="initializer"> = <strong><code>'constant value 6'</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis"><span class="modifier">public</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT7"><strong><var class="varname">CONSTANT7</var></strong></a></var> <span class="initializer"> = <strong><code>'constant value 7'</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis"><span class="modifier">public</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT8"><strong><var class="varname">CONSTANT8</var></strong></a></var> <span class="initializer"> = <strong><code>'constant value 8'</code></strong></span><span class="initializer initializer-ending">;</span></div>			
			<div class="classsynopsisinfo classsynopsisinfo_comment">/* Properties */</div>
			<div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <span class="type">string</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/key"><strong>$<var class="varname">key</var></strong></a></var> <span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <span class="type">array</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/params"><strong>$<var class="varname">params</var></strong></a></var> <span class="initializer"> = <strong><code>[     [         1,         2,         3,     ], ]</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <span class="type">int</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/timestamp"><strong>$<var class="varname">timestamp</var></strong></a></var> <span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <span class="type">string</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/url"><strong>$<var class="varname">url</var></strong></a></var> <span class="initializer"> = <strong><code>'PHP_ROUND_HALF_UP'</code></strong></span><span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <span class="type">array</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/urlParts"><strong>$<var class="varname">urlParts</var></strong></a></var> <span class="initializer initializer-ending">;</span></div><div class="fieldsynopsis" style="display: none;"><span class="modifier">protected</span> <span class="type">string</span> <var class="varname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/value"><strong>$<var class="varname">value</var></strong></a></var> <span class="initializer initializer-ending">;</span></div>
			<div class="classsynopsisinfo classsynopsisinfo_comment">/* Methods */</div>
			<div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/__construct"><b>__construct</b></a></span> ( <span class="methodparam"><span class="type">string|array</span> <code class="parameter">$cookie</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span>, <span class="methodparam"><span class="type">string</span> <code class="parameter">$url</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span>, <span class="methodparam"><span class="type">int</span> <code class="parameter">$timestamp</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span> )</div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/filterGetValue"><b>filterGetValue</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$key</code></span>, <span class="methodparam"><span class="type">mixed</span> <code class="parameter">$value</code></span>, <span class="methodparam"><span class="type">bool</span> <code class="parameter">$raw</code><span class="initializer"> = <strong><code>FALSE</code></strong></span></span>, <span class="methodparam"><span class="type">bool</span> <code class="parameter">$orig</code><span class="initializer"> = <strong><code>FALSE</code></strong></span></span> )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/filterSetValue"><b>filterSetValue</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$key</code></span>, <span class="methodparam"><span class="type">mixed</span> <code class="parameter">$value</code></span> )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getCookie"><b>getCookie</b></a></span> (  )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getFilteredParam"><b>getFilteredParam</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$key</code></span>, <span class="methodparam"><span class="type">mixed</span> <code class="parameter">$value</code></span> )<span class="type"> : string|null</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getFullCookie"><b>getFullCookie</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$join</code><span class="initializer"> = <strong><code>'; '</code></strong></span></span>, <span class="methodparam"><span class="type">array</span> <code class="parameter">$keys</code><span class="initializer"> = <strong><code>[     'a',     1,     TRUE,     NULL, ]</code></strong></span></span> )<span class="type"> : string</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getKey"><b>getKey</b></a></span> (  )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getParam"><b>getParam</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$key</code></span>, <span class="methodparam"><span class="type">bool</span> <code class="parameter">$raw</code><span class="initializer"> = <strong><code>FALSE</code></strong></span></span> )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getStringDate"><b>getStringDate</b></a></span> ( <span class="methodparam"><span class="type">int</span> <code class="parameter">$date</code></span> )<span class="type"> : string</span></div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getUnixTime"><b>getUnixTime</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$date</code></span> )<span class="type"> : int</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getValue"><b>getValue</b></a></span> (  )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/isExpired"><b>isExpired</b></a></span> (  )<span class="type"> : bool</span></div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">abstract</span> <span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/parseCookie"><b>parseCookie</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">...$cookie</code></span> )<span class="type"> : bool</span></div><div class="methodsynopsis dc-description" style="display: none;"><span class="modifier">protected</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/parseCookieArray"><b>parseCookieArray</b></a></span> ( <span class="methodparam"><span class="type">\Iterator|array</span> <code class="parameter">$cookie</code></span> )</div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setCookie"><b>setCookie</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$name</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span>, <span class="methodparam"><span class="type">string</span> <code class="parameter">$value</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span>, <span class="methodparam"><span class="type">mixed</span> <code class="parameter">$expires</code><span class="initializer"> = <strong><code>1</code></strong></span></span>, <span class="methodparam"><span class="type">string</span> <code class="parameter">$path</code><span class="initializer"> = <strong><code>''</code></strong></span></span>, <span class="methodparam"><span class="type">string</span> <code class="parameter">$domain</code><span class="initializer"> = <strong><code>''</code></strong></span></span>, <span class="methodparam"><span class="type">bool</span> <code class="parameter">$secure</code><span class="initializer"> = <strong><code>FALSE</code></strong></span></span>, <span class="methodparam"><span class="type">bool</span> <code class="parameter">$httponly</code><span class="initializer"> = <strong><code>FALSE</code></strong></span></span>, <span class="methodparam"><span class="type">string</span> <code class="parameter">$samesite</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span>, <span class="methodparam"><span class="type">int</span> <code class="parameter">$maxage</code><span class="initializer"> = <strong><code>NULL</code></strong></span></span> )<span class="type"> : bool</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setKey"><b>setKey</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$key</code></span> )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setParam"><b>setParam</b></a></span> ( <span class="methodparam"><span class="type">string</span> <code class="parameter">$key</code></span>, <span class="methodparam"><span class="type">mixed</span> <code class="parameter">$value</code><span class="initializer"> = <strong><code>TRUE</code></strong></span></span> )<span class="type"> : mixed</span></div><div class="methodsynopsis dc-description"><span class="modifier">public</span> <span class="methodname"><a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setValue"><b>setValue</b></a></span> ( <span class="methodparam"><span class="type">mixed</span> <code class="parameter">$value</code></span> )<span class="type"> : void</span></div>			}
		</div>
					</div>
	
				<h2>Table of Contents</h2><h3>Constants</h3>	<ul class="chunklist chunklist_chapter chunklist_children">
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT1">CONSTANT1</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT2">CONSTANT2</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT3">CONSTANT3</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT4">CONSTANT4</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT5">CONSTANT5</a>				 — summary							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT6">CONSTANT6</a>				 —  Multi-line 2 *							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT7">CONSTANT7</a>				 —  Multi-line 1 *							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/constants/CONSTANT8">CONSTANT8</a>				 — // Inline							</li>
			</ul>
	<h3>Properties</h3>	<ul class="chunklist chunklist_chapter chunklist_children">
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/key">key</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/params">params</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/timestamp">timestamp</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/url">url</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/urlParts">urlParts</a>											</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/properties/value">value</a>											</li>
			</ul>
	<h3>Methods</h3>	<ul class="chunklist chunklist_chapter chunklist_children">
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/__construct">__construct</a>				 — Cookie constructor.							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/filterGetValue">filterGetValue</a>				 — Get a normalized value for a property Used specifically for determining `Expires` when there is `Max-Age`							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/filterSetValue">filterSetValue</a>				 — Normalize parameter values							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getCookie">getCookie</a>				 — Get a url encoded key/value pair for the cookie							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getFilteredParam">getFilteredParam</a>				 — Creates the key value pair fo the Full Cookie							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getFullCookie">getFullCookie</a>				 — Get the full cookie with all it's parameters							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getKey">getKey</a>				 — Get the key for the cookie							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getParam">getParam</a>				 — Get a cookie details by key							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getStringDate">getStringDate</a>				 — Get the string formatted date in GMT							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getUnixTime">getUnixTime</a>				 — Get the Unix Time. Used for `Expires`							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/getValue">getValue</a>				 — Get value for this cookie							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/isExpired">isExpired</a>				 — Determines if the cookie is expired or not							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/parseCookie">parseCookie</a>				 — Parses the input cookie string							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/parseCookieArray">parseCookieArray</a>				 — Parses the input cookie array							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setCookie">setCookie</a>				 — Manually set all the cookie arguments							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setKey">setKey</a>				 — Set the key for the cookie							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setParam">setParam</a>				 — Manually define a key							</li>
					<li>
				<a href="/manual/demo/RequestClient-Request2/classes/Cookie/methods/setValue">setValue</a>				 — Set the value for the cookie. No normalizing is done at this stage.							</li>
			</ul>
	
				
				
				
				
				
				
				
				
				
				
					<div class="refsect1 options" id="refsect1-options">
		<h3 class="title">Details</h3>
		<table class="doctable table">
						<thead>
			<tr>
									<th>Tag</th>
									<th>Summary</th>
							</tr>
			</thead>
			<tbody class="tbody">
							<tr>
											<td>@package</td>
											<td>RequestClient\Request</td>
											<td></td>
									</tr>
						</tbody>
		</table>
	</div>
	
				
				
				
			</div>

		</section>