<html>
<body>
<!--StartFragment--><h1 data-start="159" data-end="192" data-section-id="16ethnc" class="PDq2pG_selectionAnchorContainer">AI Social Studio — Project Wiki<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h1>
<h2 data-start="194" data-end="208" data-section-id="v7scl5">1. Overview</h2>
<p data-start="210" data-end="393"><strong data-start="210" data-end="230">AI Social Studio</strong> is an AI-powered social media content creation platform designed to help users generate, refine, and manage social media content from a single creative workspace.</p>
<p data-start="395" data-end="420">The application combines:</p>
<ul data-start="422" data-end="567">
<li data-start="422" data-end="445" data-section-id="rlhrvs">
AI caption generation
</li>
<li data-start="446" data-end="468" data-section-id="sqzzu1">
AI poster generation
</li>
<li data-start="469" data-end="497" data-section-id="1g0jg6z">
Unified content generation
</li>
<li data-start="498" data-end="525" data-section-id="8bmu6u">
Brand identity management
</li>
<li data-start="526" data-end="548" data-section-id="tfie7u">
Content organization
</li>
<li data-start="549" data-end="567" data-section-id="141wofl">
User preferences
</li>
</ul>
<p data-start="569" data-end="732">The platform uses a <strong data-start="589" data-end="635">React + TypeScript + Tailwind CSS frontend</strong> and a <strong data-start="642" data-end="661">FastAPI backend</strong>, with AI generation powered by <strong data-start="693" data-end="710">Google Gemini</strong> and <strong data-start="715" data-end="731">Hugging Face</strong>.</p>
<hr data-start="734" data-end="737">
<h1 data-start="739" data-end="758" data-section-id="911qtx">2. Product Vision</h1>
<h3 data-start="760" data-end="771" data-section-id="1fzviqy">Mission</h3>
<blockquote data-start="773" data-end="874">
<p data-start="775" data-end="874">Make high-quality social media content creation fast, accessible, and visually engaging through AI.</p>
</blockquote>
<p data-start="876" data-end="1014">Instead of forcing users to work across multiple tools, AI Social Studio provides a unified creative environment where a user can go from:</p>
<p data-start="1016" data-end="1059"><strong data-start="1016" data-end="1059">Idea → Caption → Poster → Final Content</strong></p>
<p data-start="1061" data-end="1093">without leaving the application.</p>
<hr data-start="1095" data-end="1098">
<h1 data-start="1100" data-end="1118" data-section-id="1q73cmf">3. Core Features</h1>
<h2 data-start="1120" data-end="1135" data-section-id="gmvzm9">Landing Page</h2>
<p data-start="1137" data-end="1230">The landing page introduces AI Social Studio and directs users toward the creative workspace.</p>
<h3 data-start="1232" data-end="1241" data-section-id="6tw9f4">Goals</h3>
<ul data-start="1243" data-end="1365">
<li data-start="1243" data-end="1264" data-section-id="ib4xml">
Explain the product
</li>
<li data-start="1265" data-end="1294" data-section-id="1urznlq">
Demonstrate AI capabilities
</li>
<li data-start="1295" data-end="1323" data-section-id="1asfgnd">
Provide clear entry points
</li>
<li data-start="1324" data-end="1365" data-section-id="1wldwr7">
Establish the product's visual identity
</li>
</ul>
<hr data-start="1367" data-end="1370">
<h2 data-start="1372" data-end="1395" data-section-id="1b6i6o">AI Caption Generator</h2>
<p data-start="1397" data-end="1438">Generates social media captions using AI.</p>
<h3 data-start="1440" data-end="1450" data-section-id="nbnrr7">Inputs</h3>
<p data-start="1452" data-end="1488">Depending on the supported workflow:</p>
<ul data-start="1490" data-end="1563">
<li data-start="1490" data-end="1507" data-section-id="1ga8kmc">
Keywords / idea
</li>
<li data-start="1508" data-end="1518" data-section-id="1xkc707">
Platform
</li>
<li data-start="1519" data-end="1525" data-section-id="1j4cna0">
Tone
</li>
<li data-start="1526" data-end="1547" data-section-id="12e79z4">
Hashtag preferences
</li>
<li data-start="1548" data-end="1563" data-section-id="ycv13q">
Content style
</li>
</ul>
<h3 data-start="1565" data-end="1588" data-section-id="104hkqs">Supported platforms</h3>
<ul data-start="1590" data-end="1627">
<li data-start="1590" data-end="1601" data-section-id="b7govk">
Instagram
</li>
<li data-start="1602" data-end="1612" data-section-id="1g8uz8u">
LinkedIn
</li>
<li data-start="1613" data-end="1623" data-section-id="6htwxs">
Facebook
</li>
<li data-start="1624" data-end="1627" data-section-id="37435c">
X
</li>
</ul>
<h3 data-start="1629" data-end="1639" data-section-id="ho23qx">Output</h3>
<ul data-start="1641" data-end="1692">
<li data-start="1641" data-end="1650" data-section-id="7hpp46">
Caption
</li>
<li data-start="1651" data-end="1661" data-section-id="1s65r6j">
Hashtags
</li>
<li data-start="1662" data-end="1692" data-section-id="hzgaul">
Platform-specific formatting
</li>
</ul>
<h3 data-start="1694" data-end="1705" data-section-id="12vpxhn">Actions</h3>
<ul data-start="1707" data-end="1757">
<li data-start="1707" data-end="1713" data-section-id="1j416p9">
Copy
</li>
<li data-start="1714" data-end="1724" data-section-id="1l4iuu4">
Download
</li>
<li data-start="1725" data-end="1737" data-section-id="e6lfzo">
Regenerate
</li>
<li data-start="1738" data-end="1757" data-section-id="jkhs4m">
Change tone/style
</li>
</ul>
<hr data-start="1759" data-end="1762">
<h1 data-start="1764" data-end="1788" data-section-id="zycqrs">4. AI Poster Generator</h1>
<p data-start="1790" data-end="1856">The Poster Generator creates visual social media content using AI.</p>
<h3 data-start="1858" data-end="1870" data-section-id="o1tr05">Workflow</h3>
<pre class="overflow-visible! px-0!" data-start="1872" data-end="2007"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:0:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">User Input</div><div class="cm-line">    ↓</div><div class="cm-line">Prompt / Caption</div><div class="cm-line">    ↓</div><div class="cm-line">FastAPI</div><div class="cm-line">    ↓</div><div class="cm-line">Hugging Face</div><div class="cm-line">    ↓</div><div class="cm-line">Generated Image</div><div class="cm-line">    ↓</div><div class="cm-line">React Preview</div><div class="cm-line">    ↓</div><div class="cm-line">Download</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-start="2009" data-end="2036" data-section-id="tmpysj">Supported functionality</h3>
<ul data-start="2038" data-end="2127">
<li data-start="2038" data-end="2052" data-section-id="ej7oks">
Image upload
</li>
<li data-start="2053" data-end="2075" data-section-id="ko85bv">
Prompt/caption input
</li>
<li data-start="2076" data-end="2091" data-section-id="bojluu">
AI generation
</li>
<li data-start="2092" data-end="2101" data-section-id="ncsuki">
Preview
</li>
<li data-start="2102" data-end="2116" data-section-id="vt8xg9">
Regeneration
</li>
<li data-start="2117" data-end="2127" data-section-id="1l4iuu4">
Download
</li>
</ul>
<hr data-start="2129" data-end="2132">
<h1 data-start="2134" data-end="2156" data-section-id="ogxqih">5. Unified AI Studio</h1>
<p data-start="2158" data-end="2214">The Unified AI Studio is the primary creative workspace.</p>
<p data-start="2216" data-end="2288">It combines the application's generation capabilities into one workflow.</p>
<h3 data-start="2290" data-end="2301" data-section-id="1o7crt2">Concept</h3>
<pre class="overflow-visible! px-0!" data-start="2303" data-end="2653"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:1:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">             AI SOCIAL STUDIO</div><div class="cm-line"><br></div><div class="cm-line">                    │</div><div class="cm-line">                    ▼</div><div class="cm-line"><br></div><div class="cm-line">                 Your Idea</div><div class="cm-line"><br></div><div class="cm-line">                    │</div><div class="cm-line">          ┌─────────┼─────────┐</div><div class="cm-line">          ▼         ▼         ▼</div><div class="cm-line">       Caption    Poster     Both</div><div class="cm-line">          │         │         │</div><div class="cm-line">          └─────────┼─────────┘</div><div class="cm-line">                    ▼</div><div class="cm-line">               Final Content</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="2655" data-end="2774">The goal is to make the application feel like an <strong data-start="2704" data-end="2726">AI creative studio</strong>, rather than a collection of independent tools.</p>
<hr data-start="2776" data-end="2779">
<h1 data-start="2781" data-end="2795" data-section-id="hjt7gz">6. Brand Kit</h1>
<p data-start="2797" data-end="2873">The Brand Kit allows users to maintain their brand identity and preferences.</p>
<p data-start="2875" data-end="2936">Depending on the implemented functionality, this can include:</p>
<ul data-start="2938" data-end="2996">
<li data-start="2938" data-end="2950" data-section-id="wk6luc">
Brand name
</li>
<li data-start="2951" data-end="2957" data-section-id="1j3uj1f">
Logo
</li>
<li data-start="2958" data-end="2972" data-section-id="7aanq5">
Brand colors
</li>
<li data-start="2973" data-end="2979" data-section-id="1j4cna0">
Tone
</li>
<li data-start="2980" data-end="2985" data-section-id="1o4e66">
CTA
</li>
<li data-start="2986" data-end="2996" data-section-id="1s65r6j">
Hashtags
</li>
</ul>
<p data-start="2998" data-end="3082">Brand information can then be used throughout the creative workflow where supported.</p>
<h3 data-start="3084" data-end="3095" data-section-id="1o7crt2">Concept</h3>
<pre class="overflow-visible! px-0!" data-start="3097" data-end="3249"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:2:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">Brand Kit</div><div class="cm-line">   │</div><div class="cm-line">   ├── Identity</div><div class="cm-line">   ├── Visual Style</div><div class="cm-line">   ├── Tone</div><div class="cm-line">   └── Content Preferences</div><div class="cm-line">             │</div><div class="cm-line">             ▼</div><div class="cm-line">       AI Generation</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="3251" data-end="3254">
<h1 data-start="3256" data-end="3276" data-section-id="1xqbnyh">7. Content Library</h1>
<p data-start="3278" data-end="3349">The Content Library provides a centralized place for generated content.</p>
<p data-start="3351" data-end="3446">The interface is designed as a <strong data-start="3382" data-end="3408">creative asset library</strong>, rather than an administrative table.</p>
<p data-start="3448" data-end="3535">Supported operations include the functionality implemented in the application, such as:</p>
<ul data-start="3537" data-end="3611">
<li data-start="3537" data-end="3545" data-section-id="6cgkx2">
Search
</li>
<li data-start="3546" data-end="3557" data-section-id="12wv07c">
Filtering
</li>
<li data-start="3558" data-end="3569" data-section-id="nz6egf">
Favorites
</li>
<li data-start="3570" data-end="3579" data-section-id="ncsuki">
Preview
</li>
<li data-start="3580" data-end="3590" data-section-id="1l4iuu4">
Download
</li>
<li data-start="3591" data-end="3599" data-section-id="1udac5t">
Delete
</li>
<li data-start="3600" data-end="3611" data-section-id="14ijdvj">
Duplicate
</li>
</ul>
<hr data-start="3613" data-end="3616">
<h1 data-start="3618" data-end="3631" data-section-id="hsqmol">8. Settings</h1>
<p data-start="3633" data-end="3704">Settings provide a centralized location for supported user preferences.</p>
<p data-start="3706" data-end="3735">Potential categories include:</p>
<ul data-start="3737" data-end="3826">
<li data-start="3737" data-end="3749" data-section-id="eqp2xi">
Appearance
</li>
<li data-start="3750" data-end="3768" data-section-id="yiodjw">
Default platform
</li>
<li data-start="3769" data-end="3783" data-section-id="1p9gwmr">
Default tone
</li>
<li data-start="3784" data-end="3805" data-section-id="9d3xfy">
Caption preferences
</li>
<li data-start="3806" data-end="3826" data-section-id="or1hhg">
Export preferences
</li>
</ul>
<p data-start="3828" data-end="3952">Settings should remain intentionally lightweight and should only expose functionality actually supported by the application.</p>
<hr data-start="3954" data-end="3957">
<h1 data-start="3959" data-end="3983" data-section-id="1ymmddt">9. System Architecture</h1>
<pre class="overflow-visible! px-0!" data-start="3985" data-end="5105"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:3:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">┌─────────────────────────────────────────────┐</div><div class="cm-line">│              React Frontend                 │</div><div class="cm-line">│                                             │</div><div class="cm-line">│  Landing │ Caption │ Poster │ Studio        │</div><div class="cm-line">│  Brand Kit │ Library │ Settings             │</div><div class="cm-line">└──────────────────────┬──────────────────────┘</div><div class="cm-line">                       │</div><div class="cm-line">                       │ HTTP / REST</div><div class="cm-line">                       ▼</div><div class="cm-line">┌─────────────────────────────────────────────┐</div><div class="cm-line">│              FastAPI Backend                │</div><div class="cm-line">│                                             │</div><div class="cm-line">│  API Routes                                 │</div><div class="cm-line">│  Validation                                 │</div><div class="cm-line">│  AI Services                                │</div><div class="cm-line">│  Error Handling                             │</div><div class="cm-line">│  File Processing                            │</div><div class="cm-line">└───────────────┬─────────────────┬───────────┘</div><div class="cm-line">                │                 │</div><div class="cm-line">                ▼                 ▼</div><div class="cm-line">       ┌────────────────┐  ┌────────────────┐</div><div class="cm-line">       │  Google Gemini │  │  Hugging Face  │</div><div class="cm-line">       │                │  │                │</div><div class="cm-line">       │ Text / Caption │  │ Image / Poster │</div><div class="cm-line">       └────────────────┘  └────────────────┘</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="5107" data-end="5110">
<h1 data-start="5112" data-end="5134" data-section-id="1rztg2p">10. Technology Stack</h1>
<h2 data-start="5136" data-end="5147" data-section-id="1codn6z">Frontend</h2>
<div class="group TyagGW_tableContainer TyagGW_tableContainerWithTableOfContents"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Technology | Purpose
-- | --
React | UI framework
TypeScript | Type safety
Tailwind CSS | Styling
React Router | Application routing
Framer Motion | Animations
TanStack Query | Server state
Axios / API client | Backend communication
Lucide React | Icons

