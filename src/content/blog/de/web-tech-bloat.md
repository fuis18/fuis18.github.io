---
title: "Der Bloat des Webs"
description: "Öffne es in deinem Notiz-Blog, schreibe es in HTML, öffne es im Browser — deine Webseite, ein Dopamin-Kick, wo die Leidenschaft vieler begann."
date: 2026-12-19
tags: ["JavaScript", "Frameworks", "Geschichte"]
---

## Der Server tritt auf die Bühne

Im Dezember 1996 startete Microsoft **Classic ASP** (_Active Server Pages_) als Teil von _Internet Information Services_ 3.0. Es erlaubte, Servercode — hauptsächlich _VBScript_ oder _JScript_ — direkt in `.asp`-Dateien zusammen mit dem HTML zu mischen. Für einfache dynamische Seiten war er schnell geschrieben, aber in großen Projekten vermischte sich der Code mit der Ansicht und wurde schwer zu warten. Die Idee setzte sich jedoch durch: Das Web konnte Inhalte on the fly generieren.

Am 12. Mai 1998 wurde **CSS2** veröffentlicht, die Spezifikation, die Ordnung in das Chaos des Webdesigns bringen wollte. Sie brachte Positionierung, Seitenmedien und das _table layout_-Modell: `display: table` und `table-cell`, um komplexe visuelle Strukturen zu erreichen, die CSS sonst nicht bieten konnte. Jahre lang nutzten Entwickler diese pragmatische, aber semantisch zweifelhafte Lösung und bauten ganze Seiten mit Kästchen, die so taten, als wären sie Tabellen.

2001 extrahierte **Douglas Crockford** aus dem JavaScript selbst ein Datenaustauschformat, das er **JSON** nannte. Gegenüber dem schweren XML mit seinen Öffnungs- und Schließ-Tags und seiner Weitschweifigkeit war JSON leicht, lesbar und trivial zu _parsen_. Es begann als kleine, fast anekdotische Alternative, wurde aber zur Sprache de facto für jede Kommunikation zwischen Client und Server.

Im Januar 2002 startete Microsoft **ASP.NET 1.0** mit **ASPX** (_Web Forms_). Es verschob den Ansatz hin zu strukturierterer, objektorientierter Programmierung mit Sprachen wie _C#_ oder _VB.NET_, trennte die Logik teilweise in den _code-behind_ und simulierte ein Ereignismodell ähnlich dem von Desktop-Anwendungen im Browser. Es war mächtig, aber auch opak: Der Entwickler kontrollierte das generierte HTML nicht vollständig, und der _ViewState_, jenes versteckte Feld, das unkontrolliert wuchs, wurde legendär.

## Das Web wird dynamisch

2003 veröffentlichten **Matt Mullenweg** und Mike Little **WordPress**, ein kostenloses auf **PHP** basierendes Content-Management-System, das jeder mit einer Datenbank und einigen Klicks installieren konnte. PHP gab es seit 1994, aber WordPress machte es zur Sprache des Amateur-Webs: billig, allgegenwärtig auf geteilten _Hostings_ und mit einer so flachen Lernkurve, dass jeder seinen Blog an einem Nachmittag am Laufen hatte. Die Demokratisierung des Publizieren hatte ihren Preis: ein Ökosystem aus Plugins und Themes, in dem die Qualität wild varierte.

2005 wurde der Begriff **AJAX** geprägt, um eine Technik zu beschreiben, die es bereits gab, aber die niemand benannt hatte: Datenaustausch mit dem Server im Hintergrund, ohne die Seite neu zu laden. _Gmail_ (2004) und _Google Maps_ (2005) hatten gezeigt, was möglich war, aber erst der Name ermöglichte der Industrie die massenhafte Adoption. Das Web war keine Sammlung von Seiten mehr und wurde zur Sammlung von Anwendungen.

2006 präsentierte **John Resig** **jQuery**, eine Bibliothek, die die Unterschiede zwischen Browsern hinter einer minimalen und eleganten Syntax verbarg. In einer Ära, in der Internet Explorer und Firefox das DOM auf subtil inkompatible Weise interpretierten, war jQuery ein Rettungsanker. Sie wurde ein sofortiger Erfolg, war auf den meisten der meistbesuchten Websites der Welt präsent, und ihr Imperium hielt, bis die Browser selbst, gezwungen sich zu verbessern, standardisierten, was sie flickte.

