---
title: "Bunnings y setenta mil registros: dos incidentes, dos sistemas y una sola causa raíz"
date: "2026-12-19"
category: "Tecnología"
slug: "bunnings-y-setenta-mil-registros-dos-incidentes-dos"
summary: "El 18 de diciembre, la cadena minorista Bunnings publicó una página de orientación para sus clientes y proveedores en la que dice que el 9 de diciembre identificó un acceso no autorizado a los registros de unos setenta mil clientes y proveedores, que el acceso llegó a través de una vulnerabilidad de sistema que afectaba a cuentas en sus sitios de Australia y Nueva Zelanda, en sus aplicaciones Retail y PowerPass y en…"
cover: "/assets/covers/bunnings-y-setenta-mil-registros-dos-incidentes-dos.webp"
tags: ["Tecnología"]
---

El 18 de diciembre, la cadena minorista Bunnings publicó una página de orientación para sus clientes y proveedores en la que dice que el 9 de diciembre identificó un acceso no autorizado a los registros de unos setenta mil clientes y proveedores, que el acceso llegó a través de una vulnerabilidad de sistema que afectaba a cuentas en sus sitios de Australia y Nueva Zelanda, en sus aplicaciones Retail y PowerPass y en sistemas limitados de proveedores, según el sitio neozelandés Stuff, que lo informó el día anterior.

La frase que merece una pausa en el comunicado no es el número sino lo que le sigue: la empresa dijo que su investigación identificó después «un acceso no autorizado adicional a información de clientes en nuestras plataformas de comercio electrónico», es decir sus webs, aplicaciones y Bunnings Marketplace, y que los dos incidentes «involucran sistemas distintos pero los une la misma causa raíz». Es una formulación precisa y debe leerse despacio, porque significa que lo golpeado no fue una aplicación sino algo compartido entre dos.

La diferencia entre los dos incidentes no es un detalle administrativo. El primero trata de registros de cuentas; el segundo, de información de clientes en plataformas que procesan pedidos. El primero tiene un número publicado; el segundo no tiene ninguno en el comunicado. Quien lea la historia como «setenta mil registros» lee la mitad del incidente, porque la otra mitad trata de gente que compró algo de verdad, y su número no se divulgó.

La empresa dijo que lo accedido fueron nombres, direcciones, correos electrónicos, teléfonos e información de pedidos, y que lo no accedido fueron contraseñas, fechas de nacimiento y datos de tarjetas. Esa frase es técnicamente cierta y prácticamente engañosa si se lee como tranquilidad. Quien tiene tu nombre, dirección, correo y teléfono y sabe qué compraste y cuándo tiene todo lo necesario para un mensaje de phishing convincente, porque un mensaje convincente no necesita tu contraseña: necesita parecer que viene de una tienda que conoces.

Por eso la parte más importante del comunicado parece administrativa: Bunnings nombró los dominios oficiales desde los que sale su correo y pidió a los clientes reenviar los mensajes sospechosos a una dirección de verificación dedicada. Esa medida es una admisión implícita de que el siguiente riesgo no es dinero sacado de una tarjeta sino la suplantación del minorista. Una empresa que sabe que sus datos están fuera sabe que el primer uso será en su propio nombre.

La condición técnica que hizo posibles los dos incidentes es el acceso a la capa de cuentas. La vulnerabilidad, tal como la describió la empresa, afectaba a «cuentas» en varios sitios y aplicaciones, no a una página de un sitio. De ahí viene la frase «misma causa raíz»: el sistema que decide quién entra y quién ve qué es el sistema compartido, y cuando se golpea, se golpea toda interfaz que depende de él, aunque el cliente vea sitios separados.

La decisión que necesita un responsable de seguridad en una empresa de comercio electrónico no es parchear la página afectada. El parche resuelve el primer incidente y deja la segunda pregunta: ¿qué cosa compartida permitió que una sola falla abriera dos sistemas? La respuesta suele ser una de tres: una capa central de autenticación, un servicio de integración entre sistemas o una cuenta de servicio con autoridad sobre ambos. Cada una exige una acción distinta, y ninguna se encuentra leyendo código en vez de inventariando conexiones.

La segunda decisión es la contención. La empresa dijo que «restringió el acceso a algunos sistemas, priorizando la seguridad sobre la disponibilidad del servicio», y que aumentó la vigilancia y revisó el acceso a sistemas. Esa frase debe leerse como indicador del tamaño de lo no divulgado: restringir el acceso a sistemas internos en plena temporada de compras tiene un coste operativo, y una empresa lo asume solo cuando juzga que el riesgo es mayor.

La tercera decisión es la notificación. La empresa dijo que informó a los reguladores de Australia y Nueva Zelanda y que contactó a los afectados. Esa es la parte que más importa a un cliente, más que el comunicado: si llegó un mensaje o no. Quien no recibió un mensaje no está necesariamente fuera del incidente; puede estar en la segunda mitad que no tiene número.

Un contexto regional convierte este incidente en parte de un patrón. Según Stuff, Woolworths había confirmado que sus servicios de compra en línea no volverían hasta el año nuevo, y había obtenido una orden judicial urgente en Australia tras afirmaciones de que datos robados de millones de clientes habían sido publicados en línea, afirmaciones que la empresa dijo no estaban verificadas. El sitio añadió que SkyCity y Crown Law trataban incidentes separados, y que el Centro Nacional de Ciberseguridad de Nueva Zelanda reportó unos 1.700 incidentes entre julio y septiembre, unos 600 más que el trimestre anterior.

Esa última cifra es la más importante de todo el contexto. Una empresa informa de setenta mil, otra espera a un tribunal y un centro nacional dice que los incidentes reportados casi se duplicaron en un solo trimestre: lo que aparece en las noticias es parte de un movimiento más amplio. Quien sigue un incidente lee un caso; quien sigue las cifras nacionales lee una tendencia.

El grupo que cree estar fuera de la cuenta es el proveedor. El comunicado de Bunnings menciona explícitamente «sistemas limitados de proveedores», lo que significa que una empresa pequeña que vende al minorista puede estar entre los registros sin saberlo, y sus datos comerciales pueden formar parte del incidente. A los proveedores no se les suele avisar como a los clientes, porque el aviso al consumidor está regulado por ley mientras el aviso a una empresa depende del contrato.

El momento merece una pausa. El anuncio llegó nueve días después de la primera detección, a mediados de diciembre, en pleno pico de la temporada de compras. El momento no es un detalle periodístico: una empresa que anuncia en el pico de la temporada sabe que el anuncio mismo le cuesta dinero, y que retrasarlo a enero sería más barato. Elegir anunciar ahora, mientras restringe el acceso a sistemas internos, es la parte que merece anotarse a su favor.

Lo que sigue siendo desconocido debe decirse: a cuántas personas cubrió el segundo incidente, si los datos de proveedores salieron realmente, quién está detrás de la falla y si fue explotación automatizada amplia o un ataque dirigido. Lo establecido es setenta mil registros en un primer incidente, un segundo incidente sin número, una sola causa raíz que los une, medidas de contención en el pico de la temporada, y un comunicado que da a los clientes lo que de verdad necesitan: cómo saber que un mensaje que llega en nombre del minorista no es suyo.

Más en este sitio: Quest Diagnostics y 2,45 millones, la campaña iraní contra expertos y las 22 fallas de CISA.

También en árabe: النسخة العربية · y en inglés: English version.
