---
title: "Web Tech Bloat"
description: "Open it in the notes blog, write it in html, open it in the browser, your web page, a shot of dopamine where the passion of many began."
date: 2026-12-19
tags: ["javascript", "frameworks", "history"]
---

## The server enters the stage

In December 1996, Microsoft launched **Classic ASP** (_Active Server Pages_) as part of _Internet Information Services_ 3.0. It allowed mixing server code, mainly _VBScript_ or _JScript_, directly inside `.asp` files alongside the HTML. It was quick to write for simple dynamic pages, but in large projects the code got mixed with the view and became hard to maintain. The idea, however, caught on: the web could generate content on the fly.

On May 12, 1998, **CSS2** was published, the specification that tried to bring order to the chaos of web design. It brought positioning, paged media, and the _table layout_ model: using `display: table` and `table-cell` to achieve complex visual structures that CSS couldn't offer otherwise. For years, developers took advantage of that pragmatic but semantically dubious solution, laying out entire sites with boxes that pretended to be tables.

In 2001, **Douglas Crockford** extracted from JavaScript itself a data interchange format he called **JSON**. Against heavyweight XML, with its opening and closing tags and its verbosity, JSON was lightweight, readable, and trivial to _parse_. It started as a minor, almost anecdotal alternative, but it would end up becoming the de facto language for all client-server communication.

In January 2002, Microsoft launched **ASP.NET 1.0** with **ASPX** (_Web Forms_). It shifted the approach towards more structured, object-oriented programming, with languages like _C#_ or _VB.NET_, partly separating the _code-behind_ logic and simulating an event model similar to desktop applications on top of the browser. It was powerful, but also opaque: the developer didn't fully control the HTML that was generated, and _ViewState_, that hidden field that grew out of control, would become legendary.

## The web goes dynamic

In 2003, **Matt Mullenweg** and Mike Little launched **WordPress**, a free content management system based on **PHP** that anyone could install with a database and a few clicks. PHP had existed since 1994, but WordPress popularized it as the language of the amateur web: cheap, omnipresent on shared _hostings_, and with such a low learning curve that anyone could have their blog running in an afternoon. The democratization of publishing had a price: a plugin and theme ecosystem where quality varied wildly.

In 2005, the term **AJAX** was coined to describe a technique that already existed but that nobody had named: exchanging data with the server in the background, without reloading the page. _Gmail_ (2004) and _Google Maps_ (2005) had shown what was possible, but it was giving it a name that allowed the industry to adopt it massively. The web stopped being a collection of pages and started being a collection of applications.

In 2006, **John Resig** introduced **jQuery**, a library that wrapped the differences between browsers behind a minimal, elegant syntax. In an era where Internet Explorer and Firefox interpreted the DOM in subtly incompatible ways, jQuery was a lifeline. It was an immediate success, ended up present on most of the most visited websites in the world, and its empire lasted until the browsers themselves, forced to improve, standardized what it patched.

In 2008, along with Chrome, Google introduced **Chrome DevTools**, a set of diagnostic tools built into the browser that, over time, would become the most complete laboratory for understanding web performance.

## JavaScript expands

In 2009, **Miško Hevery** and **Adam Abrons** created **AngularJS**, and Google officially launched it with version 1.0 in October 2010. It was the beginning of the big SPA frameworks (_single-page applications_): a way to build web applications where all the logic lived on the client, the server only sent data, and the page never reloaded. AngularJS brought two-way _data binding_, dependency injection, and a strong opinion on how to structure an _app_. The price: a steep learning curve and a mental model that few fully mastered.

That same 2009, **Ryan Dahl** extracted Chrome's V8 engine to create **Node.js**: JavaScript running directly on the operating system, with no pages in between, with asynchronous input and output ideal for web servers. The promise was bold: one language for both client and server. Node.js not only worked, but opened the door to an entire ecosystem of development tools built in JavaScript.

The **EFF** (Electronic Frontier Foundation) launched **Panopticlick** in January 2010, the first study to demonstrate that _fingerprinting_ was viable: most browsers could be uniquely identified without cookies. But at the time it was "a mostly theoretical threat," in the EFF's own words in 2018.

On May 22, 2010, **TJ Holowaychuk** published version 0.0.1 of **Express**, a minimalist framework for building web applications on top of Node.js. Express imposed no structure or conventions: it gave you routes, _middleware_, and little else. That minimalism was both its virtue and its curse: it let you start in minutes, but in large projects every team ended up inventing its own architecture. Its version 1.0 arrived in November 2010.

Also in 2010, **npm**, Node.js's package manager, was born. The idea was simple: any developer could publish a reusable module with one command, and anyone else could install it with another. The barrier to entry was so low that the registry grew exponentially: from a few hundred packages to over a million in less than a decade. That democracy brought rapid innovation… and also _left-pad_, an eleven-line package that in 2016 broke half the internet when it was unpublished.

