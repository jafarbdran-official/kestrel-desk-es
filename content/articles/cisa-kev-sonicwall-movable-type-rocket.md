---
title: "Tres fallas explotadas en un día: qué significa una entrada en KEV y por qué el plazo es el 31 de diciembre"
date: "2026-12-29"
category: "Vulnerabilidades"
slug: "cisa-kev-sonicwall-movable-type-rocket"
summary: "La Agencia de Ciberseguridad y Seguridad de Infraestructuras de Estados Unidos añadió el 28 de diciembre tres vulnerabilidades a su catálogo de vulnerabilidades explotadas conocidas y fijó a las agencias federales civiles un plazo hasta el 31 de diciembre para resolverlas. Las tres están en…"
cover: "/assets/covers/cisa-kev-sonicwall-movable-type-rocket.webp"
tags: ["CISA", "KEV", "SonicWall", "Movable Type", "Rocket", "salto de autenticación", "parcheo"]
---

La Agencia de Ciberseguridad y Seguridad de Infraestructuras de Estados Unidos añadió el 28 de diciembre tres vulnerabilidades a su catálogo de vulnerabilidades explotadas conocidas y fijó a las agencias federales civiles un plazo hasta el 31 de diciembre para resolverlas. Las tres están en SonicWall SMA 1000, Movable Type y Rocket Terminal Emulator, ninguna necesita inicio de sesión y todas tienen corrección disponible.

La primera es la más importante, porque el dispositivo al que afecta está en el borde de la red. SonicWall SMA 1000 es una pasarela de acceso remoto a aplicaciones internas, y la falla es un salto de autenticación en la API REST de gestión del equipo, valorada en 9,8 sobre 10. Un atacante que llegue a la interfaz de gestión puede leer la configuración y cambiar ajustes de seguridad, y si el acceso por línea de comandos también está abierto puede alcanzar el sistema operativo. La empresa publicó una corrección el 17 de diciembre y dijo conocer intentos de explotación sospechosos, aunque el impacto en clientes no está confirmado.

Antes de eso, una pregunta sencilla que cualquier responsable de red puede responder: ¿aparece la interfaz de gestión de su equipo en los resultados de escaneo público de internet? Un escaneo independiente encontró casi 400 de estos equipos accesibles desde fuera el 18 de diciembre, una cifra sobre lo observable y no sobre lo vulnerable, pero dice algo importante: parte de ese parque se administra desde internet, lo que ya contradice la recomendación del fabricante.

La segunda falla está en Movable Type, sistema de publicación de sitios, también valorada en 9,8, una inyección de código que permite a un tercero ejecutar código en el servidor web, con el punto débil en el marco de listados que usan tanto el panel de administración como la API de datos. Movable Type merece un aviso aparte, porque lleva años moviendo sitios y blogs, muchas instalaciones antiguas se administran desde un panel abierto a internet, y una inyección de código allí convierte el propio sitio en punto de partida hacia el servidor que lo aloja. La tercera está en la edición web del emulador de terminal de Rocket, valorada en 7,2, una ausencia de autenticación, es decir que quien llega entra sin que se le pregunte nada.

Lo que merece una pausa no son las fallas sino lo que significa el catálogo. KEV no es un boletín de noticias de seguridad, es un instrumento de triaje: la inclusión significa que la agencia tiene pruebas de explotación real, no de que la explotación sea teóricamente posible. Y el plazo publicado no es una estimación de riesgo sino un mínimo obligatorio para las agencias federales. Para el resto, el plazo no es el 31 de diciembre; es el día en que alguien se entera de que su equipo está expuesto.

Ahí está la diferencia entre una organización que lee la noticia y otra que pregunta por ella. La primera pregunta no es «¿hemos parcheado?», sino «¿tenemos siquiera este equipo o este sistema?». Las pasarelas de acceso remoto son de esas cosas que se olvidan, porque se instalan una vez y funcionan años, y su actualización es tarea de un equipo pequeño que no tiene una lista completa de ellas.

La decisión práctica cabe en cinco pasos. Primero, inventario: buscar en los registros de activos y en los del agente de red equipos SMA 1000 en 12.4, servidores Movable Type e instalaciones RTE Web 10.x. Segundo, establecer si la interfaz de gestión está abierta a internet, porque el propio fabricante dice que nunca debería ser accesible desde internet, y esa frase resuelve buena parte del problema. Tercero, actualizar a las versiones corregidas: 12.4.3-04052 para la pasarela, 9.3.3, 9.0.13 y 8.8.9 para Movable Type, y 10.3.1.5 para el emulador. Cuarto, buscar indicios de explotación, en concreto ajustes de seguridad cambiados sin petición detrás, cuentas o claves aparecidas sin explicación y lecturas repetidas de configuración desde direcciones desconocidas. Quinto, suponer que la configuración fue tomada, porque leer ajustes en una pasarela significa conocer rutas internas, nombres de servicios y quizá secretos de conexión.

El contexto que hace importante esta tanda: tres fallas en tres productos distintos, en un día, y ninguna necesita contraseña. No es una excepción sino el patrón del último año, en el que la atención se ha movido a los dispositivos y plataformas intermedias olvidadas: pasarelas de acceso, sistemas de publicación, herramientas de gestión. La razón es simple. Un atacante no necesita convencer a un empleado de abrir un adjunto si puede entrar por un equipo cuyo aviso de actualización nadie leyó.

Un detalle de la ficha del catálogo merece atención: el campo de uso conocido en campañas de ransomware figura como «desconocido». No significa que la falla sea segura; significa que la agencia no tiene aún pruebas de uso en una campaña de rescate, lo que es una diferencia de tiempo, no de gravedad.

Si no tiene lista de activos, empiece por el borde: todo lo que da entrada desde fuera, luego los sistemas de publicación administrados por web, luego cualquier panel alcanzable con un navegador. Ese orden no es ideal, pero es mejor que esperar una lista completa que nunca llega.

Y hay que decir lo que los avisos no dicen: no hay cifra pública de equipos expuestos ni confirmación de que todo objetivo lo fuera a propósito. La empresa dijo conocer intentos sospechosos y que el impacto en clientes no está confirmado, lo que significa que la imagen está incompleta y que la ausencia temporal de pruebas no es prueba de ausencia.

La lección más allá de Estados Unidos: una organización que no sabe cuántos equipos de acceso remoto tiene, ni quién los actualiza, no está protegida por su parcheo tardío sino por su suerte. El inventario no es trabajo administrativo aburrido; es la diferencia entre leer un aviso y aplicarlo.
