---
title: "Microsoft corrige más de 1.300 fallos en el último Patch Tuesday de 2026, con dos vulnerabilidades explotadas y Exchange sin parche definitivo"
date: "2026-12-10"
category: "Vulnerabilidades"
slug: "microsoft-last-patch-tuesday-2026"
summary: "Microsoft publicó el martes 8 de diciembre actualizaciones que corrigen más de 1.300 vulnerabilidades en Windows y el software asociado, en la última ronda del «martes de actualizaciones» de 2026. Las cifras varían ligeramente entre fuentes: Krebs on Security menciona al menos 1.326 fallos, 105 de ellos clasificados como «críticos», mientras que CyberScoop y CSO Online hablan de 1.329."
cover: "/assets/covers/microsoft-last-patch-tuesday-2026.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

Microsoft publicó el martes 8 de diciembre actualizaciones que corrigen más de 1.300 vulnerabilidades en Windows y el software asociado, en la última ronda del «martes de actualizaciones» de 2026. Las cifras varían ligeramente entre fuentes: Krebs on Security menciona al menos 1.326 fallos, 105 de ellos clasificados como «críticos», mientras que CyberScoop y CSO Online hablan de 1.329. Krebs la describe como la segunda mayor ronda de actualizaciones en la historia de la empresa.

### Dos vulnerabilidades realmente explotadas

Según CyberScoop, la empresa dice que dos fallos muestran indicios de explotación real: uno en Azure API Management (CVE-2026-139934, elevación de privilegios) y otro en Exchange Server (CVE-2026-145693, suplantación). Las notas de la versión no describen quién los explotó, contra quién ni cómo, solo que se observó la explotación.

Krebs describe la de Azure con una puntuación de 9,8 en la escala CVSS y señala que los atacantes la usaron para robar credenciales de interfaces de programación, lo que obliga a las organizaciones afectadas a rotar esas credenciales incluso después de actualizar. CyberScoop indica que el parche ya está disponible.

La de Exchange es un fallo de tipo cross-site scripting (XSS) en Outlook Web Access. Krebs cita a Adam Barnett, de Rapid7: el atacante envía un correo con texto malicioso al servidor y, si el usuario lo abre en Outlook en la web, el atacante puede leer o enviar correo como la víctima. CSO Online dice que es la más peligrosa de la ronda, con 9,3, y que la empresa la descubrió el domingo. Según Krebs, aún no hay parche definitivo, y la empresa reactivó una mitigación temporal que ya usó en julio para un fallo anterior, sin fijar fecha para el parche permanente.

Krebs cita a Chris Goettl, de Ivanti, sobre los efectos secundarios conocidos de esa mitigación: la impresión de calendarios desde Outlook Web Access no funciona, las imágenes incrustadas pueden no mostrarse, los calendarios publicados pueden devolver un error HTTP 500 y la comprobación de estado «OWACalendar.Proxy» puede aparecer como no saludable. Dijo que a los administradores se les pidió quitar la mitigación tras la actualización de julio, que la mitigación eliminada no vuelve sola y que lo primero es comprobar su estado en cada servidor. Añadió que Exchange Server 2016 y 2019 nunca recibirán un parche y que el consejo de la empresa es considerarlos permanentemente expuestos. Esto es lo que dijo Goettl y lo que recoge Krebs.

### Dos vulnerabilidades divulgadas antes del parche

La ronda también corrige dos fallos conocidos públicamente antes de la actualización y sin explotación conocida, según CSO Online. El primero está en Entra Connect (CVE-2026-20961) y permite a quien pueda modificar cuentas locales de Active Directory secuestrar una cuenta en la nube con privilegios y tomar el control del inquilino cloud. Jack Bicer, de Action1, explica que el fallo está en la «coincidencia fuerte» entre la cuenta local y la de la nube. El segundo está en el lector de pantalla Narrador (CVE-2026-135312) y permite a quien tenga acceso físico saltarse la pantalla de bloqueo. Ambos están clasificados como «importantes», no «críticos».

### Una vulnerabilidad de IIS y una sola petición HTTP

La ronda incluye el parche de CVE-2026-142748, una vulnerabilidad de ejecución remota de código en .NET Framework con 9,8. La descubrió Adam Cuez, del equipo Searchlight Cyber, según CyberScoop; afecta a IIS con ASP.NET Framework y permite a un atacante sin autenticación ejecutar código con una sola petición HTTP. Searchlight dice que es un fallo lógico y no de memoria, que lo confirmó en una instalación nueva con configuración por defecto y que afecta a Windows Server de 2012 a 2025. La empresa y OpenAI, cuyos modelos ayudaron en la investigación, dijeron que retienen los detalles técnicos por ahora y compartieron opciones de mitigación con Cloudflare y Akamai.

### ¿Por qué esta cifra enorme?

CSO Online señala que Microsoft ha corregido este año cerca de 6.500 fallos, un 474 % más que los 1.130 del año pasado y por encima del récord anterior (1.261 en 2020). CyberScoop da un total de 6.861, con un aumento superior al 439 %. La diferencia entre ambas cifras se debe al método de cálculo de cada medio, y no encontré en las dos fuentes nada que lo explique.

Ambos sitios citan a Satnam Narang, de Tenable: la inteligencia artificial cambió la búsqueda de vulnerabilidades al permitir a los investigadores encontrarlas más rápido con modelos frontera y abiertos, y lo que era una cifra récord anual se ha vuelto mensual. Si el ritmo continúa (unos 1.269 fallos al mes), 2027 podría ver entre 12.000 y 15.000 vulnerabilidades, aunque dijo que el número que afecta de verdad a la mayoría de las organizaciones es mucho menor. Andrew Grotto, investigador de la Universidad de Stanford, dijo que la cifra récord advierte del riesgo de depender de unas pocas empresas.

### Mi opinión

Esta es mi opinión personal. Creo que la cifra grande engaña si se lee sola, y eso es lo que dice el propio Narang. Quien administra una red no necesita leer 1.329 entradas, sino tres o cuatro: la de Exchange sin parche definitivo, la rotación de credenciales de Azure y la de IIS cuyos detalles retiene ahora el equipo de investigación. Y creo que lo que merece atención es que las buenas y las malas noticias vienen de las mismas herramientas: los modelos de IA que encuentran fallos más rápido pueden usarlos defensores y atacantes. Y como Exchange 2016 y 2019 no se van a parchear, creo que quien los ejecute debe planear pasar a una versión con soporte.

Traducción automática del original árabe; no revisada por un editor humano. La edición árabe es la versión de referencia.
