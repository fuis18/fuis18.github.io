---
title: "El bloat de la web"
description: "Abre el blog de notas, escribe en html, ábrelo en el navegador, tu página web, un shot de dopamina donde comenzó la pasión de muchos."
date: 2026-12-19
tags: ["javascript", "frameworks", "historia"]
---

## El servidor entra en escena

En diciembre de 1996, Microsoft lanzó **Classic ASP** (_Active Server Pages_) como parte de _Internet Information Services_ 3.0. Permitía mezclar código de servidor, principalmente _VBScript_ o _JScript_, directamente dentro de archivos `.asp` junto con el HTML. Era rápido de escribir para páginas dinámicas sencillas, pero en proyectos grandes el código se mezclaba con la vista y volvía difícil de mantener. La idea, sin embargo, caló: la web podía generar contenido al vuelo.

El 12 de mayo de 1998 se publicó **CSS2**, la especificación que intentó traer orden al caos del diseño web. Trajo posicionamiento, medios paginados y el modelo de _table layout_: usar `display: table` y `table-cell` para lograr estructuras visuales complejas que CSS no podía ofrecer de otra forma. Durante años, los desarrolladores aprovecharon esa solución pragmática pero semánticamente dudosa, maquetando sitios enteros con cajas que fingían ser tablas.

En 2001, **Douglas Crockford** extrajo del propio JavaScript un formato de intercambio de datos que llamó **JSON**. Frente al pesado XML, con sus etiquetas de apertura y cierre y su verbosidad, JSON era ligero, legible y trivial de _parsear_. Empezó como una alternativa menor, casi anecdótica, pero terminaría convertirse en el lenguaje de facto para toda comunicación entre cliente y servidor.

En enero de 2002, Microsoft lanzó **ASP.NET 1.0** con **ASPX** (_Web Forms_). Cambió el enfoque hacia una programación más estructurada y orientada a objetos, con lenguajes como _C#_ o _VB.NET_, separando en parte la lógica del _code-behind_ y simulando un modelo de eventos parecido al de las aplicaciones de escritorio sobre el navegador. Era potente, pero también opaco: el desarrollador no controlaba del todo el HTML que se generaba, y el _ViewState_, ese campo oculto que crecía sin control, se volvería legendario.

## La web se vuelve dinámica

En 2003, **Matt Mullenweg** y Mike Little lanzaron **WordPress**, un sistema de gestión de contenidos gratuito basado en **PHP** que cualquier persona podía instalar con una base de datos y unos clics. PHP existía desde 1994, pero WordPress lo popularizó como el lenguaje de la web amateur: barato, omnipresente en los _hostings_ compartidos, y con una curva de aprendizaje tan baja que cualquiera podía tener su blog funcionando en una tarde. La democratización de la publicación tenía precio: un ecosistema de plugins y temas donde la calidad variaba salvajemente.

En 2005, el término **AJAX** fue acuñado para describir una técnica que ya existía pero que nadie había nombrado: intercambiar datos con el servidor en segundo plano, sin recargar la página. _Gmail_ (2004) y _Google Maps_ (2005) habían demostrado lo que era posible, pero fue darle un nombre lo que permitió a la industria adoptarlo masivamente. La web dejó de ser una colección de páginas y empezó a ser una colección de aplicaciones.

En 2006, **John Resig** presentó **jQuery**, una biblioteca que envolvía las diferencias entre navegadores detrás de una sintaxis mínima y elegante. En una era donde Internet Explorer y Firefox interpretaban el DOM de maneras sutilmente incompatibles, jQuery era un salvavidas. Fue un éxito inmediato, llegó a estar presente en la mayoría de las webs más visitadas del mundo, y su imperio duró hasta que los propios navegadores, obligados a mejorar, estandarizaron lo que ella parcheaba.

En 2008, junto con Chrome, Google introdujo **Chrome DevTools**, un conjunto de herramientas de diagnóstico integradas en el navegador que, con el tiempo, se convertiría en el laboratorio más completo para entender el rendimiento web.

## JavaScript se expande

En 2009, **Miško Hevery** y **Adam Abrons** crearon **AngularJS**, y Google lo lanzó oficialmente con su versión 1.0 en octubre de 2010. Fue el inicio de los grandes frameworks SPA (_single-page applications_): una forma de construir aplicaciones web donde toda la lógica vivía en el cliente, el servidor solo enviaba datos, y la página nunca se recargaba. AngularJS trajo _data binding_ bidireccional, inyección de dependencias y una opinión fuerte sobre cómo estructurar una _app_. El precio: una curva de aprendizaje pronunciada y un modelo mental que pocos dominaban del todo.

