---
title: "La falla IIS2Bleed: una lectura de memoria parece menor hasta que aparece una clave de cifrado dentro"
date: "2026-12-18"
category: "Vulnerabilidades"
slug: "la-falla-iis2bleed-una-lectura-de-memoria-parece-menor"
summary: "El 16 de diciembre Microsoft actualizó su aviso sobre una falla en el controlador HTTP.sys dentro del núcleo de Windows para decir que tenía «evidencia fiable» de explotación en esa fecha. La falla se sigue como CVE-2026-145705 y se conoce como IIS2Bleed, tiene una puntuación de 7,5 y se había corregido en la entrega de Patch Tuesday de diciembre, según SecurityWeek."
cover: "/assets/covers/la-falla-iis2bleed-una-lectura-de-memoria-parece-menor.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

El 16 de diciembre Microsoft actualizó su aviso sobre una falla en el controlador HTTP.sys dentro del núcleo de Windows para decir que tenía «evidencia fiable» de explotación en esa fecha. La falla se sigue como CVE-2026-145705 y se conoce como IIS2Bleed, tiene una puntuación de 7,5 y se había corregido en la entrega de Patch Tuesday de diciembre, según SecurityWeek. El sitio también informó de que la Agencia de Ciberseguridad e Infraestructura de EE. UU. la añadió a su catálogo de vulnerabilidades explotadas conocidas y ordenó a las agencias federales parchear antes del 19 de diciembre.

En su clasificación técnica la falla es una lectura fuera de límites: el atacante lee memoria que no es suya, de forma remota y sin autenticación, desde un proceso que corre con más privilegios que los suyos. Esta clase de falla tiene una reputación engañosa. Se lee como «filtración de información» y por eso se coloca al final de la lista de prioridades, cuando en realidad es el robo de secretos. Lo que el atacante lee no es texto en tránsito sino el contenido de memoria de un servidor que corre una aplicación web.

Investigadores de HWG Sababa y Equixly, Pietro Foroni, Daniele Farronato y Alessio Dalla Piazza, dijeron que la falla permite filtrar machineKeys, la clave que IIS usa para firmar el estado de sesión, junto con cadenas de conexión a bases de datos, archivos en caché y contenido de páginas de otros usuarios. El 8 de diciembre publicaron detalles técnicos y una demostración funcional de explotación, según SecurityWeek.

La frase que eleva la falla de «moderada» a «grave» es esta: la clave filtrada es la que protege el objeto de estado que ASP.NET deserializa en cada solicitud. Quien tiene la clave puede fabricar estado correctamente firmado, y quien puede hacer eso puede llevar al servidor a deserializar datos de su elección, un camino que termina en ejecución remota de código. Una falla leída como lectura de memoria se convierte en el primer paso de una cadena que acaba en control total del servidor.

La causa técnica directa es más precisa que la palabra «error». Según la descripción de los investigadores, hay un conteo de rango obsoleto en HTTP.sys: tras descartar un rango insatisfacible, el controlador sigue usando el conteo original para construir la respuesta, así que la parte extra de la respuesta se extiende más allá del búfer del archivo hacia memoria adyacente. El error está en la contabilidad, no en la verificación de identidad, y por eso ni contraseña ni cortafuegos protegen.

La población expuesta no es todo servidor IIS sino las aplicaciones que usan HTTP.sys para servir tráfico HTTP/2 o HTTP/3 con procesamiento de rangos, es decir solicitudes que piden parte de un archivo. Esa es justo la función que necesitan los sitios de medios, archivos e informes, y a menudo son puntos finales abiertos sin cuenta de usuario, porque su trabajo es entregar un archivo a cualquier visitante. Quien crea que su servidor está fuera de peligro porque no expone IIS al mundo debería hacerse una pregunta: ¿sirve archivos por rangos sobre HTTP/2?

La falla tiene un contexto que la hace más peligrosa de lo que parece. Apareció en las noticias junto a otras dos: CVE-2026-142748 en .NET Framework, conocida como NemesIIS, y CVE-2026-105519 en IIS, explotada como día cero. ConnectWise dijo que los atacantes empezaron a escanear servidores expuestos el 11 de diciembre, y Health-ISAC publicó ese mismo día un informe que menciona «un informe de miembro sobre explotación activa» de la falla. Según el sitio alemán heise, un gusano ya se propaga por NemesIIS.

Esa cronología significa que la ventana de exposición no se abrió el día en que salió el parche sino el día en que se publicó el exploit funcional, el 8 de diciembre. Quien parcheó el Patch Tuesday quedó protegido de la explotación que siguió; quien parcheó después del 16 de diciembre dejó la puerta abierta al menos ocho días a una herramienta publicada, y a un escaneo que empezó el día 11.

La decisión que necesita un administrador de sistemas no termina en el parche. El primer paso es parchear de inmediato, y las agencias federales están obligadas a hacerlo antes del 19. El segundo paso importa más: tratar todo secreto que pasó por la memoria de ese servidor como expuesto, empezando por las machineKeys. Rotar la machineKey invalida todo el estado de sesión existente, una medida molesta porque expulsa a los usuarios, y por eso suele posponerse, que es exactamente con lo que cuenta un atacante.

El tercer paso es buscar en los registros la cadena: solicitudes con cabeceras de rango extrañas o solapadas, luego solicitudes posteriores con estado correctamente firmado que la aplicación no creó, luego actividad inusual del proceso del servicio web. El cuarto es restringir el acceso del servidor a redes de confianza donde sea posible, porque la falla se explota de forma remota sin cuenta.

Para quien no puede parchear de inmediato, la alternativa que citó SecurityWeek es desactivar HTTP/2 y HTTP/3 en HTTP.sys, con una advertencia explícita: las aplicaciones que dependen de esos protocolos dejarán de funcionar. Es una decisión real de ingeniería y no una solución mágica, porque cambia exposición por caída, y la decisión corresponde a quien sabe qué servicio corre sobre qué protocolo.

La puntuación merece una pausa. Un 7,5 se califica «alta» y no «crítica», y sin embargo la CISA la incluyó y exigió parchear en dos días. La razón es que la puntuación mide el impacto de la falla en sí, no su impacto dentro de una cadena. Una falla que entrega una clave abre otras puertas, y su efecto no se mide por lo que hace sino por lo que otros hacen a causa de ella. Es una debilidad permanente de los sistemas de puntuación que se leen como si fueran decisiones.

Lo que sigue siendo desconocido debe decirse: cuántos servidores fueron realmente explotados, si la clave robada se usó para ejecutar código antes del parche y quién está detrás de la explotación. Microsoft no ha publicado indicadores detallados, y la CISA no dijo nada sobre la identidad de los atacantes. Lo establecido es que una falla de lectura en el núcleo de un servicio web se convirtió en un camino a ejecución de código, y que el parche cerró el camino sin cerrar la posibilidad de que alguien ya lo recorriera.

Más en este sitio: el regreso de ZTE a Siria, la Protección Avanzada de Google y el cifrado resistente a la cuántica.

También en árabe: النسخة العربية · y en inglés: English version.
