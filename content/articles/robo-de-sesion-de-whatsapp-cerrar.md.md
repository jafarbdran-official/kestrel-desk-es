---
title: "Robo de sesión de WhatsApp: cerrar sesión ya no basta, y el documento que abres es el que concede permisos de administrador"
date: "2026-12-25"
category: "Seguridad corporativa"
slug: "robo-de-sesion-de-whatsapp-cerrar"
summary: "La unidad de investigación de Acronis publicó los detalles de una amplia operación de robo de cuentas de WhatsApp dirigida a pequeñas y medianas empresas de Asia y el Pacífico, en particular del sudeste asiático, según informó The Hacker News el 23 de diciembre."
cover: "/assets/covers/robo-de-sesion-de-whatsapp-cerrar.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

La unidad de investigación de Acronis publicó los detalles de una amplia operación de robo de cuentas de WhatsApp dirigida a pequeñas y medianas empresas de Asia y el Pacífico, en particular del sudeste asiático, según informó The Hacker News el 23 de diciembre. El investigador de la unidad Oleg Ishanov dijo que un solo actor o un grupo pequeño se apodera de cuentas corporativas de WhatsApp mediante un único agente corrompido, envía facturas falsas a clientes y después roba información de correo, nube y cuentas bancarias.

El método empieza con un documento de trabajo falso que llega por WhatsApp y que, al abrirse a través de WhatsApp Web o de la aplicación de escritorio, instala un programa legítimo de acceso remoto, el agente ManageEngine Endpoint Central. Ese agente se conecta a un servidor remoto que controla el atacante, y desde allí se copia la sesión de WhatsApp Web de la víctima con herramientas no documentadas antes llamadas WA Extractor y WA Sync, con lo que la cuenta de la víctima queda en manos del atacante sin contraseña, sin código de un solo uso y sin escanear un código QR. La infraestructura de servidores más antigua de este tipo data de mayo de 2026, se añadieron servidores nuevos entre junio y octubre, y se contaron unas cincuenta direcciones de servidor maliciosas.

La condición técnica que lo hace posible merece explicación porque no es un fallo de WhatsApp: la confianza en WhatsApp Web no es una contraseña que se pide cada vez sino una sesión guardada en el navegador. Quien lee los archivos del navegador en una máquina lee la sesión, y puede cargarla en su propio navegador para que el sistema lo vea como el titular de la cuenta. Por eso los investigadores dicen que una sesión robada puede estar en uso minutos después de ser capturada, y por eso WA Sync no se detiene en la sesión de WhatsApp sino que recoge todas las cookies del navegador y las contraseñas guardadas, dejando expuestos el correo, la banca y la nube por la misma vía.

La entrada no es un exploit complejo sino un sí humano: el documento falso pide a la víctima permisos de administrador mediante la ventana de control de cuentas de usuario de Windows, repitiendo la petición hasta cien veces, y algunas variantes usan una técnica conocida para saltarse esa ventana. Quien pulsa sí entrega a un programa legítimo permisos suficientes para ejecutar todo lo que sigue, y eso es lo más inquietante del caso: las herramientas no son todas maliciosas en sí mismas, un agente de gestión de terminales conocido, herramientas del sistema y un documento de trabajo.

¿Quién está realmente expuesto aquí? El empleado que usa WhatsApp Web o la aplicación de escritorio en un equipo Windows y abre documentos de trabajo que llegan de clientes o proveedores, en una empresa pequeña sin equipo técnico que distinga un agente de gestión legítimo de uno falso. Quienes creen estar expuestos y no lo están son los que usan WhatsApp solo en el teléfono y nunca abren la versión web: esta vía necesita un ordenador y un programa que se instala, no un mensaje en un teléfono.

La consecuencia que es fácil pasar por alto es que la cuenta robada se usa para escalar el ataque: las facturas falsas llegan a partes que confían en la cuenta, de modo que el mensaje llega de un remitente que la nueva víctima conoce, y la infección viaja por la misma confianza sobre la que se construyó el negocio.

La decisión que debe tomar un responsable de una empresa pequeña o mediana se reduce a cuatro puntos. Primero, ningún permiso de administrador para un documento: que aparezca la ventana de control de cuentas al abrir un archivo de trabajo es razón suficiente para detenerse, y un empleado no debe pulsar sí ante una petición que no entiende. Segundo, tratar la sesión de WhatsApp Web como una credencial: cerrar periódicamente las sesiones no utilizadas, revisar los dispositivos vinculados en los ajustes de la aplicación y mantener WhatsApp Web en un perfil de navegador separado que no guarde contraseñas. Tercero, vigilar la instalación no autorizada de herramientas de acceso remoto, porque el atacante aquí usa una herramienta legítima y no necesita malware para empezar. Cuarto, un plan de respuesta escrito que sepa que cerrar sesión en WhatsApp no basta, porque el agente permanece en el equipo y vuelve por una sesión nueva, y el primer paso es aislar el dispositivo y retirar el agente antes de reemitir todas las sesiones y contraseñas.

Hay una lección sobre la confianza en el canal de trabajo: las empresas de la región usan WhatsApp como canal principal de negocio, así que este patrón de ataque no necesita traducción, porque una factura falsa en WhatsApp no extraña a nadie. Lo que cambia es que quien abre el documento debe saber que su origen no es necesariamente quien aparece en la conversación.

Lo que no sabemos: cuántas empresas fueron afectadas, cuánto se robó, si las cuentas se usaron para transferencias reales y si la propia compañía emitió un aviso formal a los usuarios. Lo que sabemos es que la infraestructura sigue en pie, que los investigadores contaron unos cincuenta servidores y que este tipo de operación se mide por cuántos pulsaron sí, no por cuántos rompieron un cortafuegos.

### Artículos relacionados

El precio se volvió normal: cómo dejó de valer la regla de que si es demasiado barato es fraude

Dos filtraciones en Asia: SOOP informa de 668 miembros expuestos por inyección SQL y Atlas Kitchen advierte a clientes en Singapur

Emiratos: el plazo de los SMS termina el 31 de diciembre, y el falsificador del remitente trabajaba desde un intermediario, no desde la red
