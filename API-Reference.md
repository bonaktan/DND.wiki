<!-- Generated from Javadoc. -->

Generated from the project's Java API.

- [org.AngelosAura.app.GameTuning.Setting](#api-7e780d9b855adc059ce6)
- [org.AngelosAura.app.GameTuning](#api-085a87ecf3e853ec1606)
- [org.AngelosAura.app.Main](#api-5148be86481998baed78)
- [org.AngelosAura.app.game.GameSession](#api-cb28fc8081939cd14ab6)
- [org.AngelosAura.app.game.Inventory](#api-ae9bd7b1435246973e01)
- [org.AngelosAura.app.game.Item](#api-5fd7ebbf011a74086468)
- [org.AngelosAura.app.game.Mob](#api-dbc2524067db8988bfb1)
- [org.AngelosAura.app.game.mob.Player](#api-3dc3a4d7766f5c396958)
- [org.AngelosAura.app.presentation.map.MapRenderer](#api-c18e3b50f19d2d695b23)
- [org.AngelosAura.app.presentation.world.WorldCamera](#api-88b53cbaf80dd5d20d08)
- [org.AngelosAura.app.presentation.world.WorldRenderer](#api-f149d1bbe2449e20d127)
- [org.AngelosAura.app.runtime.DesktopWindow](#api-12c4db300de3529aeec7)
- [org.AngelosAura.app.runtime.GameApplication](#api-c4787b8cd1f41ead7663)

<a name="api-7e780d9b855adc059ce6"></a>

## org.AngelosAura.app.GameTuning.Setting

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html" title="class or interface in java.lang" class="external-link">java.lang.Enum</a>&lt;<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&gt;
<div class="inheritance">org.AngelosAura.app.GameTuning.Setting</div>
</div>
</div>
<a name="api-236b7e70bddf06401c6f"></a><section class="class-description">
<dl class="notes">
<dt>All Implemented Interfaces:</dt>
<dd><code><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/io/Serializable.html" title="class or interface in java.io" class="external-link">Serializable</a>, <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Comparable.html" title="class or interface in java.lang" class="external-link">Comparable</a>&lt;<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&gt;, <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/constant/Constable.html" title="class or interface in java.lang.constant" class="external-link">Constable</a></code></dd>
</dl>
<dl class="notes">
<dt>Enclosing class:</dt>
<dd><code><a href="#api-085a87ecf3e853ec1606" title="class in org.AngelosAura.app">GameTuning</a></code></dd>
</dl>
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public static enum </span><span class="element-name type-name-label">GameTuning.Setting</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Enum.html" title="class or interface in java.lang" class="external-link">Enum</a>&lt;<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&gt;</span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ============ ENUM CONSTANT DETAIL =========== -->
<li>
<a name="api-bf51600337ffc98392a8"></a><section class="constant-details">
<h2>Enum Constant Details</h2>
<ul class="member-list">
<li>
<a name="api-d0cc7b2cc4c01e2ccad6"></a><section class="detail">
<h3>PLAYER_SPEED</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">PLAYER_SPEED</span></div>
</div>
</section>
</li>
<li>
<a name="api-ad16c4ba4c5abfc1c2f8"></a><section class="detail">
<h3>PLAYER_ACCELERATION</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">PLAYER_ACCELERATION</span></div>
</div>
</section>
</li>
<li>
<a name="api-7be0090ff3a949214834"></a><section class="detail">
<h3>PLAYER_DECELERATION</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">PLAYER_DECELERATION</span></div>
</div>
</section>
</li>
<li>
<a name="api-9a39f3ab90c94f832729"></a><section class="detail">
<h3>CAMERA_FOLLOW_MILLIS</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_FOLLOW_MILLIS</span></div>
</div>
</section>
</li>
<li>
<a name="api-745282c493d7a8a657ad"></a><section class="detail">
<h3>CAMERA_EASING_POWER</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_EASING_POWER</span></div>
</div>
</section>
</li>
<li>
<a name="api-93fac28ffeb93f0e57d2"></a><section class="detail">
<h3>CAMERA_DEADZONE_PERCENT</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_DEADZONE_PERCENT</span></div>
</div>
</section>
</li>
<li>
<a name="api-2c5931de4e954f80fba9"></a><section class="detail">
<h3>CAMERA_PADDING_PERCENT</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_PADDING_PERCENT</span></div>
</div>
</section>
</li>
<li>
<a name="api-1474b1e382239cebd02d"></a><section class="detail">
<h3>CAMERA_PIXEL_SNAP</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_PIXEL_SNAP</span></div>
</div>
</section>
</li>
<li>
<a name="api-b57d44004a0e8bdc36b3"></a><section class="detail">
<h3>CAMERA_VIEW_COLUMNS</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_VIEW_COLUMNS</span></div>
</div>
</section>
</li>
<li>
<a name="api-3c0539c61fb1ff514bd7"></a><section class="detail">
<h3>CAMERA_VIEW_ROWS</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">CAMERA_VIEW_ROWS</span></div>
</div>
</section>
</li>
<li>
<a name="api-7ac25f0ff1040e953ac9"></a><section class="detail">
<h3>RENDER_FPS</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">RENDER_FPS</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-bfd207e6651e7aa9b912"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-2cbe7ca67d752ae8d524"></a><section class="detail">
<h3>values</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>[]</span>&nbsp;<span class="element-name">values</span>()</div>
<div class="block">Returns an array containing the constants of this enum class, in
the order they are declared.</div>
<dl class="notes">
<dt>Returns:</dt>
<dd>an array containing the constants of this enum class, in the order they are declared</dd>
</dl>
</div>
</section>
</li>
<li>
<a name="api-096bee511fabe046a1b9"></a><section class="detail">
<h3>valueOf</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static</span>&nbsp;<span class="return-type"><a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a></span>&nbsp;<span class="element-name">valueOf</span><wbr><span class="parameters">(<a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" title="class or interface in java.lang" class="external-link">String</a>&nbsp;name)</span></div>
<div class="block">Returns the enum constant of this class with the specified name.
The string must match <i>exactly</i> an identifier used to declare an
enum constant in this class.  (Extraneous whitespace characters are 
not permitted.)</div>
<dl class="notes">
<dt>Parameters:</dt>
<dd><code>name</code> - the name of the enum constant to be returned.</dd>
<dt>Returns:</dt>
<dd>the enum constant with the specified name</dd>
<dt>Throws:</dt>
<dd><code><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/IllegalArgumentException.html" title="class or interface in java.lang" class="external-link">IllegalArgumentException</a></code> - if this enum class has no constant with the specified name</dd>
<dd><code><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/NullPointerException.html" title="class or interface in java.lang" class="external-link">NullPointerException</a></code> - if the argument is null</dd>
</dl>
</div>
</section>
</li>
<li>
<a name="api-2374937f449b8a5c8dd3"></a><section class="detail">
<h3>label</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/String.html" title="class or interface in java.lang" class="external-link">String</a></span>&nbsp;<span class="element-name">label</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-05a5f64b67214d5028a8"></a><section class="detail">
<h3>defaultValue</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">defaultValue</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-085a87ecf3e853ec1606"></a>

## org.AngelosAura.app.GameTuning

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.GameTuning</div>
</div>
<a name="api-c580d12bf26d6461c59a"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">GameTuning</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ============ FIELD DETAIL =========== -->
<li>
<a name="api-875e96fd7b4d7fbcf03b"></a><section class="field-details">
<h2>Field Details</h2>
<ul class="member-list">
<li>
<a name="api-daf96007cea0b9074a01"></a><section class="detail">
<h3>SETTINGS</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static final</span>&nbsp;<span class="return-type"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" title="class or interface in java.util" class="external-link">List</a>&lt;<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&gt;</span>&nbsp;<span class="element-name">SETTINGS</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-496e787f9c4f34fcb684"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-5b2bd7796ffa54cb1933"></a><section class="detail">
<h3>GameTuning</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">GameTuning</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-eddfc438ae8638057c5c"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-62318088bc82615f619b"></a><section class="detail">
<h3>get</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">get</span><wbr><span class="parameters">(<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&nbsp;setting)</span></div>
</div>
</section>
</li>
<li>
<a name="api-fcdd2ccbe36f0188129e"></a><section class="detail">
<h3>adjust</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">adjust</span><wbr><span class="parameters">(<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&nbsp;setting,
 int&nbsp;direction)</span></div>
</div>
</section>
</li>
<li>
<a name="api-294ac977bf239feb2cd6"></a><section class="detail">
<h3>reset</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">reset</span><wbr><span class="parameters">(<a href="#api-7e780d9b855adc059ce6" title="enum class in org.AngelosAura.app">GameTuning.Setting</a>&nbsp;setting)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-5148be86481998baed78"></a>

## org.AngelosAura.app.Main

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.Main</div>
</div>
<a name="api-b4e7a1cfa94c0ff0ea02"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">Main</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-ae0f7e78bc016eeeb2ce"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-63d1636be61f6f78709a"></a><section class="detail">
<h3>Main</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">Main</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-efb7fafcde97fbd511f5"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-af4a73a77f1832cc3f35"></a><section class="detail">
<h3>main</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public static</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">main</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-cb28fc8081939cd14ab6"></a>

## org.AngelosAura.app.game.GameSession

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.game.GameSession</div>
</div>
<a name="api-edccb8de9fe25b46991b"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">GameSession</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-4483961f66c9e373bdc4"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-9cb76a502d0f3beb1c08"></a><section class="detail">
<h3>GameSession</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">GameSession</span><wbr><span class="parameters">(int&nbsp;columns,
 int&nbsp;rows)</span></div>
</div>
</section>
</li>
<li>
<a name="api-16f37ba7426a313b268b"></a><section class="detail">
<h3>GameSession</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">GameSession</span><wbr><span class="parameters">(int&nbsp;columns,
 int&nbsp;rows,
 <a href="#api-085a87ecf3e853ec1606" title="class in org.AngelosAura.app">GameTuning</a>&nbsp;tuning)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-ae4aee711685158faa2b"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-06552e32f01c1f16b1d3"></a><section class="detail">
<h3>player</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type"><a href="#api-dbc2524067db8988bfb1" title="class in org.AngelosAura.app.game">Mob</a></span>&nbsp;<span class="element-name">player</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-59a63b4094df252f3b6b"></a><section class="detail">
<h3>mobs</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" title="class or interface in java.util" class="external-link">List</a>&lt;<a href="#api-dbc2524067db8988bfb1" title="class in org.AngelosAura.app.game">Mob</a>&gt;</span>&nbsp;<span class="element-name">mobs</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-e7eec4045977ccc68dd0"></a><section class="detail">
<h3>update</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">update</span><wbr><span class="parameters">(int&nbsp;dx,
 int&nbsp;dy,
 float&nbsp;seconds)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-ae9bd7b1435246973e01"></a>

## org.AngelosAura.app.game.Inventory

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.game.Inventory</div>
</div>
<a name="api-449120a59462e3f38c11"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public class </span><span class="element-name type-name-label">Inventory</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-2dabfe09335c9d887647"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-94baa5cf7d7ecca0298f"></a><section class="detail">
<h3>Inventory</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">Inventory</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-5e7912c54ee5329874ab"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-c2c532d0e7efd580bd38"></a><section class="detail">
<h3>addItem</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">addItem</span><wbr><span class="parameters">(<a href="#api-5fd7ebbf011a74086468" title="class in org.AngelosAura.app.game">Item</a>&nbsp;item)</span></div>
</div>
</section>
</li>
<li>
<a name="api-dd60c315ac7e8b9fee2b"></a><section class="detail">
<h3>equipItem</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">equipItem</span><wbr><span class="parameters">(int&nbsp;index)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-5fd7ebbf011a74086468"></a>

## org.AngelosAura.app.game.Item

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.game.Item</div>
</div>
<a name="api-b674ddd57c5a4506e790"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public abstract class </span><span class="element-name type-name-label">Item</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-e55a872f46af1583cac8"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-969e725784ecec77b059"></a><section class="detail">
<h3>Item</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">Item</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-0424f12094e28e7a87f9"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-cc869b75195c155a16bf"></a><section class="detail">
<h3>applyEffects</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public abstract</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">applyEffects</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-dbc2524067db8988bfb1"></a>

## org.AngelosAura.app.game.Mob

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.game.Mob</div>
</div>
<a name="api-8dcbbf74c031023901c9"></a><section class="class-description">
<dl class="notes">
<dt>Direct Known Subclasses:</dt>
<dd><code><a href="#api-3dc3a4d7766f5c396958" title="class in org.AngelosAura.app.game.mob">Player</a></code></dd>
</dl>
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public abstract class </span><span class="element-name type-name-label">Mob</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-f7396f06947a9e722c0d"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-692c1850d3411e130e4e"></a><section class="detail">
<h3>Mob</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">protected</span>&nbsp;<span class="element-name">Mob</span><wbr><span class="parameters">(float&nbsp;x,
 float&nbsp;y)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-3a64fee54fa38773757c"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-e2c6a36bf9d1c9ff3ccb"></a><section class="detail">
<h3>x</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public final</span>&nbsp;<span class="return-type">float</span>&nbsp;<span class="element-name">x</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-a3db75b28973a2d092d5"></a><section class="detail">
<h3>y</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public final</span>&nbsp;<span class="return-type">float</span>&nbsp;<span class="element-name">y</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-f8faf20c20384e3efd7e"></a><section class="detail">
<h3>moveTo</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">protected final</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">moveTo</span><wbr><span class="parameters">(float&nbsp;x,
 float&nbsp;y)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-3dc3a4d7766f5c396958"></a>

## org.AngelosAura.app.game.mob.Player

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance"><a href="#api-dbc2524067db8988bfb1" title="class in org.AngelosAura.app.game">org.AngelosAura.app.game.Mob</a>
<div class="inheritance">org.AngelosAura.app.game.mob.Player</div>
</div>
</div>
<a name="api-d48f921d8c4ffa226625"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">Player</span>
<span class="extends-implements">extends <a href="#api-dbc2524067db8988bfb1" title="class in org.AngelosAura.app.game">Mob</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-5f9fae40e94ef07c247e"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-5c418e356178520e7b09"></a><section class="detail">
<h3>Player</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">Player</span><wbr><span class="parameters">(float&nbsp;x,
 float&nbsp;y)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-8e03b682bb4a3581fee4"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-a7025d40bc7aa371070c"></a><section class="detail">
<h3>move</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">move</span><wbr><span class="parameters">(int&nbsp;dx,
 int&nbsp;dy,
 float&nbsp;seconds,
 int&nbsp;columns,
 int&nbsp;rows,
 <a href="#api-085a87ecf3e853ec1606" title="class in org.AngelosAura.app">GameTuning</a>&nbsp;tuning)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-c18e3b50f19d2d695b23"></a>

## org.AngelosAura.app.presentation.map.MapRenderer

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.presentation.map.MapRenderer</div>
</div>
<a name="api-9b01ea93e79763b7215d"></a><section class="class-description">
<dl class="notes">
<dt>All Implemented Interfaces:</dt>
<dd><code>com.badlogic.gdx.utils.Disposable</code></dd>
</dl>
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">MapRenderer</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a>
implements com.badlogic.gdx.utils.Disposable</span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-1e7dad1a7823d2d1cd44"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-a16745044227b947a2bc"></a><section class="detail">
<h3>MapRenderer</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">MapRenderer</span><wbr><span class="parameters">(<a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html" title="class or interface in java.nio.file" class="external-link">Path</a>&nbsp;mapPath)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-26d0007798bbb715fb18"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-bafaf04eac6caad0b4b2"></a><section class="detail">
<h3>columns</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">columns</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-41d9520d8bc2a8bd2f88"></a><section class="detail">
<h3>rows</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">rows</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-8d770c97916bb200f623"></a><section class="detail">
<h3>tileSize</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">tileSize</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-ffe80fb07d70b9e372ea"></a><section class="detail">
<h3>render</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">render</span><wbr><span class="parameters">(com.badlogic.gdx.graphics.OrthographicCamera&nbsp;camera)</span></div>
</div>
</section>
</li>
<li>
<a name="api-e7bc91fc7eb6473faf5e"></a><section class="detail">
<h3>batch</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">com.badlogic.gdx.graphics.g2d.Batch</span>&nbsp;<span class="element-name">batch</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-a12f7ff03920edef2a4d"></a><section class="detail">
<h3>dispose</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">dispose</span>()</div>
<dl class="notes">
<dt>Specified by:</dt>
<dd><code>dispose</code>&nbsp;in interface&nbsp;<code>com.badlogic.gdx.utils.Disposable</code></dd>
</dl>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-88b53cbaf80dd5d20d08"></a>

## org.AngelosAura.app.presentation.world.WorldCamera

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.presentation.world.WorldCamera</div>
</div>
<a name="api-620f2da59a08598eb1b2"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">WorldCamera</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-9839750f84bae02914b4"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-aa670b812c7776af22c4"></a><section class="detail">
<h3>WorldCamera</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">WorldCamera</span><wbr><span class="parameters">(float&nbsp;targetX,
 float&nbsp;targetY,
 int&nbsp;mapColumns,
 int&nbsp;mapRows)</span></div>
</div>
</section>
</li>
<li>
<a name="api-cace219a2da86bf59866"></a><section class="detail">
<h3>WorldCamera</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">WorldCamera</span><wbr><span class="parameters">(float&nbsp;targetX,
 float&nbsp;targetY,
 int&nbsp;mapColumns,
 int&nbsp;mapRows,
 <a href="#api-085a87ecf3e853ec1606" title="class in org.AngelosAura.app">GameTuning</a>&nbsp;tuning)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-516cb3ed0b0b7be0843b"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-4b9c3b68b1882d771dd7"></a><section class="detail">
<h3>resize</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">resize</span><wbr><span class="parameters">(int&nbsp;width,
 int&nbsp;height)</span></div>
</div>
</section>
</li>
<li>
<a name="api-5967f72588a1874db997"></a><section class="detail">
<h3>x</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">float</span>&nbsp;<span class="element-name">x</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-28d168ada87baf95dd69"></a><section class="detail">
<h3>y</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">float</span>&nbsp;<span class="element-name">y</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-62fa44e24791e5f19850"></a><section class="detail">
<h3>viewColumns</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">float</span>&nbsp;<span class="element-name">viewColumns</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-7ac48393cb8e58f31c55"></a><section class="detail">
<h3>viewRows</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">float</span>&nbsp;<span class="element-name">viewRows</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-f1375e01ceaa1aacf707"></a><section class="detail">
<h3>follow</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">follow</span><wbr><span class="parameters">(float&nbsp;targetX,
 float&nbsp;targetY,
 float&nbsp;seconds)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-f149d1bbe2449e20d127"></a>

## org.AngelosAura.app.presentation.world.WorldRenderer

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.presentation.world.WorldRenderer</div>
</div>
<a name="api-ecbf9e31110bad6755d3"></a><section class="class-description">
<dl class="notes">
<dt>All Implemented Interfaces:</dt>
<dd><code>com.badlogic.gdx.utils.Disposable</code></dd>
</dl>
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">WorldRenderer</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a>
implements com.badlogic.gdx.utils.Disposable</span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-115c9c49414ad89d2e56"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-f6bbb7131e6da4a4c316"></a><section class="detail">
<h3>WorldRenderer</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">WorldRenderer</span><wbr><span class="parameters">(<a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html" title="class or interface in java.nio.file" class="external-link">Path</a>&nbsp;mapPath,
 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/Path.html" title="class or interface in java.nio.file" class="external-link">Path</a>&nbsp;playerTexturePath)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-b4d979e041974030eade"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-006f4d716f2d9bd89c13"></a><section class="detail">
<h3>columns</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">columns</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-5f95bceea3b203a2beb4"></a><section class="detail">
<h3>rows</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">int</span>&nbsp;<span class="element-name">rows</span>()</div>
</div>
</section>
</li>
<li>
<a name="api-baa56513b3110fe91c3e"></a><section class="detail">
<h3>render</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">render</span><wbr><span class="parameters">(<a href="#api-88b53cbaf80dd5d20d08" title="class in org.AngelosAura.app.presentation.world">WorldCamera</a>&nbsp;camera,
 <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/List.html" title="class or interface in java.util" class="external-link">List</a>&lt;<a href="#api-dbc2524067db8988bfb1" title="class in org.AngelosAura.app.game">Mob</a>&gt;&nbsp;mobs)</span></div>
</div>
</section>
</li>
<li>
<a name="api-4f48ac4e3cbae2592b2e"></a><section class="detail">
<h3>dispose</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">dispose</span>()</div>
<dl class="notes">
<dt>Specified by:</dt>
<dd><code>dispose</code>&nbsp;in interface&nbsp;<code>com.badlogic.gdx.utils.Disposable</code></dd>
</dl>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-12c4db300de3529aeec7"></a>

## org.AngelosAura.app.runtime.DesktopWindow

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">org.AngelosAura.app.runtime.DesktopWindow</div>
</div>
<a name="api-f606909e595df0269a33"></a><section class="class-description">
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">DesktopWindow</span>
<span class="extends-implements">extends <a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">Object</a></span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-54854441dc8a1df500d2"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-4210c46682b1a93de8e3"></a><section class="detail">
<h3>DesktopWindow</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">DesktopWindow</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-d223a4cd373855ddb083"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-66800f3c381e4f8ebcde"></a><section class="detail">
<h3>open</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">open</span><wbr><span class="parameters">(com.badlogic.gdx.ApplicationListener&nbsp;listener)</span></div>
</div>
</section>
</li>
<li>
<a name="api-96c762d5171d47bb4202"></a><section class="detail">
<h3>installFullscreenShortcut</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">installFullscreenShortcut</span>()</div>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>

<a name="api-c4787b8cd1f41ead7663"></a>

## org.AngelosAura.app.runtime.GameApplication

<div>
<!-- ======== START OF CLASS DATA ======== -->
<div class="header">

</div>
<div class="inheritance" title="Inheritance Tree"><a href="https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html" title="class or interface in java.lang" class="external-link">java.lang.Object</a>
<div class="inheritance">com.badlogic.gdx.ApplicationAdapter
<div class="inheritance">org.AngelosAura.app.runtime.GameApplication</div>
</div>
</div>
<a name="api-5d4a50b0d97b99835131"></a><section class="class-description">
<dl class="notes">
<dt>All Implemented Interfaces:</dt>
<dd><code>com.badlogic.gdx.ApplicationListener</code></dd>
</dl>
<hr>
<div class="horizontal-scroll">
<div class="type-signature"><span class="modifiers">public final class </span><span class="element-name type-name-label">GameApplication</span>
<span class="extends-implements">extends com.badlogic.gdx.ApplicationAdapter</span></div>
</div>
</section>
<section class="details">
<ul class="details-list">
<!-- ========= CONSTRUCTOR DETAIL ======== -->
<li>
<a name="api-51f65f57a9de0b2c7df6"></a><section class="constructor-details">
<h2>Constructor Details</h2>
<ul class="member-list">
<li>
<a name="api-306b3006e54148f9729e"></a><section class="detail">
<h3>GameApplication</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="element-name">GameApplication</span><wbr><span class="parameters">(<a href="#api-12c4db300de3529aeec7" title="class in org.AngelosAura.app.runtime">DesktopWindow</a>&nbsp;desktopWindow)</span></div>
</div>
</section>
</li>
</ul>
</section>
</li>
<!-- ============ METHOD DETAIL ========== -->
<li>
<a name="api-bcc3ac180d2789d244d3"></a><section class="method-details">
<h2>Method Details</h2>
<ul class="member-list">
<li>
<a name="api-4ba6e0b8db801cefcdd9"></a><section class="detail">
<h3>create</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">create</span>()</div>
<dl class="notes">
<dt>Specified by:</dt>
<dd><code>create</code>&nbsp;in interface&nbsp;<code>com.badlogic.gdx.ApplicationListener</code></dd>
<dt>Overrides:</dt>
<dd><code>create</code>&nbsp;in class&nbsp;<code>com.badlogic.gdx.ApplicationAdapter</code></dd>
</dl>
</div>
</section>
</li>
<li>
<a name="api-09eba132d56647839a88"></a><section class="detail">
<h3>resize</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">resize</span><wbr><span class="parameters">(int&nbsp;width,
 int&nbsp;height)</span></div>
<dl class="notes">
<dt>Specified by:</dt>
<dd><code>resize</code>&nbsp;in interface&nbsp;<code>com.badlogic.gdx.ApplicationListener</code></dd>
<dt>Overrides:</dt>
<dd><code>resize</code>&nbsp;in class&nbsp;<code>com.badlogic.gdx.ApplicationAdapter</code></dd>
</dl>
</div>
</section>
</li>
<li>
<a name="api-86a86aba9671469842b4"></a><section class="detail">
<h3>render</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">render</span>()</div>
<dl class="notes">
<dt>Specified by:</dt>
<dd><code>render</code>&nbsp;in interface&nbsp;<code>com.badlogic.gdx.ApplicationListener</code></dd>
<dt>Overrides:</dt>
<dd><code>render</code>&nbsp;in class&nbsp;<code>com.badlogic.gdx.ApplicationAdapter</code></dd>
</dl>
</div>
</section>
</li>
<li>
<a name="api-06d2fcaae79503590535"></a><section class="detail">
<h3>dispose</h3>
<div class="horizontal-scroll">
<div class="member-signature"><span class="modifiers">public</span>&nbsp;<span class="return-type">void</span>&nbsp;<span class="element-name">dispose</span>()</div>
<dl class="notes">
<dt>Specified by:</dt>
<dd><code>dispose</code>&nbsp;in interface&nbsp;<code>com.badlogic.gdx.ApplicationListener</code></dd>
<dt>Overrides:</dt>
<dd><code>dispose</code>&nbsp;in class&nbsp;<code>com.badlogic.gdx.ApplicationAdapter</code></dd>
</dl>
</div>
</section>
</li>
</ul>
</section>
</li>
</ul>
</section>
<!-- ========= END OF CLASS DATA ========= -->
</div>
