---
title: "Treinta nombres en una noche: por qué una filtración de The Gentlemen no significa que treinta empresas cayeron en una noche"
date: "2026-12-18"
category: "Ransomware"
slug: "treinta-nombres-en-una-noche-gentlemen"
summary: "Entre el 12 y el 16 de diciembre el grupo de ransomware The Gentlemen añadió unas treinta organizaciones a su sitio de filtraciones, entre ellas la minera brasileña Vale, la cementera mexicana Cemex, el operador estadounidense de centros de datos Digital Realty, y dos nombres que importan a los lectores del Golfo: la naviera saudí Bahri y la desarrolladora saudí de energía y desalinización ACWA Power."
cover: "/assets/covers/treinta-nombres-en-una-noche-gentlemen.webp"
tags: ["Tecnología", "Ransomware"]
---

Entre el 12 y el 16 de diciembre el grupo de ransomware The Gentlemen añadió unas treinta organizaciones a su sitio de filtraciones, entre ellas la minera brasileña Vale, la cementera mexicana Cemex, el operador estadounidense de centros de datos Digital Realty, y dos nombres que importan a los lectores del Golfo: la naviera saudí Bahri y la desarrolladora saudí de energía y desalinización ACWA Power. El recuento publicado por Wasteland, apoyado en rastreadores como ransomware.live y BreachNews, describe lo ocurrido como una sola ola. Los detalles dicen algo distinto de lo que sugiere esa palabra.

Ransomware.live registró 31 nuevas entradas de Gentlemen en ocho minutos, entre las 7:35 y las 7:43 de la tarde del 16 de diciembre hora del Este, según BreachNews. Esos ocho minutos son cuando el rastreador recogió las publicaciones, no cuando la banda las publicó. Las fechas del propio sitio de filtraciones son anteriores: la mayoría de los nombres grandes aparecieron en unas cuatro horas de la tarde del 14 de diciembre, entre las 5:36 y las 9:20, el resto se repartió entre el 12 y el 16 de diciembre, y dos entradas llevan fecha del 11 de diciembre.

Esa pequeña diferencia de fechas es el punto. Lo que ocurrió no fueron treinta brechas en una noche sino un anuncio de brechas, algunas ocurridas días o semanas antes, publicadas en una ventana corta. El grupo controla el momento del anuncio, no el momento de la intrusión.

Todas las cifras de este caso vienen del propio grupo. Vale: 671.938 archivos, 1,1 terabytes. Cemex: 3,9 millones de «archivos críticos», sin tamaño en bytes. Digital Realty: 1,1 terabytes. Bahri: 1,1 terabytes. SAS Institute: 487.748 archivos, 662 gigabytes. Coca-Cola Beverages Florida: 375 gigabytes. ACWA Power: 351 gigabytes. Ninguna de las empresas nombradas ha hecho una declaración pública que confirme el incidente, ninguna presentación regulatoria ata a ninguna de ellas con el grupo, y nadie había verificado de forma independiente los datos robados cuando se publicó esto.

Algunos nombres necesitan corrección. Una entrada bajo «Coca-Cola» resulta ser Coca-Cola Beverages Florida, un embotellador independiente y no la matriz. Athene Holding presentó un formulario ante la SEC con fecha de evento el 14 de diciembre, pero la portada no menciona un incidente cibernético ni al grupo, y la empresa no estaba entre los nombres publicados.

Tres razones, todas legibles desde la lógica de la extorsión. La primera es la presión. Cuando un consejo ve aparecer treinta nombres el mismo día, la pregunta que se hace no es «¿estamos comprometidos?» sino «¿cuánto tiempo tenemos antes de estar en la lista?». Una tanda hace que un incidente parezca una ola, y una ola crea la sensación de que resistir es inútil.

La segunda es la cobertura. Treinta nombres en un día producen más titulares que un nombre en treinta días, y el grupo sabe que la cobertura es parte de la presión sobre las empresas.

La tercera es la estructura del negocio. The Gentlemen opera como ransomware como servicio, con afiliados independientes que ejecutan ataques y comparten el rescate. Los afiliados trabajan en paralelo y entregan resultados a una plataforma central, que los publica seguidos. Los rastreadores dicen que el grupo ha atacado a más de 1.200 organizaciones desde que apareció en septiembre de 2025, y que Microsoft lo sigue como Storm-2697.

La aparición de Bahri y ACWA Power merece atención, porque ambas cotizan en la bolsa saudí, y revelar un incidente cibernético material no es una decisión de la dirección sino una obligación regulatoria. Una empresa cotizada ante una afirmación así tiene tres preguntas a la vez: ¿es el incidente bastante material para exigir revelación inmediata? ¿Qué dice a los inversores antes de que termine la investigación? ¿Y quién es responsable de evaluar la afirmación misma?

Digital Realty tampoco es un nombre cualquiera: opera centros de datos. Cuando se dice que un operador de centros de datos fue vulnerado, la pregunta no es solo por sus datos sino por los de los inquilinos que pusieron sus servidores en sus salas. Ese tipo de riesgo no aparece en una línea de prensa sobre operaciones que continúan.

El 10 de diciembre Nvidia dijo que la mayor parte de lo que publicó The Gentlemen era información técnica «procedente del entorno de un proveedor externo», y que no tenía indicios de que los atacantes tuvieran datos de clientes o empleados, según Reuters y The Register citando a un portavoz. Ese ejemplo enseña una lección importante: la afirmación de un grupo puede ser en parte cierta y engañosa a la vez. La empresa no negó que sus archivos hubieran salido; dijo que venían del entorno de un proveedor. La pregunta correcta antes de cualquier listado no es por tanto «¿fuimos vulnerados?» sino «¿qué datos, de qué sistema y de qué proveedor?».

Cuatro marcadores separan una afirmación de un incidente. El primero es la existencia de muestras, un árbol de archivos o un archivo verificable; su ausencia significa presión, no prueba. El segundo es una medida de tamaño con sentido: 1,1 terabytes no dice nada del contenido, y «3,9 millones de archivos críticos» no es una unidad. El tercero es una presentación regulatoria o una declaración oficial de la empresa. El cuarto es la verificación independiente por una firma de análisis.

En este caso, al momento de escribir, a la mayoría de los nombres les faltan los cuatro. Eso no hace falso el incidente. Significa que lo que existe hoy es la afirmación de una organización criminal, y debe leerse como tal.

Primero, no negocies sobre la base de una afirmación no verificada. Segundo, examina los sistemas que podrían ser el origen de los datos descritos, empezando por el entorno del proveedor y no solo por la red interna. Tercero, prueba de verdad la restauración, porque el error más repetido en estos incidentes es descubrir que la copia de seguridad no funciona el día que se necesita. Cuarto, prepara una declaración de divulgación que diga lo que sabes y lo que no, porque el silencio en un caso así se lee como una admisión.

La ola no es el fin del mundo, pero es una prueba de una cosa: ¿sabe tu organización, hoy y antes de cualquier listado, qué datos tiene, dónde están y quién puede llegar a ellos? Quien no sepa la respuesta la aprenderá de un sitio de filtraciones.

Más en este sitio: la Protección Avanzada de Google, el Redmi Note 18 y el intento ruso contra cuentas de Signal.

También en árabe: النسخة العربية · y en inglés: English version.
