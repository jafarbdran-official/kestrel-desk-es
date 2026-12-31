---
title: "ZeroTier: un zero-day en una plataforma antigua pudo poner las claves de red de los clientes en manos de un atacante"
date: "2026-12-31T23:05:30+03:00"
category: "ثغرات وبرمجيات"
slug: "zerotier-controller-keys-breach-recreate-networks"
summary: "ZeroTier, proveedor de redes virtuales, informó de que detectó acceso no autorizado a sus sistemas el 21 de diciembre, que las conclusiones preliminares sitúan el acceso entre el 18 y el 22 de diciembre y que abarcó su red interna, bases de datos y datos de facturación limitados,"
cover: "/assets/covers/zerotier-controller-keys-breach-recreate-networks.webp"
tags: ["ZeroTier", "redes virtuales", "claves de controlador", "zero-day", "acceso no autorizado", "infraestructura", "doble factor"]
---

ZeroTier, proveedor de redes virtuales, informó de que detectó acceso no autorizado a sus sistemas el 21 de diciembre, que las conclusiones preliminares sitúan el acceso entre el 18 y el 22 de diciembre y que abarcó su red interna, bases de datos y datos de facturación limitados, y posiblemente repositorios de código. En su actualización del 26 de diciembre dijo que el análisis inicial de la causa apunta a una vulnerabilidad zero-day desconocida hasta entonces en la base de código de Legacy Central, y que ya la ha corregido.

La empresa añadió que rotó todas las credenciales y claves de seguridad, desplegó servidores nuevos, aumentó la monitorización y trabaja con especialistas forenses externos y con las autoridades. The Hacker News publicó los detalles el 31 de diciembre, y SC Media y CyberInsider publicaron reportajes el 28 y el 25 de diciembre.

La frase más importante del comunicado es la que habla de las claves. La empresa dijo que determinó durante la investigación que el atacante «podría haber accedido» a las claves de los controladores alojados en ZeroTier, que no puede confirmar si se accedió a ellas, que no tiene evidencia de que ocurriera y que vigila indicadores. Esa formulación debe leerse despacio: no es una negación ni una confirmación, sino la admisión de que la llave estaba al alcance.

¿Por qué importa tanto esa llave? En una red ZeroTier, el controlador es la autoridad que decide qué dispositivo es admitido. Tener la clave del controlador significa poder modificar la configuración de la red de un cliente y añadirle un dispositivo no autorizado. El atacante no necesita, por tanto, romper el cortafuegos del cliente, solo inscribir un dispositivo en una red en la que todos dentro ya confían.

Por eso la empresa pidió a los clientes recrear sus redes y migrar todos los dispositivos, restablecer la configuración de doble factor y volver a inscribirse, y vigilar las cuentas en busca de dispositivos, administradores o ajustes desconocidos. La razón técnica es que el identificador de una red no se puede cambiar: no hay forma de renovar la clave de una red existente, así que el único camino es crear una nueva con los mismos ajustes y mover los dispositivos. La empresa elevó los límites de redes para que se puedan ejecutar la antigua y la nueva en paralelo durante la migración.

Las distinciones que trazó la empresa también importan, porque delimitan el daño. Sus servidores raíz alojados no se vieron afectados porque se gestionan por separado. Los controladores autoalojados no se vieron afectados porque sus claves nunca estuvieron en manos de ZeroTier. El tráfico que atraviesa las redes está cifrado de extremo a extremo y la empresa no puede leerlo. El software y el protocolo ZeroTier One no se vieron afectados, de modo que no fue un ataque a la cadena de suministro del código. Lo que pudo filtrarse no es el contenido de las comunicaciones sino la pertenencia a la red.

Esa es la diferencia que el lector debe retener: en muchos incidentes el peligro es que se lean datos, mientras que aquí el peligro es que se admita un dispositivo nuevo en una red interna. Un dispositivo admitido no lee necesariamente lo que cruza la red, pero puede alcanzar los servicios que confían en ella: paneles de administración, servidores de archivos, sistemas de cámaras, controladores industriales, porque esos sistemas no preguntan quién eres sino de qué red vienes.

La condición técnica merece una pausa: el fallo no estaba en el protocolo ni en el cifrado, sino en la base de código «antigua» de una plataforma web. La capa que llevó al atacante hasta las claves fue una página vieja que ni se actualizó ni se retiró, mientras toda la atención estaba en el producto moderno. El patrón se repite: los sistemas que «ya nadie usa» siguen conectados, desaparecen del inventario y siguen siendo la entrada.

¿Quién está realmente expuesto? No cualquiera que usara la red una vez, sino toda organización que depende de controladores alojados como tejido de conectividad permanente: oficinas pequeñas que unen sucursales, proveedores de servicios que gestionan redes de varios clientes y, posiblemente, enlaces entre sistemas de operación o de vigilancia. Quien cree estar a salvo es quien dice que su tráfico está cifrado, lo cual es cierto, pero olvida que el cifrado protege el contenido, no la pertenencia.

La decisión del defensor empieza por clasificar lo que tiene. Si la red une paneles de administración o dispositivos de operación, el controlador no es un servicio administrativo sino la llave de todo lo que hay en la red, y debe tratarse así. Los pasos prácticos: inventariar redes y dispositivos, crear redes nuevas y mover los dispositivos en lugar de solo cambiar una contraseña, reinscribir el doble factor y revisar los registros de pertenencia en busca de dispositivos que aparecieron entre el 18 y el 22 de diciembre y hoy ya no están.

Hay una pregunta más profunda que resolver antes del próximo incidente: ¿debe la llave de su red estar en manos de otro? La empresa dice que los controladores autoalojados no se vieron afectados porque las claves nunca estuvieron con ella. Eso convierte el alojamiento en una decisión de seguridad y no de comodidad, y quien conecta sistemas sensibles por una red alojada acepta que la raíz de confianza quede fuera de sus muros. Está bien si la decisión es consciente; el riesgo está en tomarla sin saberlo.

La lección que se repite en cada incidente de este tipo: cuando un proveedor dice que «no puede confirmar» que sus claves fueran robadas, la respuesta correcta no es esperar la confirmación sino actuar sobre la posibilidad. Una llave que puede estar en manos ajenas ya no es su llave.
