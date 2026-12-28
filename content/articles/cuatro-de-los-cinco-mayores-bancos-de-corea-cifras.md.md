---
title: "Cuatro de los cinco mayores bancos de Corea: cifras pequeñas y una historia que no lo es"
date: "2026-12-17"
category: "Seguridad corporativa"
slug: "cuatro-de-los-cinco-mayores-bancos-de-corea-cifras"
summary: "Woori Bank y Standard Chartered Bank Korea informaron el jueves de brechas de datos separadas. En Woori, un sistema externo usado para procesar solicitudes de los servicios asociados del banco fue comprometido, exponiendo 14.175 registros: 13.437 de empleados del banco y 738 de personas que habían solicitado esos servicios."
cover: "/assets/covers/cuatro-de-los-cinco-mayores-bancos-de-corea-cifras.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

Woori Bank y Standard Chartered Bank Korea informaron el jueves de brechas de datos separadas. En Woori, un sistema externo usado para procesar solicitudes de los servicios asociados del banco fue comprometido, exponiendo 14.175 registros: 13.437 de empleados del banco y 738 de personas que habían solicitado esos servicios. Los campos eran nombres, identificadores de usuario, teléfonos y correos, sin números de registro de residente y sin datos financieros, según el banco.

En SC Bank Korea, el banco detectó intentos de acceso inusuales en un servicio adicional vinculado a la banca por internet la noche del domingo. Se expusieron datos de 236 clientes, incluidos números de usuario de banca por internet y números de cuenta de depósito. El banco suspendió el servicio y comenzó una revisión completa.

### La cifra pequeña es el punto

Leídas solas, ambas parecen menores: 14.000 y 236, frente a 25.000 en Shinhan en octubre, o los millones de otros incidentes. El contexto coreano dice algo distinto. La Comisión de Servicios Financieros informó de que 37 instituciones financieras registraron 40 incidentes de seguridad entre el 30 de septiembre y el 3 de noviembre, con unos 473.000 registros de datos personales confirmados como expuestos. Cuatro de los cinco mayores bancos del país han reconocido ya un incidente. El quinto, NH NongHyup, es la única excepción.

La ola empezó hace dos meses. En octubre, Shinhan reveló unos 25.000 clientes en un incidente que se sospecha asistido por IA, mientras otras brechas tocaron a 2.210 clientes de KB Kookmin y 89 de Hana. Al mismo tiempo los atacantes probaron con Woori, cuyo sistema de prevención de intrusiones los bloqueó. Los reportes también nombran al Banco de Desarrollo de Corea, BNK Busan Bank, aseguradoras, sociedades de valores y tarjetas. El cuadro no es un incidente grande sino una serie de pequeños en secuencia.

### Sistemas laterales, no el núcleo

La observación técnica importante es que ambos ataques golpearon sistemas periféricos: la plataforma de solicitudes de servicios asociados y un añadido dentro de la banca por internet. Nada en el corazón del sistema bancario. Eso no es un consuelo; es una descripción precisa de un patrón. Los sistemas centrales están dentro de controles regulatorios, pruebas de penetración y monitorización constante. Los sistemas laterales se construyen para un fin administrativo, a veces los lleva un equipo pequeño o un proveedor, y siguen teniendo permisos sobre bases de datos llenas de nombres y teléfonos.

Woori dijo que las direcciones IP usadas en el ataque se rastrearon a ubicaciones en Sudamérica y Europa, y que se cree que se usó IA. La segunda parte merece cuidado: el banco no ofrece pruebas, y la prensa coreana reporta su versión. Incluso sin IA, lo que ocurre se describe mejor como automatización: escaneo amplio de sistemas expuestos, repetición de credenciales robadas, explotación rápida de fallas publicadas y phishing en coreano escrito con menos errores.

La atribución es difícil en este tipo de incidente. Las direcciones se rastrean a Sudamérica y Europa, lo que puede significar infraestructura de alojamiento o una red de retransmisión más que la ubicación del atacante. Herramientas compartidas entre varios grupos, y software vendido como plataforma lista, hacen que la huella técnica diga menos de lo que un lector esperaría. «Asistido por IA» sigue siendo por tanto una descripción del método, no una prueba de identidad.

### Por qué importan los números de cuenta

Los campos de SC parecen delgados: un número de usuario y un número de cuenta. En Corea del Sur esa combinación es la materia prima del fraude telefónico. Alguien que llama sabe tu nombre y tu número de cuenta, pregunta por una «transacción sospechosa» y te empuja a instalar una aplicación o a mover dinero a una «cuenta segura». El incidente no termina con un volcado de base de datos. Termina con la primera llamada hecha una semana después.

Woori dice que ningún cliente del banco resultó afectado. Es cierto en sentido estricto, pero 13.437 empleados no son una cifra administrativa. Son personas con nombres y datos de contacto, y pueden ser el objetivo más fácil precisamente porque se les conoce dentro del sector.

¿Quién se beneficia de datos de empleados? Alguien que quiere sonar interno. El nombre, el teléfono y el correo de un empleado bastan para una llamada que convenza a un colega de que «sistemas» necesita un código o una contraseña, o para un mensaje con firma auténtica enviado a otra persona del banco. Los 738 solicitantes son el grupo más débil: personas que entregaron sus datos a un portal pequeño y que normalmente no saben qué sistema los tiene ni a quién reclamar.

Hay también un problema de incentivos en cómo se reportan las brechas. Una institución que anuncia un incidente pequeño enfrenta preguntas inmediatas sobre por qué ocurrió. Una que calla no enfrenta ninguna. Cuando 37 instituciones reportan 40 incidentes en cinco semanas, el agregado se vuelve la historia real, y ninguna institución produce ese número. Por eso el recuento del regulador, y no los comunicados dispersos, es lo que vale seguir.

### Qué tiene que cambiar

La lección operativa es clara y cara: inventariar cada sistema expuesto a internet, incluidos los servicios adicionales pequeños, asignar un responsable a cada uno, exigir doble factor en todos y vigilar los datos que salen y no solo el tráfico que entra. Los sistemas construidos una vez para un fin administrativo son los que se caen del inventario, y uno de ellos fue la vía de entrada aquí.

La divulgación sigue siendo la pregunta abierta. Una cifra de 473.000 registros en 37 instituciones en cinco semanas significa que un cliente coreano recibió avisos dispersos en lugar de un cuadro único. La divulgación agregada del sector, que la FSC produjo después de los hechos, es lo que permite a un cliente entender la escala de la exposición en vez de leer una historia pequeña cada semana.

Lo que un cliente puede hacer ahora es limitado pero no nulo: no compartir nunca un código ni una contraseña en ninguna llamada, llamar al banco al número impreso en la tarjeta y no al que aparece en la pantalla, y asumir que su nombre y su número de cuenta pueden usarse en una llamada convincente en las próximas semanas.

Más en este sitio: los datos de niños en tarjetas prepago, las reservas de Frontier en el servidor del atacante y la brecha de Goldwin.