</div></div>
<hr data-start="5648" data-end="5651">
<h1 data-start="5653" data-end="5674" data-section-id="r1m245">11. AI Architecture</h1>
<h2 data-start="5676" data-end="5685" data-section-id="w9swec">Gemini</h2>
<p data-start="5687" data-end="5732">Gemini handles text-generation functionality.</p>
<pre class="overflow-visible! px-0!" data-start="5734" data-end="5810"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:4:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">React</div><div class="cm-line"> ↓</div><div class="cm-line">FastAPI</div><div class="cm-line"> ↓</div><div class="cm-line">Gemini</div><div class="cm-line"> ↓</div><div class="cm-line">Generated Text</div><div class="cm-line"> ↓</div><div class="cm-line">FastAPI</div><div class="cm-line"> ↓</div><div class="cm-line">React</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="5812" data-end="5859">The Gemini API key must remain <strong data-start="5843" data-end="5858">server-side</strong>.</p>
<p data-start="5861" data-end="5911">It must never be exposed in the React application.</p>
<hr data-start="5913" data-end="5916">
<h1 data-start="5918" data-end="5936" data-section-id="1ok29cn">12. Hugging Face</h1>
<p data-start="5938" data-end="6007">Hugging Face handles image-generation functionality where configured.</p>
<pre class="overflow-visible! px-0!" data-start="6009" data-end="6092"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:5:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">React</div><div class="cm-line"> ↓</div><div class="cm-line">FastAPI</div><div class="cm-line"> ↓</div><div class="cm-line">Hugging Face</div><div class="cm-line"> ↓</div><div class="cm-line">Generated Image</div><div class="cm-line"> ↓</div><div class="cm-line">FastAPI</div><div class="cm-line"> ↓</div><div class="cm-line">React</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6094" data-end="6148">The Hugging Face API key must also remain server-side.</p>
<hr data-start="6150" data-end="6153">
<h1 data-start="6155" data-end="6169" data-section-id="wi5gsc">13. Security</h1>
<h2 data-start="6171" data-end="6195" data-section-id="1n8gld1">Environment Variables</h2>
<p data-start="6197" data-end="6261">Sensitive credentials should be stored in environment variables.</p>
<p data-start="6263" data-end="6271">Example:</p>
<pre class="overflow-visible! px-0!" data-start="6273" data-end="6346"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="relative h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class=""><div class="relative"><div class=""><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:6:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">GEMINI_API_KEY=your_key_here</div><div class="cm-line">HUGGINGFACE_API_KEY=your_key_here</div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></div></div></pre>
<p data-start="6348" data-end="6385">Never commit real credentials to Git.</p>
<p data-start="6387" data-end="6429"><code data-start="6387" data-end="6393">.env</code> should be included in <code data-start="6416" data-end="6428">.gitignore</code>.</p>
<p data-start="6431" data-end="6464">A safe repository should contain:</p>
<pre class="overflow-visible! px-0!" data-start="6466" data-end="6495"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:7:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">.env</div><div class="cm-line">.env.example</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6497" data-end="6545">where <code data-start="6503" data-end="6517">.env.example</code> contains placeholders only.</p>
<hr data-start="6547" data-end="6550">
<h1 data-start="6552" data-end="6579" data-section-id="1dnl20m">14. Frontend Architecture</h1>
<p data-start="6581" data-end="6608">A recommended structure is:</p>
<pre class="overflow-visible! px-0!" data-start="6610" data-end="6957"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:8:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">frontend/</div><div class="cm-line">│</div><div class="cm-line">├── src/</div><div class="cm-line">│   │</div><div class="cm-line">│   ├── components/</div><div class="cm-line">│   │   ├── ui/</div><div class="cm-line">│   │   ├── workspace/</div><div class="cm-line">│   │   ├── caption/</div><div class="cm-line">│   │   ├── poster/</div><div class="cm-line">│   │   ├── studio/</div><div class="cm-line">│   │   ├── brand/</div><div class="cm-line">│   │   └── library/</div><div class="cm-line">│   │</div><div class="cm-line">│   ├── pages/</div><div class="cm-line">│   │</div><div class="cm-line">│   ├── hooks/</div><div class="cm-line">│   │</div><div class="cm-line">│   ├── services/</div><div class="cm-line">│   │</div><div class="cm-line">│   ├── types/</div><div class="cm-line">│   │</div><div class="cm-line">│   ├── utils/</div><div class="cm-line">│   │</div><div class="cm-line">│   └── App.tsx</div><div class="cm-line">│</div><div class="cm-line">└── package.json</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="6959" data-end="7061">The exact structure should follow the actual repository rather than forcing unnecessary restructuring.</p>
<hr data-start="7063" data-end="7066">
<h1 data-start="7068" data-end="7094" data-section-id="1qjja59">15. Backend Architecture</h1>
<p data-start="7096" data-end="7109">Conceptually:</p>
<pre class="overflow-visible! px-0!" data-start="7111" data-end="7274"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:9:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">backend/</div><div class="cm-line">│</div><div class="cm-line">├── routes/</div><div class="cm-line">│</div><div class="cm-line">├── services/</div><div class="cm-line">│   ├── gemini/</div><div class="cm-line">│   ├── huggingface/</div><div class="cm-line">│   └── generation/</div><div class="cm-line">│</div><div class="cm-line">├── schemas/</div><div class="cm-line">│</div><div class="cm-line">├── utils/</div><div class="cm-line">│</div><div class="cm-line">├── config/</div><div class="cm-line">│</div><div class="cm-line">└── main.py</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="7276" data-end="7317">The important architectural principle is:</p>
<blockquote data-start="7319" data-end="7410">
<p data-start="7321" data-end="7410"><strong data-start="7321" data-end="7410">The React frontend communicates with FastAPI. FastAPI communicates with AI providers.</strong></p>
</blockquote>
<p data-start="7412" data-end="7506">The browser should not directly communicate with Gemini or Hugging Face using secret API keys.</p>
<hr data-start="7508" data-end="7511">
<h1 data-start="7513" data-end="7532" data-section-id="cfudh4">16. Design System</h1>
<p data-start="7534" data-end="7625">AI Social Studio uses a reusable design system to keep the application visually consistent.</p>
<h3 data-start="7627" data-end="7643" data-section-id="pp60u">Color system</h3>
<pre class="overflow-visible! px-0!" data-start="7645" data-end="7863"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:10:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">Background     #0B1020</div><div class="cm-line">Surface        #141C2F</div><div class="cm-line">Card           #1A2338</div><div class="cm-line">Primary        #7C5CFC</div><div class="cm-line">Secondary      #34D3FF</div><div class="cm-line">Success        #00D084</div><div class="cm-line">Danger         #FF5A7A</div><div class="cm-line">Text Primary   #F7F9FC</div><div class="cm-line">Text Secondary #A7B1C5</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-start="7865" data-end="7891" data-section-id="1qxn0ze">Design characteristics</h3>
<ul data-start="7893" data-end="8077">
<li data-start="7893" data-end="7917" data-section-id="11ymtps">
Large rounded surfaces
</li>
<li data-start="7918" data-end="7934" data-section-id="34el8z">
Soft gradients
</li>
<li data-start="7935" data-end="7957" data-section-id="c4ba0v">
Subtle glass effects
</li>
<li data-start="7958" data-end="7978" data-section-id="1sz5stw">
Premium typography
</li>
<li data-start="7979" data-end="8009" data-section-id="1tg9o45">
Floating creative workspaces
</li>
<li data-start="8010" data-end="8030" data-section-id="16m2vo6">
Smooth transitions
</li>
<li data-start="8031" data-end="8056" data-section-id="1gos0d4">
Strong visual hierarchy
</li>
<li data-start="8057" data-end="8077" data-section-id="qai9x9">
Responsive layouts
</li>
</ul>
<p data-start="8079" data-end="8171">The application should avoid excessive dashboard-style cards and unnecessary visual clutter.</p>
<hr data-start="8173" data-end="8176">
<h1 data-start="8178" data-end="8210" data-section-id="1qjn372">17. User Experience Philosophy</h1>
<p data-start="8212" data-end="8301">AI Social Studio follows a <strong data-start="8239" data-end="8260">creative workflow</strong>, rather than an administrative workflow.</p>
<h3 data-start="8303" data-end="8328" data-section-id="utp9zt">Traditional dashboard</h3>
<pre class="overflow-visible! px-0!" data-start="8330" data-end="8386"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:11:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">Input</div><div class="cm-line">↓</div><div class="cm-line">Input</div><div class="cm-line">↓</div><div class="cm-line">Dropdown</div><div class="cm-line">↓</div><div class="cm-line">Button</div><div class="cm-line">↓</div><div class="cm-line">Huge Box</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h3 data-start="8388" data-end="8408" data-section-id="1nq80at">AI Social Studio</h3>
<pre class="overflow-visible! px-0!" data-start="8410" data-end="8523"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:12:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">IDEA</div><div class="cm-line"> │</div><div class="cm-line"> ▼</div><div class="cm-line">CREATE</div><div class="cm-line"> │</div><div class="cm-line"> ├── Caption</div><div class="cm-line"> │</div><div class="cm-line"> ├── Poster</div><div class="cm-line"> │</div><div class="cm-line"> └── Both</div><div class="cm-line"> │</div><div class="cm-line"> ▼</div><div class="cm-line">PREVIEW</div><div class="cm-line"> │</div><div class="cm-line"> ▼</div><div class="cm-line">REFINE</div><div class="cm-line"> │</div><div class="cm-line"> ▼</div><div class="cm-line">EXPORT</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8525" data-end="8616">The interface should make the user feel like they are <strong data-start="8579" data-end="8591">creating</strong>, not filling out a form.</p>
<hr data-start="8618" data-end="8621">
<h1 data-start="8623" data-end="8649" data-section-id="1m7fylt">18. Generation Lifecycle</h1>
<p data-start="8651" data-end="8688">A typical generation request follows:</p>
<pre class="overflow-visible! px-0!" data-start="8690" data-end="8919"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:13:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">User Input</div><div class="cm-line">     ↓</div><div class="cm-line">React State</div><div class="cm-line">     ↓</div><div class="cm-line">API Request</div><div class="cm-line">     ↓</div><div class="cm-line">FastAPI Validation</div><div class="cm-line">     ↓</div><div class="cm-line">AI Provider</div><div class="cm-line">     ↓</div><div class="cm-line">AI Response</div><div class="cm-line">     ↓</div><div class="cm-line">FastAPI Processing</div><div class="cm-line">     ↓</div><div class="cm-line">React Query / State</div><div class="cm-line">     ↓</div><div class="cm-line">Preview</div><div class="cm-line">     ↓</div><div class="cm-line">User Refinement</div><div class="cm-line">     ↓</div><div class="cm-line">Export</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="8921" data-end="8958">Every generation flow should provide:</p>
<ul data-start="8960" data-end="9037">
<li data-start="8960" data-end="8975" data-section-id="1rmpymx">
Loading state
</li>
<li data-start="8976" data-end="8991" data-section-id="1leq3vg">
Success state
</li>
<li data-start="8992" data-end="9005" data-section-id="kuo4ei">
Empty state
</li>
<li data-start="9006" data-end="9019" data-section-id="zrou9z">
Error state
</li>
<li data-start="9020" data-end="9037" data-section-id="1s5iazf">
Retry mechanism
</li>
</ul>
<hr data-start="9039" data-end="9042">
<h1 data-start="9044" data-end="9067" data-section-id="1c1dbny">19. Responsive Design</h1>
<p data-start="9069" data-end="9100">The application should support:</p>
<pre class="overflow-visible! px-0!" data-start="9102" data-end="9182"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:14:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">Mobile</div><div class="cm-line">360px+</div><div class="cm-line"><br></div><div class="cm-line">Tablet</div><div class="cm-line">768px+</div><div class="cm-line"><br></div><div class="cm-line">Desktop</div><div class="cm-line">1024px+</div><div class="cm-line"><br></div><div class="cm-line">Large Desktop</div><div class="cm-line">1440px+</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="9184" data-end="9197">Requirements:</p>
<ul data-start="9199" data-end="9346">
<li data-start="9199" data-end="9223" data-section-id="43v13f">
No horizontal overflow
</li>
<li data-start="9224" data-end="9248" data-section-id="1ix8dhf">
No overlapping content
</li>
<li data-start="9249" data-end="9275" data-section-id="1nx4555">
Accessible touch targets
</li>
<li data-start="9276" data-end="9299" data-section-id="sg03mm">
Responsive navigation
</li>
<li data-start="9300" data-end="9323" data-section-id="aw23lu">
Responsive workspaces
</li>
<li data-start="9324" data-end="9346" data-section-id="vkxhh4">
Proper image scaling
</li>
</ul>
<hr data-start="9348" data-end="9351">
<h1 data-start="9353" data-end="9370" data-section-id="1hmn5le">20. Performance</h1>
<p data-start="9372" data-end="9395">Performance priorities:</p>
<ul data-start="9397" data-end="9607">
<li data-start="9397" data-end="9433" data-section-id="6ri3dv">
Avoid unnecessary React re-renders
</li>
<li data-start="9434" data-end="9457" data-section-id="1okh0z2">
Lazy-load heavy pages
</li>
<li data-start="9458" data-end="9475" data-section-id="brd21x">
Optimize images
</li>
<li data-start="9476" data-end="9503" data-section-id="158hoar">
Avoid duplicate API calls
</li>
<li data-start="9504" data-end="9534" data-section-id="10ftdb6">
Keep API responses efficient
</li>
<li data-start="9535" data-end="9578" data-section-id="iph8uw">
Use server state management appropriately
</li>
<li data-start="9579" data-end="9607" data-section-id="wyuxrt">
Avoid excessive animations
</li>
</ul>
<p data-start="9609" data-end="9727">AI generation itself may take time, so the UI should provide meaningful loading feedback rather than appearing frozen.</p>
<hr data-start="9729" data-end="9732">
<h1 data-start="9734" data-end="9754" data-section-id="tuwpwc">21. Error Handling</h1>
<p data-start="9756" data-end="9797">The application should gracefully handle:</p>
<ul data-start="9799" data-end="9946">
<li data-start="9799" data-end="9814" data-section-id="gtdnrj">
Invalid input
</li>
<li data-start="9815" data-end="9828" data-section-id="kvy0h7">
Empty input
</li>
<li data-start="9829" data-end="9845" data-section-id="1lqr58t">
Invalid images
</li>
<li data-start="9846" data-end="9860" data-section-id="606nvn">
API failures
</li>
<li data-start="9861" data-end="9878" data-section-id="1uapaey">
Gemini failures
</li>
<li data-start="9879" data-end="9902" data-section-id="1cyfk13">
Hugging Face failures
</li>
<li data-start="9903" data-end="9921" data-section-id="1yxrcv9">
Network failures
</li>
<li data-start="9922" data-end="9932" data-section-id="cdezk0">
Timeouts
</li>
<li data-start="9933" data-end="9946" data-section-id="10lsq18">
Rate limits
</li>
</ul>
<p data-start="9948" data-end="10014">Users should see actionable messages rather than raw stack traces.</p>
<hr data-start="10016" data-end="10019">
<h1 data-start="10021" data-end="10052" data-section-id="1njaciz">22. Original Gradio Migration</h1>
<p data-start="10054" data-end="10113">The original application used Gradio as the user interface.</p>
<p data-start="10115" data-end="10137">The migration changes:</p>
<pre class="overflow-visible! px-0!" data-start="10139" data-end="10182"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:15:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">OLD</div><div class="cm-line"><br></div><div class="cm-line">Python</div><div class="cm-line"> +</div><div class="cm-line">Gradio</div><div class="cm-line"> +</div><div class="cm-line">Gemini</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10184" data-end="10189">into:</p>
<pre class="overflow-visible! px-0!" data-start="10191" data-end="10306"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:16:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">NEW</div><div class="cm-line"><br></div><div class="cm-line">React + TypeScript</div><div class="cm-line">        │</div><div class="cm-line">        ▼</div><div class="cm-line">     FastAPI</div><div class="cm-line">      /   \</div><div class="cm-line">     /     \</div><div class="cm-line">Gemini   Hugging Face</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<p data-start="10308" data-end="10335">The migration principle is:</p>
<blockquote data-start="10337" data-end="10412">
<p data-start="10339" data-end="10412"><strong data-start="10339" data-end="10412">Replace the Gradio UI without throwing away useful AI/business logic.</strong></p>
</blockquote>
<p data-start="10414" data-end="10539">The original Gradio implementation should therefore be treated as a functional reference for understanding existing behavior.</p>
<hr data-start="10541" data-end="10544">
<h1 data-start="10546" data-end="10565" data-section-id="5sxhuy">23. Project Goals</h1>
<p data-start="10567" data-end="10608">The completed application should achieve:</p>
<h3 data-start="10610" data-end="10627" data-section-id="e04vu5">Functionality</h3>
<ul data-start="10629" data-end="10735">
<li data-start="10629" data-end="10653" data-section-id="evrh9a">
Reliable AI generation
</li>
<li data-start="10654" data-end="10670" data-section-id="159zw3l">
Stable backend
</li>
<li data-start="10671" data-end="10711" data-section-id="1nigsoc">
Working frontend/backend communication
</li>
<li data-start="10712" data-end="10735" data-section-id="dwcatu">
Robust error handling
</li>
</ul>
<h3 data-start="10737" data-end="10743" data-section-id="1hs05ez">UX</h3>
<ul data-start="10745" data-end="10831">
<li data-start="10745" data-end="10774" data-section-id="1a8xk8m">
Premium creative experience
</li>
<li data-start="10775" data-end="10793" data-section-id="1lsgeix">
Minimal friction
</li>
<li data-start="10794" data-end="10811" data-section-id="1mu06i9">
Clear workflows
</li>
<li data-start="10812" data-end="10831" data-section-id="1difuva">
Responsive design
</li>
</ul>
<h3 data-start="10833" data-end="10848" data-section-id="dosyov">Engineering</h3>
<ul data-start="10850" data-end="10968">
<li data-start="10850" data-end="10867" data-section-id="76utkd">
Type-safe React
</li>
<li data-start="10868" data-end="10888" data-section-id="1gmf1yw">
Modular components
</li>
<li data-start="10889" data-end="10913" data-section-id="1vc2yhw">
Reusable design system
</li>
<li data-start="10914" data-end="10942" data-section-id="tdgc9s">
Clean FastAPI architecture
</li>
<li data-start="10943" data-end="10968" data-section-id="16p7cu7">
Secure API key handling
</li>
</ul>
<h3 data-start="10970" data-end="10981" data-section-id="ydwtyl">Product</h3>
<p data-start="10983" data-end="11111">The application should feel like a <strong data-start="11018" data-end="11053">real commercial AI SaaS product</strong>, not a college dashboard or a converted Gradio interface.</p>
<hr data-start="11113" data-end="11116">
<h1 data-start="11118" data-end="11144" data-section-id="g4s9u6">24. Development Workflow</h1>
<p data-start="11146" data-end="11176">Recommended development order:</p>
<pre class="overflow-visible! px-0!" data-start="11178" data-end="11509"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex h-full min-h-0 max-w-full"><div id="962e527b-1e2f-42e3-bc6c-4bfb2070ad8b:17:editor" dir="ltr" class="Rx43rG_codemirror z-10 flex h-full min-h-0 w-full flex-col items-stretch"><div class="cm-editor ͼ1 ͼ3 ͼs ͼ16"><div class="cm-announced" aria-live="polite"></div><div tabindex="-1" class="cm-scroller"><div spellcheck="false" autocorrect="off" autocapitalize="off" writingsuggestions="false" translate="no" contenteditable="false" class="cm-content" role="textbox" aria-multiline="true" aria-readonly="true" aria-label="Edit code"><div class="cm-line">1. Repository Audit</div><div class="cm-line">        ↓</div><div class="cm-line">2. Functional Parity</div><div class="cm-line">        ↓</div><div class="cm-line">3. FastAPI Stabilization</div><div class="cm-line">        ↓</div><div class="cm-line">4. Gemini Integration</div><div class="cm-line">        ↓</div><div class="cm-line">5. Hugging Face Integration</div><div class="cm-line">        ↓</div><div class="cm-line">6. React Integration</div><div class="cm-line">        ↓</div><div class="cm-line">7. Design System</div><div class="cm-line">        ↓</div><div class="cm-line">8. Page UX</div><div class="cm-line">        ↓</div><div class="cm-line">9. Responsive Testing</div><div class="cm-line">        ↓</div><div class="cm-line">10. Production QA</div><div class="cm-line">        ↓</div><div class="cm-line">11. Deployment</div></div></div></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<hr data-start="11511" data-end="11514">
<h1 data-start="11516" data-end="11542" data-section-id="1fngh54">25. Production Checklist</h1>
<p data-start="11544" data-end="11559">Before release:</p>
<h3 data-start="11561" data-end="11573" data-section-id="5hbczs">Frontend</h3>
<ul class="contains-task-list" data-start="11575" data-end="11735">
<li class="task-list-item" data-start="11575" data-end="11595" data-section-id="s4n3ex">
<input disabled="" type="checkbox"> Build succeeds
</li>
<li data-start="11596" data-end="11622" class="task-list-item" data-section-id="ju29pv">
<input disabled="" type="checkbox"> No TypeScript errors
</li>
<li class="task-list-item" data-start="11623" data-end="11646" data-section-id="o9u04e">
<input disabled="" type="checkbox"> No broken imports
</li>
<li class="task-list-item" data-start="11647" data-end="11670" data-section-id="12melhv">
<input disabled="" type="checkbox"> No console errors
</li>
<li class="task-list-item" data-start="11671" data-end="11695" data-section-id="1go4cqj">
<input disabled="" type="checkbox"> Responsive layouts
</li>
<li class="task-list-item" data-start="11696" data-end="11716" data-section-id="1pq3le4">
<input disabled="" type="checkbox"> Loading states
</li>
<li data-start="11717" data-end="11735" class="task-list-item" data-section-id="zorq4y">
<input disabled="" type="checkbox"> Error states
</li>
</ul>
<h3 data-start="11737" data-end="11748" data-section-id="6pmtqa">Backend</h3>
<ul class="contains-task-list" data-start="11750" data-end="11907">
<li class="task-list-item" data-start="11750" data-end="11783" data-section-id="1p062zw">
<input disabled="" type="checkbox"> FastAPI starts successfully
</li>
<li class="task-list-item" data-start="11784" data-end="11805" data-section-id="jz6uxb">
<input disabled="" type="checkbox"> CORS configured
</li>
<li class="task-list-item" data-start="11806" data-end="11824" data-section-id="1jv2jbx">
<input disabled="" type="checkbox"> Gemini works
</li>
<li class="task-list-item" data-start="11825" data-end="11849" data-section-id="lyvnts">
<input disabled="" type="checkbox"> Hugging Face works
</li>
<li class="task-list-item" data-start="11850" data-end="11876" data-section-id="1i3lylr">
<input disabled="" type="checkbox"> API validation works
</li>
<li class="task-list-item" data-start="11877" data-end="11907" data-section-id="1oczb4w">
<input disabled="" type="checkbox"> Errors handled correctly
</li>
</ul>
<h3 data-start="11909" data-end="11921" data-section-id="1vsya9c">Security</h3>
<ul class="contains-task-list" data-start="11923" data-end="12043">
<li class="task-list-item" data-start="11923" data-end="11943" data-section-id="88mq5d">
<input disabled="" type="checkbox"> <code data-start="11929" data-end="11935">.env</code> ignored
</li>
<li data-start="11944" data-end="11972" class="task-list-item" data-section-id="t0aaf7">
<input disabled="" type="checkbox"> API keys not committed
</li>
<li class="task-list-item" data-start="11973" data-end="12012" data-section-id="9ypif3">
<input disabled="" type="checkbox"> API keys never exposed to browser
</li>
<li class="task-list-item" data-start="12013" data-end="12043" data-section-id="1lbjrvm">
<input disabled="" type="checkbox"> <code data-start="12019" data-end="12033">.env.example</code> available
</li>
</ul>
<h3 data-start="12045" data-end="12051" data-section-id="1hs05ez">UX</h3>
<ul class="contains-task-list" data-start="12053" data-end="12243">
<li class="task-list-item" data-start="12053" data-end="12080" data-section-id="1vs9dei">
<input disabled="" type="checkbox"> Landing page polished
</li>
<li class="task-list-item" data-start="12081" data-end="12111" data-section-id="noyk5w">
<input disabled="" type="checkbox"> Caption generation works
</li>
<li data-start="12112" data-end="12141" class="task-list-item" data-section-id="qkh3kl">
<input disabled="" type="checkbox"> Poster generation works
</li>
<li class="task-list-item" data-start="12142" data-end="12160" data-section-id="lytulo">
<input disabled="" type="checkbox"> Studio works
</li>
<li class="task-list-item" data-start="12161" data-end="12182" data-section-id="107dxv5">
<input disabled="" type="checkbox"> Brand Kit works
</li>
<li class="task-list-item" data-start="12183" data-end="12202" data-section-id="1w4xipv">
<input disabled="" type="checkbox"> Library works
</li>
<li class="task-list-item" data-start="12203" data-end="12223" data-section-id="9ffto9">
<input disabled="" type="checkbox"> Settings works
</li>
<li class="task-list-item" data-start="12224" data-end="12243" data-section-id="1m8ijtl">
<input disabled="" type="checkbox"> Mobile tested
</li>
</ul>
<hr data-start="12245" data-end="12248">
<h1 data-start="12250" data-end="12280" data-section-id="w5pw72">26. Final Product Definition</h1>
<p data-start="12282" data-end="12452"><strong data-start="12282" data-end="12302">AI Social Studio</strong> is an AI-powered creative workspace that enables users to transform ideas into social media content through AI-generated captions and visual posters.</p>
<p data-start="12454" data-end="12476">The platform combines:</p>
<p data-start="12478" data-end="12498"><strong data-start="12478" data-end="12498">React + Tailwind</strong></p>
<p data-start="12500" data-end="12527">for the creative interface,</p>
<p data-start="12529" data-end="12540"><strong data-start="12529" data-end="12540">FastAPI</strong></p>
<p data-start="12542" data-end="12570">for the application backend,</p>
<p data-start="12572" data-end="12582"><strong data-start="12572" data-end="12582">Gemini</strong></p>
<p data-start="12584" data-end="12607">for AI text generation,</p>
<p data-start="12609" data-end="12612">and</p>
<p data-start="12614" data-end="12630"><strong data-start="12614" data-end="12630">Hugging Face</strong></p>
<p data-start="12632" data-end="12657">for AI visual generation.</p>
<p data-start="12659" data-end="12691">The ultimate workflow is simple:</p>
<blockquote data-start="12693" data-end="12731">
<p data-start="12695" data-end="12731"><strong data-start="12695" data-end="12731">Think → Create → Refine → Export</strong></p>
</blockquote>
<p data-start="12733" data-end="12779" data-is-last-node="" data-is-only-node="">That is the core identity of AI Social Studio.</p><!--EndFragment-->
</body>
</html>