(Imported from [the original blog post](http://boredzo.org/blog/archives/2009-11-07/warnings) and updated.)

----

There are some warnings I don’t turn on, for any of several reasons:

- They’re inapplicable. For example, “‘Effective C++’ Violations” doesn’t apply to me, because I don’t write C++ code.
- They don’t help anything. An example is “Four Character Literals”, which is about <code>'abcd'</code> literals for four-byte-code types such as <code>OSType</code>. These sacrifice something convenient for no benefit, so I leave them off.
- They are impossible for me to fix. An example is “Multiple Definition Types for Selector”. Cocoa raises that one all over its headers, and I can’t do anything about Cocoa.

The rest of the warnings, I turn on because either they make something clearer or they tell me about either real or potential (i.e., future real) bugs. They are:

### The warnings

<ul>
<li>
<h4>Check Switch Statements</h4>
<blockquote><p>Warn whenever a switch statement has an index of enumeral type and lacks a case for one or more of the named codes of that enumeration.  The presence of a default label prevents this warning.</p>
</blockquote>
<p>Leave no case unhandled.</p>
<p>Consider whether a <code>default:</code> label is appropriate for your enumeration. If your <code>switch</code> statement handles all possible values, cut out the <code>default</code> and assert that the value is one of the possible ones instead. An easy way to do this, if the enumeration values are serial and the enumeration is not part of an API you expose, is to have one extra name defined as the number of possible values:</p>
<pre>enum Foo {
	kFooFoo,
	kFooBar,
	kFooBaz,
	kFooNumberOfValidFooValues
};
</pre>
<p>Then, in your assertion macro, compare the value against that name:</p>
<pre>#define MyParameterAssertValidFoo(foo) \
	NSAssert1(((foo) &gt; -1) && ((foo) &lt; kFooNumberOfValidFooValues), @"Invalid Foo value: %d", (foo));</pre>
<p>When you add <code>kFooQux</code>, insert it above <code>kFooNumberOfValidFooValues</code>, and the value of <code>kFooNumberOfValidFooValues</code> will increase by one to fit it.</p>
<p>The result is that your switch statement covers all known values for the enumeration (or you get a warning because it doesn't), and your method throws an exception (from the assertion) whenever anyone passes an unknown value.</p>
</li>
<li>
<h4>Empty Loop Bodies</h4>
<p>This is deep in “warn you when the compiler thinks you forgot something” territory. I don't know about you, but I forget to finish writing a method before trying to use it rather frequently. Anything that shortens the hit-Build-to-smack-forehead time is a good thing in my book.</p>
</li>
<li>
<h4><code>-Wextra</code></h4>
<p>This includes a bunch of other warnings that have their own flags, but it also includes one that doesn't have a flag of its own: comparing a pointer relationally against zero. There is no good reason to have a comparison such as <code>myPtr &lt; 0</code>, and this option tells the compiler to warn you when you do that.</p>
<p>I do add <code>-Wno-unused-parameter</code> to this one, since <code>-Wextra</code> includes <code>-Wunused-parameter</code> and I find that warning to be one of the worst noise offenders. (See “Unused Parameter”, below.)</p>
</li>
<li>
<h4>Hidden Local Variables</h4>
<blockquote><p>Warn whenever a local variable shadows another local variable, parameter or global variable or whenever a built-in function is shadowed.</p>
</blockquote>
<p>One common way to get this warning is to name a variable <code>index</code>, because there is a function by that name in the standard C library. That's not as much of a false positive as you may think: If you fail to declare your <code>index</code> variable, all your references to it will actually refer to the <code>index</code> <em>function</em>. You can see how it would be bad to send a message such as <code>[myArray objectAtIndex:index]</code> with this bug.</p>
<p>The solution is simple: <a href="http://boredzo.org/blog/archives/2009-11-05/the-peril-of-the-index-function">Never, ever name a variable <code>index</code>.</a></li>
<li>
<h4>Implicit Conversion to 32 Bit Type</h4>
<blockquote><p>Warn if a value is implicitly converted from a 64 bit type to a 32 bit type.</p>
</blockquote>
<p>This is most useful when converting old code to work correctly in a 64-bit architecture. Storing a pointer into an <code>int</code> variable (such as a reference constant) when targeting an LP64 architecture is a good way to get this warning, and rightly so.</p>
</li>
<li>
<h4>Implicit Constant Conversions</h4>
<blockquote><p>Warn about implicit conversions of constant values that cause the constant value to change, either through a loss of precision, or entirely in its meaning.</p></blockquote>
</li>
<li>
<h4>Implicit Enum Conversions</h4>
<blockquote><p>Warn about implicit conversions between different kinds of <code>enum</code> values.  For example, this can catch issues when using the wrong <code>enum</code> flag as an argument to a function or method.</p></blockquote>
<p>With the new <a href="http://nshipster.com/ns_enum-ns_options/">strongly-typed enumerations</a>, the compiler can now tell which APIs expect which enumerated types (in most cases—some <code>enum</code>s don't yet use the new goodness). This is very helpful when you use the wrong one, which is very possible for certain pairs of similar-looking yet unrelated value names.</p>
</li>
<li>
<h4>Implicit Integer to Pointer Conversions</h4>
<blockquote><p>Warn about implicit conversions between pointers and integers.  For example, this can catch issues when one incorrectly intermixes using <code>NSNumber*</code>'s and raw integers.</p></blockquote>
<p>Despite the name in Xcode, the description implies that this covers conversions in both directions.</p>
</li>
<li>
<h4>Implicit retain of '<code>self</code>' within blocks</h4>
<blockquote><p>Warn about implicit retains of '<code>self</code>' within blocks, which can create a retain-cycle.</p></blockquote>
<p>The obvious case is actually saying <code>self</code>, but it's also possible to implicitly refer to <code>self</code> by accessing an instance variable within the block (such an expression is implicitly <code>self-&gt;_myIvar</code>). If you can't find a single <code>self</code> anywhere in the block, then it's probably that.</p>
</li>
<li>
<h4>Implicit Signedness Conversions</h4>
<blockquote><p>Warn about implicit integer conversions that change the signedness of an integer value.</p>
</blockquote>
<p>Every integer type has a range, and that range is partly dependent on the sign of the type. Signed types extend down into negative territory; unsigned types don't, but have twice the reach in the positive direction.</p>
<p>For values in the intersection, a cast from signed to unsigned or <span lang="la">vice versa</span> is harmless: the value is still in range, so it remains unchanged; no data loss occurs.</p>
<p>For values in either difference, however, a cast that cuts that section of the number line off is a problem waiting to happen: When you have such a value, and try to put it where it won't fit, the number that comes out of the transmogrifier may make no sense.</p>
<p>Indexes are the most common example: A large enough unsigned number, especially in a 32-bit or smaller type, becomes negative when cast to signed; inversely, a negative number may end up a very large unsigned number.</p>
<p>These tend to be very subtle and hard-to-diagnose bugs, often requiring the interpretation of strange application behavior and eventually the examination of variables. It's much nicer to have the problem pointed out at compile time.</p>
<p>See also: “Suspicious Implicit Conversions”.</p>
</li>
<li>
<h4>Initializer Not Fully Bracketed</h4>
<blockquote><p>Example, Here initializer for a is not fully bracketed, but that for b is fully bracketed.</p>
<pre>
	int a[2][2] = { 0, 1, 2, 3 };
	int b[2][2] = { { 0, 1 }, { 2, 3 } };</pre>
</blockquote>
<p>This is a cleanliness warning. It also applies to structures, such as <code>NSRect</code>:</p>
<pre>
NSRect warns = { 0.0f, 0.0f, 640.0f, 480.0f };
NSRect doesNotWarn = { { 0.0f, 0.0f }, { 640.0f, 480.0f } };</pre>
<p>(In real code, I'm more likely to use <code>NSZeroPoint</code> instead of the <code>{ 0.0f, 0.0f }</code> element above. It's harder to spell that wrong and get away with it than it is to get away with typing <code>9.9f</code>, <code>1.1f</code>, or <code>2.2f</code> instead of <code>0.0f</code>.)</li>
<li>
<h4>Mismatched Return Type</h4>
<blockquote><p>Causes warnings to be emitted when a function with a defined return type (not <code>void</code>) contains a return statement without a return-value.  Also emits a warning when a function is defined without specifying a return type.</p>
</blockquote>
</li>
<li>
<h4>Missing Braces and Parentheses</h4>
<blockquote><p>Warn if parentheses are omitted in certain contexts, such as when there is an assignment in a context where a truth value is expected, or when operators are nested whose precedence people often get confused about.</p>
<p>Also warn about constructions where there may be confusion to which if statement an else branch belongs.  Here is an example of such a case:</p>
<pre>
	if (a)
		if (b)
			foo ();
	else
		bar ();</pre>
<p>In C, every else branch belongs to the innermost possible if statement, which in this example is <code>if (b)</code>.  This is often not what the programmer expected, as illustrated in the above example by indentation the programmer chose.</p>
</blockquote>
<p>This may appear to be just a cleanliness warning, but as you can see from the example, it can also warn you about code that may not flow the way you expect it to.</p>
</li>
<li>
<h4>Missing Fields in Structure Initializers</h4>
<blockquote><p>Warn if a structure's initializer has some fields missing.  For example, the following code would cause such a warning, because "<code>x.h</code>" is implicitly zero:</p>
<pre>
    struct s { int f, g, h; };
    struct s x = { 3, 4 };</pre>
<p>This option does not warn about designated initializers, so the following modification would not trigger a warning:</p>
<pre>
    struct s { int f, g, h; };
    struct s x = { .f = 3, .g = 4 };</pre>
</blockquote>
<p>I'm not sure why it warns about the former and not the latter, since all the members get initialized in both code examples (C99 §6.7.8 ¶21). If nothing else, this warning is good motivation for you to switch to designated initializers, which make your code more explicit about which members it's initializing.</p>
</li>
<li>
<h4>Missing Newline At End Of File</h4>
<p>Another cleanliness warning—this one, about the cleanliness of diffs.</p>
</li>
<li>
<h4>Overriding Deprecated Objective-C Methods</h4>
<blockquote><p>Warn if an Objective-C class either subclasses a deprecated class or overrides a method that has been marked deprecated.</p>
</blockquote>
<p>Deprecated stuff will go away someday and tends to be a low priority for bug fixes in the meantime. (For example, Apple have explicitly said they're not fixing things in QTKit anymore. If you're still using it, it <em>will</em> break eventually, and then you will be screwed.)</p>
<p>Calls to deprecated methods get warnings anyway. This is a different situation: generally, one where <em>you</em> will be called, according to an interface that has been wholly or partially deprecated.</p>
<p>That deprecation means that those calls may stop coming in someday. If there's a replacement for the class or method(s) you were overriding, it would be nice to have moved to it before then.</p>
</li>
<li>
<h4>Sign Comparison</h4>
<blockquote><p>Warn when a comparison between signed and unsigned values could produce an incorrect result when the signed value is converted to unsigned.</p>
</blockquote>
</li>
<li>
<h4><del>Strict Selector Matching</del></h4>
<blockquote><p>Warn if multiple methods with differing argument and/or return types are found for a given selector when attempting to send a message using this selector to a receiver of type "<code>id</code>" or "<code>Class</code>".  <strong>When this setting is disabled, the compiler will omit such warnings if any differences found are confined to types which share the same size and alignment.</strong></p>
</blockquote>
<p>I <em>don't</em> turn this one on, because it's unnecessary. When the multiple declarations differ significantly (e.g., one method returns an object and the other returns a <code>float</code>), the compiler will raise the warning whether it's turned on or not. When the declarations don't differ significantly (e.g., both methods return an object), the difference won't cause a problem, so you don't need to worry about it.</p>
<p>So, you should leave this one off.</p>
</li>
<li>
<h4>Suspicious Implicit Conversions</h4>
<blockquote>
<p>Warn about various implicit conversions that can lose information or are otherwise suspicious.</p>
</blockquote>
<p>The most obvious example being an implicit conversion to a smaller or less-precise type, such as passing an <code>NSUInteger</code> (e.g., from an ANDed bit mask) where a <code>BOOL</code> is expected.</p>
<p>See also: “Implicit Signedness Conversions”.</p>
</li>
<li>
<h4>Typecheck Calls to <code>printf</code>/<code>scanf</code></h4>
<blockquote><p>Check calls to <code>printf</code> and <code>scanf</code>, etc., to make sure that the arguments supplied have types appropriate to the format string specified, and that the conversions specified in the format string make sense.</p>
</blockquote>
<p>Despite the name and description, this option <em>does</em> cover <code>stringWithFormat:</code>, <code>NSLog</code>, and friends nowadays. It's <em>really</em> good for heading off crashes from a conversion specifier that doesn't match the corresponding value, or from fewer values being passed than are described in the string (especially problematic when <code>%@</code> or <code>%s</code> are involved).</p>
<p>You probably also want to use <code>-Wformat=2</code> (in “Other Warning Flags”), which <a href="http://stackoverflow.com/q/15171017/30461">enables at least one extra check</a>. Notably, this will warn if you pass a non-literal string for the format. Among the kinds of bugs that catches: the common rookie mistake of passing user or file or even network input there.</p>
<p>If you still have code that pre-dates <a href="http://nshipster.com/at-compiler-directives/">object literals</a>, then the biggest reason to turn this on is that it checks your use of methods that take a <code>nil</code>-terminated list of arguments:</p>
<pre>NSArray *array = [NSArray arrayWithObjects:@"foo", @"bar"];</pre>
<p>That message should have a <code>nil</code> after the last argument. With this warning turned on, the compiler will point out that I don't. (The ideal fix, of course, is to replace this with a <code>@[ … ]</code> literal.)</p>
</li>
<li>
<h4>Undeclared Selector</h4>
<blockquote><p>Warn if a "<code>@selector(...)</code>" expression referring to an undeclared selector is found.  A selector is considered undeclared if no method with that name has been declared before the "<code>@selector(...)</code>" expression, either explicitly in an <code>@interface</code> or <code>@protocol</code> declaration, or implicitly in an <code>@implementation</code> section.</p>
</blockquote>
<p>Another benefit of this warning is that you can use it to get a warning when you pass a wrong key to a KVC, KVO, KVV, or Bindings method. <a href="http://zathras.de/blog-safe-key-value-coding.htm">Uli Kusterer has a macro for that.</a></p>
</li>
<li>
<h4><code>-Wunreachable-code</code></h4>
<p>You might think that having code that simply doesn't get run wouldn't be that major of a problem. <a href="http://www.wired.com/threatlevel/2014/02/gotofail/">You would be wrong.</a></p>
<p>(I should point out that, as of Xcode 5.0.2 and [2b3ef4], this option doesn't actually catch my reduced version of that bug. I'm not sure if it's my error or Clang's.)</p>
</li>
<li>
<h4>Unused Functions</h4>
<blockquote><p>Warn whenever a static function is declared but not defined or a non-inline static function is unused.</p>
</blockquote>
<p>Works best with a policy of declaring any function as <code>static</code> that you don't need to be visible elsewhere in your program.</p>
</li>
<li>
<h4>Unused Labels</h4>
</li>
<li>
<h4>Unused Values</h4>
</li>
<li>
<h4>Unused Variables</h4>
<p>These follow the general rule of “code you don't have is code you don't have to debug”. If you're not using a label, expression statement, or variable, you don't need it, and you will find your code clearer without it.</p>
<p>You may notice that I <em>don't</em> turn on Unused Parameters. Most times when I trip that warning, it's a callback function or method, so I can't get rid of the argument. Rather than litter my code with bright yellow <code>#pragma unused(<var>foo</var>)</code> directives, I prefer to just turn this one off. (See my rule above about less code being better.)</li>
</ul>

### Analyzer options

- #### Floating Point Value used as Loop Counter
  > Warn on using a floating point value as a loop counter (CERT: FLP30-C, FLP30-CPP).

  Just the fact that Xcode includes a CERT citation in its description should be reason enough to turn this one on. But if it's not, [here's what they have to say about it](https://www.securecoding.cert.org/confluence/display/seccode/FLP30-C.+Do+not+use+floating-point+variables+as+loop+counters).

  Don't miss the examples, one of which “may iterate 9 or 10 times” and the other of which is, “on many implementations”, an infinite loop.
- #### Use of '`rand`' functions
  >Warn on uses of '<code>rand</code>', '<code>random</code>', and related functions which produce predictable random number sequences.  Use <code>arc4random</code> instead.
  
  Or <code>arc4random_uniform</code>, when you need a fair random number from 0 to some maximum integer, or <code>arc4random_buf</code>, when you need to fill a buffer with random bytes (and you don't need to draw on /dev/random, either directly or via <code>SecRandomCopyBytes</code>).

### Other related options

<p>Once I have turned on all of these warnings and then eradicated them from my code, I turn on two more build settings:</p>

<ul>
<li>
<h4>Treat Warnings as Errors</h4>
<p>I call this “hardass mode”.</p>
<p>Remember what I said above: Almost all of these warnings represent real or potential (i.e., future) bugs in my program. Rather than tolerate them, I turn this setting on so that any time I write such a bug, I break the build.</p>
<p>I haven't been able to turn this on yet in Adium or Growl, although I have turned it on in Adium's Spotlight-importer project. I do, however, turn it on in all of my solo projects.</li>
<li>
<h4>Run Static Analyzer</h4>
<blockquote><p>Activating this setting will cause Xcode to run the Clang static analysis tool on qualifying source files.</p>
</blockquote>
<p>The Clang Static Analyzer is the find-your-bugs-for-you tool you've heard so much about. This setting makes Xcode run it whenever you build. Thus, every build, you get all those <del>warnings</del> errors <em>and</em> your analysis results.</p>
<p>Whenever possible, I leave this on; if there's a source file that it takes a long time to analyze, then I turn it off, but only then.</p>
</li>
</ul>