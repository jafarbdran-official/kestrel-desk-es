---
title: "El plugin de Acronis Backup para cPanel y Plesk recibe un nuevo zero-day explotado en ataques reales"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "el-plugin-de-acronis-backup-para-cpanel"
summary: "Acronis ha publicado correcciones de emergencia para una falla de alta severidad en su plugin de copias de seguridad para los paneles de alojamiento cPanel y WHM, y dice que los atacantes la explotaron antes de que existiera un parche. La agencia de ciberseguridad de EE. UU., CISA, añadió el fallo a su catálogo de Vulnerabilidades Conocidas y Explotadas (KEV)."
cover: "/assets/covers/el-plugin-de-acronis-backup-para-cpanel.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

### La falla

Registrada como CVE-2026-87887 con una puntuación CVSS de 7,5, es un problema de autorización indebida que permite a un atacante remoto sin privilegios acceder a información sensible. Según SecurityWeek, no necesita interacción del usuario, la complejidad del ataque es baja y no afecta a la integridad ni a la disponibilidad. Acronis no ha publicado detalles técnicos. Dice que se observó explotación en «ataques limitados y dirigidos» contra el plugin de cPanel y WHM.

### A quién afecta y cómo corregirlo

El plugin de cPanel y WHM está afectado antes de la versión 1.9.3.1031, al igual que la versión 1.9.4 hasta la compilación 1.9.4.1022. La extensión de Plesk está afectada antes de la compilación 1.8.12.659. Existen correcciones para la 1.9.3 y para Plesk. A los usuarios de la 1.9.4 se les indica que vuelvan a la 1.9.3 y apliquen la corrección hasta que se publique una compilación parcheada. Los usuarios de Plesk que no vean la actualización en el catálogo de extensiones deberían instalarla manualmente.

### Señales de compromiso

Acronis recomienda comprobar cambios inesperados en los planes de protección y comandos previos o posteriores desconocidos en las opciones de copia de seguridad. CISA fijó un plazo hasta el 17 de diciembre para las agencias federales de EE. UU. e instó a todos los demás a parchear también.

Este es el segundo zero-day que Acronis parchea en el mismo plugin en unos tres meses. En septiembre corrigió CVE-2026-87886, un fallo de permisos de archivo inseguros que conducía a escalada local de privilegios.

Mi opinión: los plugins de copia de seguridad en servidores de alojamiento tocan bases de datos, buzones y cuentas de sitios, así que una falla ahí merece acción rápida incluso con una puntuación de solo 7,5. Si operas un servidor con este plugin, revisa la versión hoy y busca cambios en los planes de protección antes de asumir que la actualización es suficiente.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