Ese mismo 2009, **Ryan Dahl** extrajo el motor V8 de Chrome para crear **Node.js**: JavaScript corriendo directamente sobre el sistema operativo, sin páginas de por medio, con entradas y salidas asíncronas ideales para servidores web. La promesa era audaz: un mismo lenguaje para el cliente y el servidor. Node.js no solo funcionó, sino que abrió la puerta a un ecosistema entero de herramientas de desarrollo construidas en JavaScript.

La **EFF** (Electronic Frontier Foundation) lanzó **Panopticlick** en enero de 2010, el primer estudio que demostraba que el _fingerprinting_ era viable: la mayoría de navegadores podían identificarse de forma única sin cookies. Pero en ese momento era "una amenaza mayormente teórica", en palabras de la propia EFF en 2018.

El 22 de mayo de 2010, **TJ Holowaychuk** publicó la versión 0.0.1 de **Express**, un framework minimalista para construir aplicaciones web sobre Node.js. Express no imponía estructura ni convenciones: daba rutas, _middleware_ y poco más. Esa minimalidad fue su virtud y su maldición: permitía empezar en minutos, pero en proyectos grandes cada equipo acababa inventando su propia arquitectura. Su versión 1.0 llegó en noviembre de 2010.

También en 2010 nació **npm**, el gestor de paquetes de Node.js. La idea era simple: cualquier desarrollador podía publicar un módulo reutilizable con un comando, y cualquier otro podía instalarlo con otro. La barrera de entrada era tan baja que el registro creció exponencialmente: de unos cientos de paquetes a más de un millón en menos de una década. Esa democracia trajo innovación rápida… y también _left-pad_, un paquete de once líneas que en 2016 rompió media internet al ser retirado.

A mediados de 2010, **Flexbox** empezó a consolidarse como la respuesta al problema más viejo de CSS: el _layout_. Después de años de usar _floats_, tablas y _hacks_ para centrar un `div` verticalmente, Flexbox trajo un modelo de caja flexible que hacía lo que el desarrollador quería con una propiedad. La adopción fue lenta —los navegadores tardaron años en alinearse—, pero cuando llegó, mató de un golpe a media docena de _workarounds_.

El 30 de septiembre de 2010, Google publicó **WebP**, un formato de imagen diseñado para producir archivos más pequeños que JPEG y PNG a calidad equivalente. En una web cada vez más visual, ahorrar ancho de banda era importante. El problema: los navegadores de la competencia tardaron años en adoptarlo. Safari no lo soportó hasta 2020, y fue solo a finales de 2018, cuando Firefox y Edge lo añadieron, que WebP dejó de ser un experimento de Google y empezó a ser una opción real.

## Frameworks, tipado y el descubrimiento del fingerprinting

En junio de 2011, **Taylor Otwell** lanzó **Laravel**, un framework de PHP que adoptó la filosofía de Ruby on Rails: convención sobre configuración, sintaxis expresiva, y herramientas para todo. Frente al caos del PHP nativo y la verbosidad de frameworks anteriores, Laravel ofreció orden y elegancia. Se convirtió rápidamente en el framework PHP dominante, y su ecosistema —_Homestead_, _Vapor_, _Nova_— creció hasta convertirlo en casi una plataforma completa.

El 1 de octubre de 2012, Microsoft publicó **TypeScript 0.8**, tras cerca de dos años de desarrollo interno bajo la dirección de **Anders Hejlsberg**. La idea era añadir tipos estáticos a JavaScript sin cambiar su sintaxis base: un superconjunto que compilaba a JavaScript plano. En un principio fue visto con escepticismo, pero la promesa de detectar errores antes de ejecutar el código ganó terreno. Su versión **1.0** llegó en abril de 2014, y para 2020 era prácticamente el estándar de facto en cualquier proyecto serio.

En 2013, Facebook abrió **React**, su biblioteca para construir interfaces declarativas donde el programador describe _qué_ debe verse y React calcula _cómo_ dibujarlo. La idea radical era el _virtual DOM_: una copia en memoria del árbol de elementos que React comparaba con la versión anterior para aplicar solo los cambios mínimos. La sintaxis JSX —HTML dentro de JavaScript— escandalizó a muchos, pero la promesa de rendimiento y la composición de componentes ganaron. React no era un framework completo, sino una biblioteca de vista, pero su filosofía reorientó toda la industria.

Y también en ese año, **Evan You** empezó a desarrollar **Vue.js** tras trabajar con AngularJS en Google. Su objetivo era tomar lo mejor de Angular y dejar atrás lo que consideraba excesivo. El primer lanzamiento público fue en febrero de 2014. Vue se diferenció por su curva de aprendizaje suave —se podía empezar con un _script tag_— y por ser progresivo: un proyecto pequeño podía usar solo el núcleo, y crecer hacia un framework completo si era necesario.

