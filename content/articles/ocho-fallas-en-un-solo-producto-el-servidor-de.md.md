---
title: "Ocho fallas en un solo producto: el servidor de comunicaciones unificadas se volvió un terreno de trabajo metódico"
date: "2026-12-19"
category: "Vulnerabilidades"
slug: "ocho-fallas-en-un-solo-producto-el-servidor-de"
summary: "El 18 de diciembre, la agencia de ciberseguridad estadounidense CISA añadió diez vulnerabilidades a su catálogo de vulnerabilidades explotadas en la práctica, ocho de ellas en un solo producto: MiCollab de Mitel, el servidor de comunicaciones unificadas que ofrece correo de voz, conferencias, directorio e integración con otros sistemas, según el anuncio de la agencia publicado ese mismo día."
cover: "/assets/covers/ocho-fallas-en-un-solo-producto-el-servidor-de.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

El 18 de diciembre, la agencia de ciberseguridad estadounidense CISA añadió diez vulnerabilidades a su catálogo de vulnerabilidades explotadas en la práctica, ocho de ellas en un solo producto: MiCollab de Mitel, el servidor de comunicaciones unificadas que ofrece correo de voz, conferencias, directorio e integración con otros sistemas, según el anuncio de la agencia publicado ese mismo día. Las dos restantes están en el complemento de copias de seguridad de Acronis para el entorno cPanel.

La distribución misma es la noticia. Las ocho no son vulnerabilidades parecidas en un solo lugar, sino repartidas por cuatro componentes: el servicio de conferencias de audio, web y vídeo, el correo de voz unificado, el servicio de cliente de MiCollab y la versión virtual de MiVoice. Cuando se añaden ocho vulnerabilidades de un producto en una sola tanda, la conclusión razonable no es que el producto sea necesariamente malo, sino que alguien trabaja sobre él con método: abre un componente, encuentra una falla, pasa al siguiente.

La vulnerabilidad que merece una pausa no es la inyección de comandos repetida, sino «credenciales incrustadas en el código». Según la descripción de CISA recogida en un resumen posterior, el servicio de conferencias lleva una cuenta de servicio integrada en el propio producto, lo que permite a un atacante sin autenticación acceder a las funciones de conferencia, crear y programar conferencias y acceder a sus metadatos. Eso significa que parchear puede no bastar: los datos incrustados en el código están en cada copia del producto, así que quien los conoció una vez los conoce en toda copia en la que no se hayan cambiado.

La diferencia entre «parchear» y «gestionar» aparece aquí con la mayor claridad. La inyección de comandos se cierra con una actualización, pero las credenciales incrustadas se cierran con actualización, rotación y revocación, y la rotación puede no bastar si la cuenta misma está incrustada en el producto. Por eso la organización que parcheó el día del anuncio puede estar a salvo de la explotación nueva, y no a salvo de la cuenta que el atacante conoció hace un año.

Hay otra vulnerabilidad que merece mención porque describe un estado de diseño y no un error de programación: «inicialización de un recurso con un valor por defecto inseguro» en el servicio de conferencias, que permite a un atacante sin autenticación ejecutar contenido malicioso preparado de antemano. Es decir, el producto, con su configuración por defecto, acepta algo que debería haber rechazado. Y la configuración por defecto es la que usa la mayoría de los clientes, porque no saben que existe otra.

Los plazos que puso la agencia revelan el orden del riesgo: las agencias federales deben cerrar las vulnerabilidades de Mitel el 21 de diciembre, tres días después del anuncio, y las dos de Acronis el 1 de enero. La diferencia entre dos plazos así no es arbitraria: el primero es para vulnerabilidades explotables de forma remota y sin cuenta en un aparato en el borde, y el segundo para vulnerabilidades que en su mayoría necesitan privilegio local.

El grupo que cree estar lejos es la organización que considera el servidor de comunicaciones «un sistema de teléfono» y no «un sistema de datos». Un producto de este tipo lleva registros de llamadas, correo de voz, directorios de empleados y a veces integraciones con el sistema de acceso a edificios o con una plataforma de colaboración. Y está en internet porque los empleados se conectan desde fuera. Es decir, por su función, un aparato en el borde que lleva datos internos.

La decisión que necesita el administrador se reduce a cinco pasos. El primero, determinar si el producto se usa de verdad y en qué versión, porque muchas organizaciones heredaron servidores de comunicaciones que el departamento de TI no sabe que siguen funcionando. El segundo, parchear antes del 21 donde sea posible, y si no lo es, sacar el aparato de internet o restringirlo, porque tres días no suelen bastar para un ciclo de cambio en una organización grande. El tercero, buscar el rastro de la cuenta incrustada: conferencias que nadie programó, usuarios que ningún equipo creó y accesos desde direcciones inesperadas. El cuarto, rotar todo secreto que pasó por el aparato. El quinto, leer el catálogo como señal sobre el producto y no sobre la vulnerabilidad: ocho fallas en una tanda significan que la revisión debe cubrir los cuatro componentes y no uno.

El lado de Acronis merece una pausa corta, porque muestra un límite importante del catálogo. El complemento donde están las dos fallas funciona dentro de un entorno de alojamiento compartido, y sus vulnerabilidades elevan privilegios locales. Según la actualización del Centro Canadiense de Ciberseguridad el mismo día, las versiones afectadas son anteriores a 1.9.3.1039. El problema es que estos complementos se instalan en servidores donde un proveedor aloja decenas de sitios, así que una vulnerabilidad local en un proveedor significa que un sitio comprometido puede alcanzar a sus vecinos.

La lección general es que el catálogo ya no es una lista de vulnerabilidades sino un mapa de productos. Quien lo lee entrada por entrada ve diez líneas; quien lo lee por producto ve dos mensajes: un servidor de comunicaciones que se revisa con método, y un complemento de copias de seguridad que se explota desde dentro de entornos compartidos. Una buena respuesta empieza por el segundo, porque reduce el número de líneas que leerá en la próxima tanda.

Lo que no se sabe: quién explota estas vulnerabilidades, si se han usado en ataques de rescate, y cuántos aparatos infectados hay en la región. Lo establecido es que una agencia de ciberseguridad grande vio evidencia de explotación de ocho vulnerabilidades en un solo producto, que una de ellas son credenciales incrustadas que una actualización sola no arregla, que el plazo era de tres días, y que muchas organizaciones todavía no saben que este servidor forma parte de su red.

Más en este sitio: las 22 fallas de CISA, la falla Cisco con nota 10 y el escape del sandbox de ServiceNow.

También en árabe: النسخة العربية.