2008 führte Google zusammen mit Chrome **Chrome DevTools** ein, einen Satz von Diagnosewerkzeugen im Browser, der mit der Zeit zum umfassendsten Labor für das Verständnis von Web-Performance wurde.

## JavaScript expandiert

2009 schufen **Miško Hevery** und **Adam Abrons** **AngularJS**, und Google startete es offiziell mit Version 1.0 im Oktober 2010. Es war der Anfang der großen SPA-Frameworks (_single-page applications_): eine Art, Webanwendungen zu bauen, in der die gesamte Logik auf dem Client lebte, der Server nur Daten sendete und die Seite nie neu geladen wurde. AngularJS brachte bidirektionales _data binding_, Dependency Injection und eine starke Meinung dazu, wie eine _app_ strukturiert wird. Der Preis: eine steile Lernkurve und ein mentales Modell, das wenige wirklich beherrschten.

Im selben Jahr 2009 extrahierte **Ryan Dahl** V8, die Engine von Chrome, und erschaffte **Node.js**: JavaScript, das direkt auf dem Betriebssystem läuft, ohne Seiten dazwischen, mit asynchronen Ein- und Ausgaben, ideal für Webserver. Das Versprechen war gewagt: eine Sprache für Client und Server. Node.js funktionierte nicht nur, sondern öffnete die Tür zu einem ganzen Ökosystem von Entwicklungswerkzeugen in JavaScript.

Die **EFF** (Electronic Frontier Foundation) startete im Januar 2010 **Panopticlick**, die erste Studie, die nachwies, dass _fingerprinting_ machbar war: Die meisten Browser konnten ohne Cookies eindeutig identifiziert werden. Damals war es aber „eine überwiegend theoretische Bedrohung", wie die EFF es 2018 selbst formulieren sollte.

Am 22. Mai 2010 veröffentlichte **TJ Holowaychuk** Version 0.0.1 von **Express**, ein minimalistisches Framework zum Bauen von Webanwendungen auf Node.js. Express schrieb keine Struktur oder Konventionen vor: Es gab Routen, _middleware_ und kaum mehr. Diese Minimalität war seine Tugend und sein Fluch: Man konnte in Minuten starten, aber in großen Projekten erfand jedes Team am Ende seine eigene Architektur. Version 1.0 kam im November 2010.

Ebenfalls 2010 entstand **npm**, der Paketmanager von Node.js. Die Idee war simpel: Jeder Entwickler konnte mit einem Befehl ein wiederverwendbares Modul veröffentlichen, und jeder andere konnte es mit einem anderen installieren. Die Einstiegshürde war so niedrig, dass das Register exponentiell wuchs: von einigen hundert Paketen auf über eine Million in weniger als einem Jahrzehnt. Diese Demokratie brachte schnelle Innovation… und auch _left-pad_, ein Paket von elf Zeilen, das 2016 halbes Internet zum Einstürzen brachte, als es entfernt wurde.

Mitte 2010 begann **Flexbox**, sich als Antwort auf das älteste Problem von CSS zu etablieren: das _layout_. Nach Jahren mit _floats_, Tabellen und _hacks_, um ein `div` vertikal zu zentrieren, brachte Flexbox ein flexibles Boxmodell, das mit einer Eigenschaft tat, was der Entwickler wollte. Die Adoption war langsam —die Browser brauchten Jahre, um sich auszurichten—, aber als sie kam, tötete sie halb Dutzend _workarounds_ auf einmal.

Am 30. September 2010 veröffentlichte Google **WebP**, ein Bildformat, das kleinere Dateien als JPEG und PNG bei gleicher Qualität liefern sollte. Auf einem zunehmend visuellen Web war Bandbreite sparen wichtig. Das Problem: Die Konkurrenzbrowser brauchten Jahre, um es zu übernehmen. Safari unterstützte es erst ab 2020, und erst Ende 2018, als Firefox und Edge es hinzufügten, hörte WebP auf, ein Google-Experiment zu sein, und wurde zu einer echten Option.

## Frameworks, Typisierung und die Entdeckung des Fingerprinting

