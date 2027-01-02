---
title: "Group-IB expone las herramientas de Patchwork y el malware BADNEWS usados contra objetivos gubernamentales y de telecomunicaciones en Pakistán"
date: "2026-12-06"
category: "Vulnerabilidades"
sections: ["Ciberguerra"]
slug: "group-ib-expone-las-herramientas-de"
summary: "Investigadores de Group-IB encontraron dos directorios abiertos operados por Patchwork, un actor de amenazas vinculado a la India. Los archivos muestran cómo el grupo ejecuta ataques contra redes gubernamentales, de telecomunicaciones y de proveedores de internet en Pakistán y países vecinos."
cover: "/assets/covers/group-ib-expone-las-herramientas-de.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

Investigadores de Group-IB encontraron dos directorios abiertos operados por Patchwork, un actor de amenazas vinculado a la India. Los archivos muestran cómo el grupo ejecuta ataques contra redes gubernamentales, de telecomunicaciones y de proveedores de internet en Pakistán y países vecinos. Group-IB atribuye la actividad a Patchwork con alta confianza y dice que usó solo datos públicamente disponibles y no eludió ningún control de acceso.

### Qué contenían los directorios

El primero contenía cientos de scripts de reconocimiento, ataque de credenciales y explotación, además de registros, capturas de paquetes y paquetes de Android. El segundo contenía dos listas de contraseñas dirigidas a una sola organización pakistaní. Más de cuatro de cada cinco contraseñas eran variaciones del nombre de la organización, lo que apunta a adivinación predecible y no a credenciales filtradas.

Los operadores montaron un servicio IMAP falso para capturar credenciales de Roundcube y un script para falsificar cookies de sesión de Roundcube. También atacaron Zimbra, Control Web Panel, GeoServer, plugins de WordPress y Cisco Smart Install. Group-IB no encontró evidencia de que los intentos de falsificación produjeran una sesión autenticada, pero confirmó que los operadores obtuvieron datos de configuración de un dispositivo de red y datos de aplicaciones de servicios expuestos.

### Cadena de infección

Los correos de phishing provienen de buzones comprometidos y llevan un archivo RAR protegido con contraseña que contiene un archivo LNK malicioso. El archivo ejecuta un comando de PowerShell ofuscado que muestra un PDF señuelo, a menudo un documento genuino robado de un buzón comprometido, descarga un ejecutable legítimo firmado y una DLL maliciosa, y crea una tarea programada que se ejecuta cada minuto con nombres que imitan actualizaciones de Google y Microsoft.

La DLL descifra BADNEWS y lo ejecuta solo en memoria. BADNEWS recopila el nombre del equipo, el GUID de la máquina, detalles del firmware, la IP pública y el país, y luego envía señales por HTTPS POST. Puede ejecutar comandos, listar directorios, subir y descargar archivos, tomar capturas de pantalla y registrar pulsaciones de teclas. Los servidores C2 devolvieron respuestas vacías durante el análisis, lo que sugiere que los operadores eligen a las víctimas de interés del lado del servidor.

### Recomendaciones

Group-IB aconseja bloquear los dominios y direcciones IP publicados, vigilar tareas programadas que se ejecuten cada minuto desde C:\Users\Public o C:\Windows\Tasks, inspeccionar archivos protegidos con contraseña que contengan archivos LNK, parchear servidores de correo y dispositivos de red expuestos y exigir autenticación multifactor contra el password spraying. Una referencia en los archivos muestra interés en una organización y no prueba un compromiso.

Mi opinión: lo peligroso es que el anzuelo viaja sobre buzones comprometidos y documentos reales robados, así que el mensaje parece legítimo. La autenticación multifactor y los servidores de correo parcheados cierran gran parte de esa puerta.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
