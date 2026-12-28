---
title: "Microsoft publica un parche de emergencia para una nueva falla en IIS explotada en la práctica, dos días después de su actualización mensual"
date: "2026-12-13"
category: "Vulnerabilidades"
slug: "microsoft-publica-un-parche-de-emergencia-para-una"
summary: "Microsoft ha publicado actualizaciones de seguridad de emergencia fuera de su ciclo mensual para corregir una nueva falla crítica en Internet Information Services (IIS), el software de servidor web que Windows y Windows Server usan para alojar sitios, aplicaciones y servicios. La falla está registrada como CVE-2026-105519; la empresa dice estar «al tanto de explotación activa» y la califica de crítica."
cover: "/assets/covers/microsoft-publica-un-parche-de-emergencia-para-una.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

Según la configuración, un atacante podría saltarse restricciones de acceso, llegar a información sensible y a funcionalidad protegida, provocar condiciones de denegación de servicio o ejecutar código de forma remota. Esa lista es la diferencia entre una falla que revela información y una que abre un servidor entero. El Centro de Respuesta de Seguridad de Microsoft dijo en una publicación en X que la empresa «califica esta vulnerabilidad como crítica y estamos al tanto de explotación activa», y recomendó encarecidamente instalar la actualización cuanto antes, empezando por los servidores IIS expuestos a internet y los sistemas que alojan aplicaciones sensibles o críticas para el negocio.

La parte más importante de este incidente es de dónde viene. Un portavoz de Microsoft dijo que la falla se identificó «durante nuestra investigación de CVE-2026-142748», la vulnerabilidad conocida como NemesIIS que se parcheó el 8 de diciembre en la actualización mensual. El portavoz añadió: «Identificamos una vulnerabilidad distinta que afecta a Internet Information Services (IIS). Aceleramos el desarrollo y la publicación de una actualización de seguridad fuera de ciclo para atender este problema y ayudar a proteger a los clientes». Las dos fallas no son la misma, pero están en el mismo sitio: la capa ASP.NET por encima de IIS que gestiona la autenticación de usuarios y las restricciones de acceso.

Microsoft no ha revelado cuándo detectó por primera vez la explotación, quién está detrás ni dónde se divulgó públicamente antes la falla. La guía inicial de la actualización de emergencia también enumeraba detecciones del antivirus Microsoft Defender vinculadas a NemesIIS, lo que plantea preguntas sobre hasta qué punto se relacionan las dos fallas, preguntas que aún no se han resuelto públicamente.

Hay un contexto institucional que ayuda a los administradores de sistemas. La Agencia de Ciberseguridad y Seguridad de Infraestructuras de Estados Unidos añadió la falla anterior, CVE-2026-142748, a su catálogo de vulnerabilidades explotadas conocidas el 9 de diciembre, y emitió una guía urgente para aplicar las actualizaciones de .NET Framework publicadas el 8 de diciembre y reiniciar los sistemas afectados, priorizando los servidores IIS expuestos a internet. Para quienes no puedan parchear de inmediato, recomendó restringir el acceso a esos servidores con reglas de cortafuegos de aplicaciones web, con la advertencia explícita de que esas reglas son un control compensatorio temporal y no sustituyen al parche. La parte más importante de esa guía llega después de la instalación: rotar las claves de máquina de ASP.NET y luego reiniciar IIS o el equipo, porque la falla afecta a la tubería de compilación subyacente de ASP.NET, lo que significa que toca cualquier aplicación o marco de terceros que dependa de ella.

En la práctica la prioridad está clara: quien opere un servidor IIS con una aplicación que use autenticación de formularios y reglas de acceso basadas en configuración debería instalar la actualización de emergencia antes de que acabe la semana, y debería asumir que el servidor fue explotado si estaba expuesto a internet y sin parche. Ese supuesto no es pesimismo sino una precaución barata: rotar claves, revisar cuentas creadas recientemente y comprobar archivos modificados en las rutas de la aplicación.

Lo que merece atención es la secuencia misma: un parche mensual el 8 de diciembre, luego una segunda falla encontrada durante la investigación de la primera, luego una actualización de emergencia el 10 de diciembre. Esa secuencia explica por qué el parcheo periódico no basta, y por qué cualquier equipo técnico necesita un plan de respuesta rápida y no solo un calendario de parches. Un adversario no espera al segundo martes del mes.

Para quien no tiene equipo técnico, el camino más corto es preguntar a su proveedor de alojamiento tres cosas: si su servidor corre IIS, si se instaló la actualización del 10 de diciembre, y si la aplicación usa autenticación de formularios y reglas de acceso basadas en configuración.

En un sentido más amplio, el mayor daño en estos casos viene del parcheo tardío en organizaciones pequeñas y medianas, que suponen que sus servidores valen menos. Una falla no distingue entre la web de una gran empresa y la de una clínica, y la diferencia real es que la primera tiene un equipo leyendo los avisos mientras la segunda se entera cuando su sitio deja de funcionar.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
