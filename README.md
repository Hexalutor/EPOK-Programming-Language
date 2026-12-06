<h1>EPOK</h1>

<p>
EPOK is general-purpose programming language built entirely from scratch.
</p>

<p>
Originally created as an exploration of simplicity and arbitrary-precision mathematics, EPOK has evolved into a complete native language platform featuring a custom lexer, parser, type checker, SSA-based compilation pipeline, native backend, runtime-loadable modules, package management system, and standalone distribution toolchain.
</p>

<p>
Unlike previous generations of the project, EPOK 3.0 WS no longer relies on virtual machine execution as its primary runtime model. Programs are compiled through the native backend and executed directly as native Windows applications.
</p>

<p>
The language is designed to remain simple, readable, and educational while providing features typically found only in significantly larger language ecosystems.
</p>

<h2>Current Capabilities</h2>

<ul>
    <li>Variables and constants</li>
    <li>Functions and recursion</li>
    <li>Nested functions</li>
    <li>Static type checking</li>
    <li>Structs</li>
    <li>Enums</li>
    <li>Traits / Interfaces</li>
    <li>Generics</li>
    <li>Closures</li>
    <li>Lambdas</li>
    <li>Pattern matching</li>
    <li>Type inference</li>
    <li>Default immutability</li>
    <li>References</li>
    <li>Managed pointers</li>
    <li>Import / Export system</li>
    <li>Native runtime-loadable module system</li>
    <li>EPKI interface metadata</li>
    <li>Arrays</li>
    <li>Matrices</li>
    <li>Collections</li>
    <li>Stream I/O</li>
    <li>Option / Result error handling</li>
    <li>BigInt arbitrary-precision integers</li>
    <li>BigFloat arbitrary-precision floating-point numbers</li>
    <li>BigComplex arbitrary-precision complex numbers</li>
    <li>Built-in mathematical library</li>
    <li>Built-in string manipulation library</li>
    <li>Compound assignment operators</li>
    <li>Bitwise operations</li>
    <li>Python Bridge (optional)</li>
    <li>Native concurrency primitives</li>
    <li>Native executable generation</li>
    <li>Native DLL module generation</li>
    <li>Runtime module loading</li>
</ul>

<h2>Native Module System</h2>

<p>
EPOK modules are first-class deployable units. A single source file may define multiple independently compiled native modules, each producing its own binary artifact and typed EPKI interface metadata.
</p>

<p>
Modules may be loaded dynamically at runtime while preserving compile-time type checking of exported interfaces.
</p>

<h2>Supported Types</h2>

<pre>
bool
char
int
float
string
bigint
bigfloat
complex
bigcomplex
</pre>

<h2>Collections</h2>

<pre>
array&lt;T&gt;
matrix&lt;T&gt;

List&lt;T&gt;
HashMap&lt;K,V&gt;
HashSet&lt;T&gt;
Queue&lt;T&gt;
Stack&lt;T&gt;
Deque&lt;T&gt;
</pre>

<h2>Arithmetic Operators</h2>

<pre>
+
-
*
/
%
**
</pre>

<h2>Built-in Mathematical Functions</h2>

<pre>
sin
cos
tan
arcsin
arccos
arctan
sqrt
qbrt
pow
ln
log
fact
mean
median
variance
</pre>

<h2>Built-in String Functions</h2>

<pre>
strlen
strcat
substr
</pre>

<h2>Mathematical Constants</h2>

<pre>
pi
e
phi
</pre>

<h2>Example</h2>

<pre><code class="language-epok">
epok main {

    const LIMIT = 5

    int counter = 0

    while counter &lt; LIMIT:

        print counter

        counter += 1

    end
}
</code></pre>

<h2>Usage</h2>

<p>Run a source file:</p>

<pre><code>
epok.exe run program.epk
</code></pre>

<p>Compile a source file:</p>

<pre><code>
epok.exe compile program.epk
</code></pre>

<p>Display version information:</p>

<pre><code>
epok.exe --version
</code></pre>

<h2>Stability</h2>

<p>
EPOK includes thousands of automated tests covering language semantics, type checking, arbitrary-precision arithmetic, generics, traits, collections, modules, concurrency, networking, filesystem operations, package management, native code generation, and runtime behavior.
</p>

<p>
The project also includes differential validation infrastructure used to compare expected language behavior against compiled native execution.
</p>

<p>
Although EPOK 3.0 WS is the most stable EPOK release to date, the language remains under active development.
</p>

<h2>Current Release</h2>

<p><strong>Public Version:</strong></p>

<pre>
EPOK 3.0 WS
</pre>

<p><strong>Release Date:</strong></p>

<pre>
December 2026
</pre>

<p><strong>Internal Version:</strong></p>

<pre>
3.0.0
</pre>

<h2>Project Direction</h2>

<p>
With the completion of the native backend, standalone distribution, native module system, and self-contained toolchain, the next major goal of the project is the gradual migration of the compiler implementation from Python to Rust.
</p>

<p>
Future development will focus on compiler performance, native toolchain ownership, computational geometry, arbitrary-precision numerical computing, CUDA integration, high-performance rendering technologies, and advanced native tooling built around the EPOK ecosystem.
</p>

<h2>Platform Disclaimer</h2>

<p>
EPOK 3.0 WS currently supports <strong>Windows x64 only</strong>.
</p>

<p>
The compiler, native runtime, standalone distribution, bundled toolchain, generated executables, and generated modules are currently designed, developed, and tested exclusively for the Windows x64 platform.
</p>

<h2>License</h2>

<p>
GNU GPL v3.0
</p>