Around mid-2010, **Flexbox** began to consolidate as the answer to CSS's oldest problem: _layout_. After years of using _floats_, tables, and _hacks_ to center a `div` vertically, Flexbox brought a flexible box model that did what the developer wanted with a single property. Adoption was slow —browsers took years to align—, but when it arrived, it killed half a dozen _workarounds_ in one blow.

On September 30, 2010, Google released **WebP**, an image format designed to produce smaller files than JPEG and PNG at equivalent quality. On an increasingly visual web, saving bandwidth mattered. The problem: competing browsers took years to adopt it. Safari didn't support it until 2020, and only at the end of 2018, when Firefox and Edge added it, did WebP stop being a Google experiment and start being a real option.

## Frameworks, typing, and the discovery of fingerprinting

In June 2011, **Taylor Otwell** launched **Laravel**, a PHP framework that adopted the philosophy of Ruby on Rails: convention over configuration, expressive syntax, and tools for everything. Against the chaos of native PHP and the verbosity of earlier frameworks, Laravel offered order and elegance. It quickly became the dominant PHP framework, and its ecosystem —_Homestead_, _Vapor_, _Nova_— grew until it became almost a complete platform.

On October 1, 2012, Microsoft published **TypeScript 0.8**, after nearly two years of internal development under the direction of **Anders Hejlsberg**. The idea was to add static types to JavaScript without changing its base syntax: a superset that compiled to plain JavaScript. At first it was met with skepticism, but the promise of catching errors before running the code gained ground. Its **1.0** version arrived in April 2014, and by 2020 it was practically the de facto standard in any serious project.

In 2013, Facebook opened **React**, its library for building declarative interfaces where the programmer describes _what_ should be seen and React computes _how_ to draw it. The radical idea was the _virtual DOM_: an in-memory copy of the element tree that React compared with the previous version to apply only the minimal changes. The JSX syntax —HTML inside JavaScript— startled many, but the performance promise and component composition won. React wasn't a full framework, but a view library, yet its philosophy reoriented the entire industry.

Also that year, **Evan You** began developing **Vue.js** after working with AngularJS at Google. His goal was to take the best of Angular and leave behind what he considered excessive. The first public release was in February 2014. Vue differentiated itself with its gentle learning curve —you could start with a _script tag_— and by being progressive: a small project could use only the core, and grow into a full framework if needed.

In February 2014, **Webpack** reached version 1.0. It was a _module bundler_: it took the hundreds of files of a modern project —JavaScript, CSS, images, fonts— and packaged them into files optimized for the browser. Webpack solved a real problem, but its configuration —a `webpack.config.js` file that could grow to hundreds of lines— became proverbial for its complexity. For years, configuring Webpack was one of the most feared rites of passage in web development.

Also in 2014, researchers from **Princeton** and **KU Leuven** discovered **canvas fingerprinting** deployed at scale: they found it on **5,542 of the 100,000 most visited websites** (5.5%). It was July 2014 and it got wide media coverage. That was the moment the technique stopped being theoretical and became visible.

## The web fills up: desktop, ads, and bloat

In January 2015, Facebook released **React Native**, an extension of React that took the same declarative model beyond the browser: the same mental code, but rendering native iOS and Android views instead of HTML. The promise was the old utopia of the universal web adapted to mobile: writing an application that ran on any platform with native design. React Native didn't eliminate the need for platform-specific code, but it did let thousands of teams share logic between _web_, iOS, and Android, and it became the definitive bridge between the React ecosystem and the mobile world.

In July 2015, along with Windows 10, Microsoft introduced the **WebView** control based on **EdgeHTML** (the engine of the first version of Edge). It was the successor to the old _WebBrowser_ control based on Trident (Internet Explorer), and for the first time it allowed Windows applications to display web content with a modern engine.

That same 2015, the EFF launched **Panopticlick 2.0** (December), and the average weight of a web page grew **16%**, reaching **2,262 KB**. The advertising _bloat_ was impossible to ignore. The trend only got worse: in ten years, the median desktop page grew **120%** (~1.4 MB more).

In 2016, GitHub renamed _Atom Shell_ to **Electron**, after its initial launch in 2013. Electron combined Chromium with Node.js to create desktop applications: the same code base that ran in the browser could now run as a native Windows, Mac, or Linux application. _Visual Studio Code_, _Slack_, _Discord_, and _WhatsApp Desktop_ are, under the hood, web pages with system keys. The price: each _app_ loads its own Chromium and weighs hundreds of megabytes. For thousands of teams it was the definitive shortcut, but for users it was another layer of _bloat_.