En febrero de 2014, **Webpack** llegó a su versión 1.0. Era un _module bundler_: tomaba los cientos de archivos de un proyecto moderno —JavaScript, CSS, imágenes, fuentes— y los empaquetaba en archivos optimizados para el navegador. Webpack resolvió un problema real, pero su configuración —un archivo `webpack.config.js` que podía crecer a cientos de líneas— se volvió proverbial por su complejidad. Durante años, configurar Webpack fue uno de los ritos de pasaje más temidos del desarrollo web.

También en 2014, investigadores de **Princeton** y **KU Leuven** descubrieron **canvas fingerprinting** desplegado masivamente: lo encontraron en **5.542 de las 100.000 webs más visitadas** (5,5 %). Fue julio de 2014 y tuvo cobertura mediática amplia. Ese fue el momento en que la técnica dejó de ser teórica y se volvió visible.

## La web se llena: escritorio, anuncios y bloat

En enero de 2015, Facebook publicó **React Native**, una extensión de React que llevaba el mismo modelo declarativo más allá del navegador: el mismo código mental, pero renderizando vistas nativas de iOS y Android en lugar de HTML. La promesa era la vieja utopía de la web universal adaptada al móvil: escribir una aplicación que corriera en cualquier plataforma con diseño nativo. React Native no eliminó la necesidad de código específico por plataforma, pero sí permitió a miles de equipos compartir lógica entre _web_, iOS y Android, y se convirtió en el puente definitivo entre el ecosistema React y el mundo móvil.

En julio de 2015, junto con Windows 10, Microsoft introdujo el control **WebView** basado en **EdgeHTML** (el motor de la primera versión de Edge). Era el sucesor del viejo control _WebBrowser_ basado en Trident (Internet Explorer), y por primera vez permitía a las aplicaciones de Windows mostrar contenido web con un motor moderno.

Ese mismo 2015, la EFF lanzó **Panopticlick 2.0** (diciembre), y el peso medio de una página web creció un **16 %**, hasta **2.262 KB**. El _bloat_ publicitario ya era imposible de ignorar. La tendencia no hizo más que empeorar: en diez años, la página mediana de escritorio aumentó un **120 %** (~1,4 MB más).

En 2016, GitHub renombró _Atom Shell_ como **Electron**, tras su lanzamiento inicial en 2013. Electron unía Chromium con Node.js para crear aplicaciones de escritorio: la misma base de código que corría en el navegador podía ahora correr como aplicación nativa de Windows, Mac o Linux. _Visual Studio Code_, _Slack_, _Discord_ y _WhatsApp Desktop_ son, por dentro, páginas web con llaves del sistema. El precio: cada _app_ carga su propio Chromium y pesa cientos de megas. Para miles de equipos fue el atajo definitivo, pero para los usuarios fue otra capa de _bloat_.

En septiembre, Google lanzó **Angular 2**, una reescritura completa basada en TypeScript. No era una evolución de AngularJS: era un framework distinto, incompatible con su predecesor. El cambio fue traumático para la comunidad, pero el resultado fue una arquitectura más robusta, orientada a componentes, con un sistema de plantillas más potente y rendimiento significativamente mejorado. Angular 2+ se convertiría en el favorito del _enterprise_, donde la estructura y las opiniones fuertes eran una virtud.

El 25 de octubre de 2016, **Guillermo Rauch** y el equipo de **ZEIT** (hoy **Vercel**) lanzaron **Next.js**. Su propuesta devolvió el renderizado del lado del servidor (SSR) al ecosistema React: en lugar de enviar una página vacía y dejar que JavaScript llenara todo en el cliente, Next.js generaba HTML en el servidor y lo hidrataba después. Era mejor para SEO y para la percepción de velocidad. Next.js también trajo _routing_ por convención, _API routes_ y, más tarde, generación estática. Se convirtió en el framework por defecto para aplicaciones React serias.

A finales de noviembre de 2016, **Rich Harris** presentó **Svelte**. El concepto se anunció el 26 de noviembre y la versión 1.0 salió apenas tres días después, el 29 de noviembre. La idea radical era compilar los componentes a JavaScript plano en tiempo de _build_, eliminando la necesidad de un _virtual DOM_ en tiempo de ejecución: el framework desaparecía del _bundle_ final. Ese enfoque ganó tracción real con **Svelte 3** (abril de 2019), que simplificó drásticamente la reactividad, y siguió evolucionando con **Svelte 4** (junio de 2023) y **Svelte 5** (octubre de 2024), que introdujo _runes_ como nuevo modelo de reactividad.

