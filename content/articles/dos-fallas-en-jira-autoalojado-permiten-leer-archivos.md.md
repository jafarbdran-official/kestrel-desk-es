---
title: "Dos fallas en Jira autoalojado permiten leer archivos sin iniciar sesión, ya hay intentos de explotación y 332 servidores están expuestos"
date: "2026-12-13"
category: "Vulnerabilidades"
slug: "dos-fallas-en-jira-autoalojado-permiten-leer-archivos"
summary: "Dos fallas en la versión de Jira que las organizaciones instalan en sus propios servidores están registrando intentos de explotación activos y permiten a un atacante no autenticado leer archivos protegidos dentro de la aplicación de gestión de proyectos."
cover: "/assets/covers/dos-fallas-en-jira-autoalojado-permiten-leer-archivos.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

Dos fallas en la versión de Jira que las organizaciones instalan en sus propios servidores están registrando intentos de explotación activos y permiten a un atacante no autenticado leer archivos protegidos dentro de la aplicación de gestión de proyectos. Las fallas están registradas como CVE-2026-21606 y CVE-2026-21607, cada una valorada en 8,7 sobre 10 según CVSS versión 4, según SecurityOnline y CyberPlux, que citan avisos oficiales.

Las organizaciones ejecutan Jira en sus propios servidores porque quieren el control de sus datos, y a menudo porque la aplicación está ligada a sistemas internos. Los archivos que se pueden leer con este tipo de falla no son imágenes ni documentos pasajeros, sino archivos de configuración dentro del directorio WEB-INF, que suelen contener secretos administrativos como credenciales de un sistema de inicio de sesión único. Horizon3 planteó ese punto en su análisis, y es lo que convierte una falla de lectura de archivos en una falla de toda la red: el archivo que lees te entrega una llave a otro lugar.

Atlassian publicó correcciones el 17 de noviembre, y las versiones corregidas son 10.3.27 y 11.3.13 o posteriores. Parchear no basta, porque muchos equipos técnicos postergan la actualización de las herramientas de gestión de proyectos: la aplicación funciona, nadie se queja, y una actualización parece un riesgo operativo en un momento de mucho trabajo.

El costo de la demora se vio rápido. El Centro de Ciberseguridad de Canadá actualizó el aviso AV26-1166 el 7 de diciembre para señalar que reportes abiertos indican intentos de explotación contra ambas fallas. El 6 de diciembre, Shadowserver encontró 332 direcciones IP de servidores Jira sin parchear todavía expuestas a internet, encabezadas por Estados Unidos, Irán y Alemania, y también observó intentos de explotación en vivo en sus honeypots.

Vale la pena detenerse en una pregunta: ¿por qué están las herramientas de gestión de proyectos expuestas a internet? En la mayoría de las organizaciones, un empleado no necesita llegar a Jira desde cualquier lugar del mundo, sino desde una oficina o por una red privada. Abrirla a todos fue una decisión tomada una vez por razones operativas y nunca revisada. La falla actual hace visible el costo de esa decisión.

Los pasos prácticos son claros: actualizar a 10.3.27 o 11.3.13 o posteriores, restringir el acceso al servidor a la red interna o a una red privada, y suponer que los secretos de los archivos de configuración pueden haber sido leídos si el servidor estuvo expuesto y sin parche, lo que implica cambiar las credenciales ligadas al inicio de sesión único, rotar las claves secretas y revisar los registros de acceso en busca de solicitudes con rutas inusuales.

La lección de fondo es que las herramientas de trabajo internas se han vuelto objetivos por derecho propio. Jira no es un sistema crítico como un banco, pero sabe en qué trabajan los equipos, quién trabaja con quién, y a veces guarda notas y adjuntos que nunca debieron publicarse. Quien lee esa imagen puede planear el siguiente ataque con precisión y elegir el mensaje que abrirá el ingeniero responsable del servidor.

Traducción automática; no revisada por un editor. La versión en árabe es la de referencia.