Im Juni 2011 startete **Taylor Otwell** **Laravel**, ein PHP-Framework, das die Philosophie von Ruby on Rails übernahm: Konvention vor Konfiguration, ausdrucksstarke Syntax und Werkzeug für alles. Gegenüber dem Chaos des nativen PHP und der Weitschweifigkeit früherer Frameworks bot Laravel Ordnung und Eleganz. Es wurde schnell zum dominierenden PHP-Framework, und sein Ökosystem —_Homestead_, _Vapor_, _Nova_— wuchs zu einer fast vollständigen Plattform heran.

Am 1. Oktober 2012 veröffentlichte Microsoft **TypeScript 0.8** nach knapp zwei Jahren interner Entwicklung unter der Leitung von **Anders Hejlsberg**. Die Idee war, statische Typen zu JavaScript hinzuzufügen, ohne seine Grundsyntax zu ändern: eine Teilmenge, die zu plainem JavaScript kompilierte. Zunächst wurde es mit Skepsis betrachtet, aber das Versprechen, Fehler vor der Ausführung des Codes zu finden, gewann an Boden. Version **1.0** kam im April 2014, und bis 2020 war es praktisch der Standard de facto in jedem ernsthaften Projekt.

2013 eröffnete Facebook **React**, seine Bibliothek für deklarative Oberflächen, in der der Programmierer beschreibt, _was_ zu sehen sein soll, und React berechnet, _wie_ es gezeichnet wird. Die radikale Idee war das _virtual DOM_: eine Kopie des Elementebaums im Speicher, die React mit der vorherigen Version verglich, um nur die minimalen Änderungen anzuwenden. Die JSX-Syntax —HTML in JavaScript— erschreckte viele, aber das Performanceversprechen und die Komposition von Komponenten setzten sich durch. React war kein vollständiges Framework, sondern eine View-Bibliothek, doch seine Philosophie richtete die gesamte Industrie neu aus.

Auch in jenem Jahr begann **Evan You**, **Vue.js** zu entwickeln, nachdem er mit AngularJS bei Google gearbeitet hatte. Sein Ziel war, das Beste von Angular zu übernehmen und das zurückzulassen, was er für überzogen hielt. Die erste öffentliche Veröffentlichung erfolgte im Februar 2014. Vue unterschied sich durch seine sanfte Lernkurve —man konnte mit einem _script tag_ starten— und durch seine Progressivität: Ein kleines Projekt konnte nur den Kern nutzen und bei Bedarf zu einem vollständigen Framework wachsen.

Im Februar 2014 erreichte **Webpack** Version 1.0. Es war ein _module bundler_: Es nahm die Hunderte von Dateien eines modernen Projekts —JavaScript, CSS, Bilder, Schriftarten— und paketierte sie in für den Browser optimierte Dateien. Webpack löste ein echtes Problem, aber seine Konfiguration — eine `webpack.config.js`, die auf Hunderte von Zeilen wachsen konnte — wurde sprichwörtlich für ihre Komplexität. Jahre lang war das Konfigurieren von Webpack einer der gefürchtetsten Rites of Passage der Webentwicklung.

Auch 2014 entdeckten Forscher der **Princeton** und der **KU Leuven** massenhaft eingesetztes **canvas fingerprinting**: Sie fanden es auf **5.542 der 100.000 meistbesuchten Websites** (5,5 %). Es war Juli 2014 und bekam breite Medienaufmerksamkeit. Das war der Moment, in dem die Technik aufhörte, theoretisch zu sein, und sichtbar wurde.

## Das Web füllt sich: Desktop, Werbung und Bloat

Im Januar 2015 veröffentlichte Facebook **React Native**, eine Erweiterung von React, die dasselbe deklarative Modell über den Browser hinaus brachte: derselbe mentale Code, aber mit nativen iOS- und Android-Ansichten statt HTML. Das Versprechen war die alte Utopie des universellen Webs, angepasst an Mobile: eine Anwendung zu schreiben, die auf jeder Plattform mit nativem Design lief. React Native beseitigte nicht die Notwendigkeit plattformspezifischer Code, aber es erlaubte tausenden Teams, Logik zwischen _web_, iOS und Android zu teilen, und wurde zur endgültigen Brücke zwischen dem React-Ökosystem und der Mobilwelt.