En 2017, Chrome DevTools incorporó dos funciones que cambiaron la conversación sobre el _bloat_: _Coverage_, que identificaba qué JavaScript y CSS nunca se usaba; y _Lighthouse_, que auditaba rendimiento, accesibilidad y SEO en un solo informe. Junto con el panel _Network_, que mostraba cada petición con su peso y tiempo, DevTools convirtió el _bloat_ —invisible para el usuario— en algo medible, localizable y, finalmente, atacable.

En junio de 2018, **Ryan Dahl**, el creador original de Node.js, dio una charla titulada _"10 Things I Regret About Node.js"_. En ella, explicaba los errores de diseño que nueve años de uso masivo habían revelado. Su respuesta fue **Deno**, anunciado ese mismo día. Deno prometía seguridad por defecto —sin acceso a archivos ni red sin permiso explícito—, TypeScript nativo y un sistema de módulos basado en URLs en lugar del registro centralizado de npm. Su versión **1.0** llegó el 13 de mayo de 2020, pero la adopción fue lenta: el ecosistema de Node.js era ya demasiado grande para abandonarlo fácilmente.

A finales de 2018, **Firefox** y **Edge** añadieron soporte para **WebP**, ocho años después de su lanzamiento. Con Safari resistiendo hasta 2020, fue solo entonces que WebP se convirtió en un formato utilizable universalmente. El retraso ilustra un problema recurrente de la web: los estándares pueden ser técnicos, pero su adopción depende de decisiones empresariales y rivalidades que nada tienen que ver con la calidad.

## Hacia una web más ligera

Tras anunciar en diciembre de 2018 que Edge migraría a Chromium, Microsoft presentó **WebView2** en fase preliminar en 2019 y lo lanzó de forma general (GA) en noviembre de 2020. WebView2 reemplazó al viejo control EdgeHTML y trajo el motor de Chromium al escritorio de Windows. A diferencia de Electron, WebView2 usa el Chromium instalado en el sistema en lugar de empaquetar el suyo, lo que reduce drásticamente el peso de las _apps_.

Hacia 2020, **Evan You**, el creador de Vue.js, lanzó **Vite**, una alternativa a Webpack que aprovechaba los _ES modules_ nativos del navegador para servir código sin empaquetar durante el desarrollo. El resultado: un servidor de desarrollo que arrancaba en milisegundos, sin importar el tamaño del proyecto, y _Hot Module Replacement_ instantáneo. Vite no eliminó el _bundling_ para producción, pero sí desterró la espera de minutos cada vez que cambiabas un archivo.

En octubre de 2020 se anunció **SvelteKit**, el _meta-framework_ _full-stack_ oficial de Svelte, como sucesor de _Sapper_ (anunciado a finales de 2017). Entró en beta pública en marzo de 2021 y, tras dos años de desarrollo, **SvelteKit 1.0** se lanzó el 14 de diciembre de 2022. Le siguieron **SvelteKit 2** (diciembre de 2023) y **SvelteKit 3** (octubre de 2026). SvelteKit trajo a Svelte lo que Next.js trajo a React —_routing_, SSR, _API endpoints_ y generación estática—, pero con un _bundle_ significativamente más pequeño.

Así mismo, en 2020 Mozilla recortó la financiación del proyecto Servo, pero su tecnología sobrevivió: partes de su código acabaron en el propio Gecko, y de aquel talento disperso nació en 2021 **Tauri**, el anti-Electron: un framework que lleva la web al escritorio sin arrastrar un Chromium entero, usando la _webview_ nativa del sistema y Rust para la lógica.

En 2021, **Jarred Sumner** anunció **Bun**, un _runtime_ de JavaScript escrito en _Zig_ que prometía ser todo en uno: _runtime_, _bundler_, _transpiler_ y _package manager_. La promesa de velocidad era radical: arranque más rápido que Node.js, instalación de paquetes más rápida que npm, y soporte nativo para TypeScript y JSX sin configuración. Su versión **1.0** llegó en septiembre de 2023. No sustituyó a Node.js de la noche a la mañana, pero demostró que el ecosistema podía ser más simple y más veloz.

En junio de 2021, **Fred K. Schott** y el equipo de _Snowpack_ lanzaron la versión 0.1 de **Astro**, con su versión **1.0** llegando en agosto de 2022. La propuesta era audaz: _Islands Architecture_, donde cada componente interactivo es una "isla" independiente que se carga solo si es necesaria, y cero JavaScript por defecto en el resto de la página. En un mundo donde una página de blog podía descargar megabytes de JavaScript para mostrar texto estático, Astro fue un retorno a la simplicidad sin renunciar a la interactividad donde hiciera falta.
