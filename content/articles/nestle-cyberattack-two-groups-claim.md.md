---
title: "Nestlé investiga un posible incidente de ciberseguridad después de que dos grupos de extorsión afirmen haber robado datos"
date: "2026-12-10"
category: "Ransomware"
slug: "nestle-cyberattack-two-groups-claim"
summary: "La empresa suiza de alimentación y bebidas Nestlé dice que investiga «indicios de un incidente de ciberseguridad» después de que dos grupos de extorsión en línea afirmaran haber vulnerado sus sistemas y robado datos. BleepingComputer y SecurityWeek informaron el 8 de diciembre de que la empresa no ha confirmado que se robaran datos ni ha dicho cómo ocurrió el incidente."
cover: "/assets/covers/nestle-cyberattack-two-groups-claim.webp"
tags: ["Tecnología", "Ransomware"]
---

La empresa suiza de alimentación y bebidas Nestlé dice que investiga «indicios de un incidente de ciberseguridad» después de que dos grupos de extorsión en línea afirmaran haber vulnerado sus sistemas y robado datos. BleepingComputer y SecurityWeek informaron el 8 de diciembre de que la empresa no ha confirmado que se robaran datos ni ha dicho cómo ocurrió el incidente. Todo lo que sigue procedente de los dos grupos es una afirmación que la empresa no ha confirmado.

### Lo que dijo la empresa

Un portavoz de Nestlé dijo a BleepingComputer: «Nestlé está investigando actualmente indicios de un incidente de ciberseguridad. Hemos contratado a expertos externos en ciberseguridad para trabajar junto a nuestros equipos y evaluar su naturaleza y alcance». Añadió: «En esta fase no hemos identificado ningún impacto en nuestras operaciones, que continúan con normalidad». SecurityWeek cita a la empresa diciendo que tomará las medidas oportunas a medida que avance la investigación.

### El primer grupo: Emperador

En la noche del domingo 6 de diciembre, un grupo que se hace llamar Emperador incluyó a la empresa en su sitio de extorsión, publicó 218,4 KB de lo que dijo eran datos robados y exigió un rescate de 80 millones de dólares. El grupo afirma haber robado 51 GB en unos 360.000 archivos, incluidos registros de Microsoft Entra ID (antes Azure Active Directory), fotos de identificación de empleados, registros de pagos, información financiera, datos personales de clientes y datos de trabajos de SAP. SecurityWeek añade que el grupo quiere el pago en bitcoines o monero y da a la empresa hasta el 26 de diciembre antes de filtrar los datos, y que habla de más de 138.000 fotos de identificación y de datos sobre prestaciones sociales y el sistema de pagos NestPay.

### El segundo grupo: The Cabal

El lunes, otro grupo conocido como The Cabal también afirmó haber vulnerado Nestlé y publicó un archivo comprimido de 62 MB que, según dice, contiene 987.400 registros del directorio Entra ID de la empresa. Según BleepingComputer, Emperador dio una cifra casi idéntica: 987.909 registros.

El sitio dice que revisó muestras de datos de ambos grupos y confirmó que contienen registros de usuario de Entra ID coincidentes, con identificadores de cuenta, nombres, direcciones de correo, cargos y departamentos idénticos, y que abarcan tanto cuentas internas de empleados como cuentas externas de invitados. El conjunto de The Cabal tiene información adicional como ubicaciones de oficina, números de teléfono, nombres de empresa y estado de la cuenta. Emperador también publicó registros internos fechados el 8 de octubre de 2026 que parecen proceder de la infraestructura de procesamiento de pagos NestPay, pero BleepingComputer dice que los registros que revisó no contienen datos personales de clientes ni números de tarjeta. Ambos grupos amenazaron con publicar más datos.

SecurityWeek añade que un sitio francés, Cyberattaque, obtuvo una muestra de Emperador y confirmó la presencia de cuentas de Microsoft de empleados e invitados de Nestlé, información personal, identificadores y menciones de Amazon Web Services, servicios internos y el proveedor de pagos Adyen.

### ¿Están conectados los dos grupos?

BleepingComputer dice que los registros coincidentes y los recuentos casi idénticos sugieren que los datos vienen de la misma fuente, pero no está claro si los grupos están conectados, si obtuvieron los datos de un tercero común o si cada uno vulneró Nestlé por separado. SecurityWeek plantea que comparten un intermediario de acceso inicial, tienen afiliados superpuestos o que uno está republicando los datos del otro. Son estimaciones de esos medios, no hechos confirmados.

Según BleepingComputer, The Cabal es un grupo de extorsión por robo de datos relativamente nuevo que la semana pasada reivindicó una brecha de DoorDash asistida por IA y publicó una muestra de 6,9 millones de registros de consumidores. Have I Been Pwned analizó después un conjunto de datos mayor supuestamente robado en esa brecha y encontró unos 274 millones de direcciones de correo únicas.

### A qué estar atento

Estas son recomendaciones generales mías. Los registros de directorio con nombres, correos, cargos y departamentos sirven para el phishing dirigido contra el personal y los proveedores de la empresa, así que es probable que aumenten los mensajes falsos que se hacen pasar por recursos humanos o soporte técnico. Los invitados y socios que tengan cuentas de invitado en Nestlé deberían desconfiar de cualquier mensaje que pida una contraseña o un código de acceso, y abrir los sistemas solo mediante enlaces oficiales.

### Mi opinión

Esta es mi opinión personal. Lo que llama la atención no es la cifra, sino la coincidencia entre dos grupos distintos en los mismos registros de directorio, lo que sugiere que los datos pasan por más de una parte antes de publicarse. La exigencia de 80 millones es una cifra inicial de extorsión y no dice nada sobre el daño real. Nestlé no ha confirmado que se robara nada, y lo que publicaron los grupos puede ser enteramente un directorio de usuarios, no sistemas de fabricación ni de pagos. Espero que la empresa diga de dónde vienen los datos antes de juzgar el tamaño del incidente.

Traducción automática del original árabe; no revisada por un editor humano. La edición árabe es la versión de referencia.