Im Juli 2015 führte Microsoft zusammen mit Windows 10 das **WebView**-Steuerelement auf Basis von **EdgeHTML** (der Engine der ersten Edge-Version) ein. Es war der Nachfolger des alten, auf Trident (Internet Explorer) basierenden _WebBrowser_-Steuerelements und ermöglichte erstmals Windows-Anwendungen, Webinhalte mit einer modernen Engine anzuzeigen.

Im selben Jahr 2015 startete die EFF **Panopticlick 2.0** (Dezember), und das Durchschnittsgewicht einer Webseite wuchs um **16 %** auf **2.262 KB**. Der Werbe-_bloat_ war nicht mehr zu ignorieren. Der Trend verschlechterte sich nur noch: In zehn Jahren wuchs die mediane Desktop-Seite um **120 %** (~1,4 MB mehr).

2016 benannte GitHub _Atom Shell_ in **Electron** um, nach seinem ursprünglichen Start 2013. Electron verband Chromium mit Node.js, um Desktop-Anwendungen zu erstellen: Dieselbe Codebasis, die im Browser lief, konnte nun als native Windows-, Mac- oder Linux-Anwendung laufen. _Visual Studio Code_, _Slack_, _Discord_ und _WhatsApp Desktop_ sind im Inneren Webseiten mit Systemzugang. Der Preis: Jede _app_ lädt ihr eigenes Chromium und wiegt hunderte Megabyte. Für tausende Teams war es die endgültige Abkürzung, aber für Nutzer war es eine weitere Schicht _bloat_.

Im September startete Google **Angular 2**, eine vollständige Neuschreibung auf TypeScript-Basis. Es war keine Evolution von AngularJS: Es war ein anderes Framework, inkompatibel mit seinem Vorgänger. Der Wechsel war für die Gemeinschaft traumatisch, aber das Ergebnis war eine robustere, komponentenorientierte Architektur mit einem leistungsfähigeren Templating-System und deutlich verbesserter Performance. Angular 2+ wurde zum Liebling des _enterprise_, wo Struktur und starke Meinungen eine Tugend waren.

Am 25. Oktober 2016 starteten **Guillermo Rauch** und das **ZEIT**-Team (heute **Vercel**) **Next.js**. Ihr Vorschlag gab das serverseitige Rendering (SSR) ins React-Ökosystem zurück: Statt eine leere Seite zu senden und JavaScript alles im Client füllen zu lassen, generierte Next.js HTML auf dem Server und hydrierte es danach. Es war besser für SEO und für das Gefühl von Geschwindigkeit. Next.js brachte außerdem _routing_ nach Konvention, _API routes_ und später statische Generierung. Es wurde zum Standard-Framework für ernsthafte React-Anwendungen.

Ende November 2016 stellte **Rich Harris** **Svelte** vor. Das Konzept wurde am 26. November angekündigt und Version 1.0 kam nur drei Tage später, am 29. November. Die radikale Idee war, Komponenten zur Laufzeit des _build_ zu plainem JavaScript zu kompilieren und die Notwendigkeit eines _virtual DOM_ zur Laufzeit zu eliminieren: Das Framework verschwand aus dem finalen _bundle_. Dieser Ansatz gewann mit **Svelte 3** (April 2019) echte Zugkraft, das die Reaktivität drastisch vereinfachte, und entwickelte sich mit **Svelte 4** (Juni 2023) und **Svelte 5** (Oktober 2024) weiter, das _runes_ als neues Reaktivitätsmodell einführte.

2017 fügte Chrome DevTools zwei Funktionen hinzu, die das Gespräch über _bloat_ veränderten: _Coverage_, das identifizierte, welches JavaScript und CSS nie verwendet wurde; und _Lighthouse_, das Performance, Barrierefreiheit und SEO in einem einzigen Bericht prüfte. Zusammen mit dem _Network_-Panel, das jede Anfrage mit Gewicht und Zeit zeigte, machte DevTools _bloat_ —für den Nutzer unsichtbar— zu etwas Messbarem, Lokalisierbarem und letztlich Angreifbarem.