In September, Google launched **Angular 2**, a complete rewrite based on TypeScript. It wasn't an evolution of AngularJS: it was a different framework, incompatible with its predecessor. The change was traumatic for the community, but the result was a more robust, component-oriented architecture, with a more powerful template system and significantly improved performance. Angular 2+ would become the _enterprise_ favorite, where structure and strong opinions were a virtue.

On October 25, 2016, **Guillermo Rauch** and the **ZEIT** team (today **Vercel**) launched **Next.js**. Their proposal returned server-side rendering (SSR) to the React ecosystem: instead of sending an empty page and letting JavaScript fill everything in on the client, Next.js generated HTML on the server and hydrated it afterwards. It was better for SEO and for perceived speed. Next.js also brought convention-based _routing_, _API routes_, and, later, static generation. It became the default framework for serious React applications.

At the end of November 2016, **Rich Harris** introduced **Svelte**. The concept was announced on November 26 and version 1.0 came out just three days later, on November 29. The radical idea was to compile components to plain JavaScript at _build_ time, eliminating the need for a _virtual DOM_ at runtime: the framework disappeared from the final _bundle_. That approach gained real traction with **Svelte 3** (April 2019), which drastically simplified reactivity, and kept evolving with **Svelte 4** (June 2023) and **Svelte 5** (October 2024), which introduced _runes_ as the new reactivity model.

In 2017, Chrome DevTools added two features that changed the conversation about _bloat_: _Coverage_, which identified what JavaScript and CSS was never used; and _Lighthouse_, which audited performance, accessibility, and SEO in a single report. Along with the _Network_ panel, which showed every request with its weight and time, DevTools turned _bloat_ —invisible to the user— into something measurable, locatable, and, finally, attackable.

In June 2018, **Ryan Dahl**, the original creator of Node.js, gave a talk titled _"10 Things I Regret About Node.js"_. In it, he explained the design mistakes that nine years of massive use had revealed. His answer was **Deno**, announced that same day. Deno promised security by default —no file or network access without explicit permission—, native TypeScript, and a module system based on URLs instead of npm's centralized registry. Its **1.0** version arrived on May 13, 2020, but adoption was slow: the Node.js ecosystem was already too big to abandon easily.

At the end of 2018, **Firefox** and **Edge** added support for **WebP**, eight years after its launch. With Safari holding out until 2020, it was only then that WebP became a universally usable format. The delay illustrates a recurring problem of the web: standards may be technical, but their adoption depends on business decisions and rivalries that have nothing to do with quality.

## Towards a lighter web

After announcing in December 2018 that Edge would migrate to Chromium, Microsoft presented **WebView2** in preview in 2019 and released it generally (GA) in November 2020. WebView2 replaced the old EdgeHTML control and brought the Chromium engine to the Windows desktop. Unlike Electron, WebView2 uses the Chromium installed on the system instead of packaging its own, which drastically reduces the weight of _apps_.

Around 2020, **Evan You**, the creator of Vue.js, released **Vite**, an alternative to Webpack that leveraged the browser's native _ES modules_ to serve code unbundled during development. The result: a development server that started in milliseconds, no matter the project size, and instant _Hot Module Replacement_. Vite didn't eliminate _bundling_ for production, but it did banish the minutes-long wait every time you changed a file.

In October 2020, **SvelteKit** was announced as the official _full-stack_ _meta-framework_ of Svelte, succeeding _Sapper_ (announced at the end of 2017). It entered public beta in March 2021 and, after two years of development, **SvelteKit 1.0** was released on December 14, 2022. It was followed by **SvelteKit 2** (December 2023) and **SvelteKit 3** (October 2026). SvelteKit brought to Svelte what Next.js brought to React —_routing_, SSR, _API endpoints_, and static generation—, but with a significantly smaller _bundle_.

Likewise, in 2020 Mozilla cut funding for the Servo project, but its technology survived: parts of its code ended up in Gecko itself, and from that scattered talent **Tauri** was born in 2021, the anti-Electron: a framework that brings the web to the desktop without dragging along an entire Chromium, using the system's native _webview_ and Rust for the logic.

In 2021, **Jarred Sumner** announced **Bun**, a JavaScript _runtime_ written in _Zig_ that promised to be all-in-one: _runtime_, _bundler_, _transpiler_, and _package manager_. The speed promise was radical: faster startup than Node.js, faster package installation than npm, and native support for TypeScript and JSX with no configuration. Its **1.0** version arrived in September 2023. It didn't replace Node.js overnight, but it proved the ecosystem could be simpler and faster.

In June 2021, **Fred K. Schott** and the _Snowpack_ team released version 0.1 of **Astro**, with its **1.0** version arriving in August 2022. The proposal was bold: _Islands Architecture_, where each interactive component is an independent "island" that loads only if needed, and zero JavaScript by default on the rest of the page. In a world where a blog page could download megabytes of JavaScript to display static text, Astro was a return to simplicity without giving up interactivity where it was needed.