Im Juni 2018 hielt **Ryan Dahl**, der ursprüngliche Schöpfer von Node.js, einen Vortrag mit dem Titel _"10 Things I Regret About Node.js"_. Darin erklärte er die Designfehler, die neun Jahre massenhafter Nutzung offengelegt hatten. Seine Antwort war **Deno**, am selben Tag angekündigt. Deno versprach Sicherheit als Standard —kein Datei- oder Netzwerkzugriff ohne explizite Erlaubnis—, natives TypeScript und ein Modulsystem auf URLs statt des zentralisierten npm-Registers. Version **1.0** kam am 13. Mai 2020, aber die Adoption war langsam: Das Node.js-Ökosystem war bereits zu groß, um es leicht aufzugeben.

Ende 2018 fügten **Firefox** und **Edge** Unterstützung für **WebP** hinzu, acht Jahre nach seinem Start. Erst als Safari bis 2020 widerstand, wurde WebP zu einem universell nutzbaren Format. Die Verzögerung illustriert ein wiederkehrendes Problem des Webs: Standards können technisch sein, aber ihre Adoption hängt von Geschäftsentscheidungen und Rivalitäten ab, die nichts mit Qualität zu tun haben.

## Auf ein leichteres Web zu

Nachdem Microsoft im Dezember 2018 angekündigt hatte, dass Edge zu Chromium migrieren würde, stellte es **WebView2** 2019 in der Vorabversion vor und startete es im November 2020 allgemein (GA). WebView2 ersetzte das alte EdgeHTML-Steuerelement und brachte die Chromium-Engine auf den Windows-Desktop. Anders als Electron nutzt WebView2 das auf dem System installierte Chromium statt sein eigenes mitzupacken, was das Gewicht der _apps_ drastisch reduziert.

Um 2020 startete **Evan You**, der Schöpfer von Vue.js, **Vite**, eine Alternative zu Webpack, die die nativen _ES modules_ des Browsers nutzte, um Code während der Entwicklung ungebündelt auszuliefern. Das Ergebnis: Ein Entwicklungsserver, der in Millisekunden startete, unabhängig von der Projektgröße, und instantanes _Hot Module Replacement_. Vite beseitigte das _bundling_ für Produktion nicht, aber es verbannte das Warten auf Minuten, wenn man eine Datei änderte.

Im Oktober 2020 wurde **SvelteKit** als offizielles _full-stack_-_meta-framework_ von Svelte angekündigt, als Nachfolger von _Sapper_ (Ende 2017 angekündigt). Es ging im März 2021 in die öffentliche Beta und wurde nach zwei Jahren Entwicklung am 14. Dezember 2022 als **SvelteKit 1.0** veröffentlicht. Es folgten **SvelteKit 2** (Dezember 2023) und **SvelteKit 3** (Oktober 2026). SvelteKit brachte Svelte das, was Next.js React brachte —_routing_, SSR, _API endpoints_ und statische Generierung—, aber mit einem deutlich kleineren _bundle_.

Ebenso kürzte Mozilla 2020 die Finanzierung des Servo-Projekts, aber seine Technik überlebte: Teile seines Codes landeten im Gecko selbst, und aus diesem verstreuten Talent ging 2021 **Tauri** hervor, das Anti-Electron: ein Framework, das das Web auf den Desktop bringt, ohne ein ganzes Chromium mitzuschleppen, mit der nativen _webview_ des Systems und Rust für die Logik.

2021 kündigte **Jarred Sumner** **Bun** an, ein in _Zig_ geschriebenes JavaScript-_runtime_, das alles-in-einem versprach: _runtime_, _bundler_, _transpiler_ und _package manager_. Das Geschwindigkeitsversprechen war radikal: schnellerer Start als Node.js, schnellere Paketinstallation als npm und nativer Support für TypeScript und JSX ohne Konfiguration. Version **1.0** kam im September 2023. Es ersetzte Node.js nicht über Nacht, aber es bewies, dass das Ökosystem einfacher und schneller sein konnte.

Im Juni 2021 veröffentlichten **Fred K. Schott** und das _Snowpack_-Team Version 0.1 von **Astro**, mit Version **1.0** im August 2022. Der Vorschlag war gewagt: _Islands Architecture_, bei der jede interaktive Komponente eine unabhängige „Insel" ist, die nur bei Bedarf geladen wird, und standardmäßig null JavaScript auf der restlichen Seite. In einer Welt, in der eine Blogseite Megabytes an JavaScript herunterladen konnte, um statischen Text anzuzeigen, war Astro eine Rückkehr zur Simplizität, ohne auf Interaktivität dort zu verzichten, wo sie nötig war.
