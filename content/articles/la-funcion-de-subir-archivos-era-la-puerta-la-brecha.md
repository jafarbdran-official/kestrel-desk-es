---
title: "La función de subir archivos era la puerta: la brecha de Montbell y los cuatro días entre el robo y el descubrimiento"
date: "2026-12-20"
category: "Tecnología"
slug: "la-funcion-de-subir-archivos-era-la-puerta-la-brecha"
summary: "El 8 de diciembre, la empresa japonesa Montbell, de artículos de viaje, anunció que su sitio había sufrido un acceso no autorizado y que se habían filtrado datos de clientes, y el 11 del mismo mes corrigió el anuncio: la sustracción ocurrió dos veces, la primera el 3 de diciembre y afectó datos de socios, y la segunda el 7 y afectó a una parte de los datos de tarjetas, según el comunicado de la empresa y el resumen…"
cover: "/assets/covers/la-funcion-de-subir-archivos-era-la-puerta-la-brecha.webp"
tags: ["Tecnología"]
---

El 8 de diciembre, la empresa japonesa Montbell, de artículos de viaje, anunció que su sitio había sufrido un acceso no autorizado y que se habían filtrado datos de clientes, y el 11 del mismo mes corrigió el anuncio: la sustracción ocurrió dos veces, la primera el 3 de diciembre y afectó datos de socios, y la segunda el 7 y afectó a una parte de los datos de tarjetas, según el comunicado de la empresa y el resumen del sitio japonés Sokufo del 16 de diciembre. La cifra anunciada ronda los 4,39 millones de registros, que tras quitar duplicados corresponden a unos 3,12 millones de personas.

La causa que la empresa reveló es la parte que merece atención: una vulnerabilidad en la función de subir archivos del sitio. Esa función no es un adorno, es una necesidad en una tienda que vende seguros, programas de viaje y pedidos especiales, porque el cliente necesita enviar un documento o una foto. Pero es al mismo tiempo el único lugar del sitio donde un visitante escribe un archivo en el disco del servidor, y eso significa que la frontera entre «contenido» y «código» pasa a ser una cuestión de configuración y no de intención.

La condición técnica que hace repetitivo este tipo de vulnerabilidad es simple: el servidor debe decidir si el archivo subido es una imagen o un documento, debe decidir dónde se guarda y debe decidir si se puede ejecutar. Cuando el archivo se guarda en una carpeta donde el servidor puede ejecutar lo que contiene, o cuando se acepta un tipo de archivo que no se esperaba, la subida se convierte en ejecución. La empresa no publicó detalles técnicos sobre la forma de la vulnerabilidad, y esa falta impide a otras saber si están expuestas.

La cronología es el segundo capítulo del incidente. Según el resumen, la empresa descubrió el acceso no autorizado el 7 de diciembre, pero la primera sustracción fue el 3. Es decir, pasaron cuatro días entre la salida de los datos y su descubrimiento, y la segunda sustracción ocurrió el mismo día del descubrimiento, lo que significa que el atacante seguía activo mientras la empresa empezaba a investigar.

El grupo que cree estar fuera de la lista es aquí el más importante. El comunicado dice que los afectados son quienes fueron socios del «club Montbell» entre el 1 de octubre de 2015 y el 3 de diciembre de 2026, y todos los que presentaron una solicitud o hicieron un trámite en el sitio. Eso incluye a quienes lo hicieron a través de la pasarela Furusato Nozei, el sistema japonés de donaciones tributarias locales en el que el donante entrega sus datos para recibir regalos de municipios rurales. El resultado es que municipios como Happo y Oyama publicaron avisos a sus vecinos, aunque los datos no se robaron de los sistemas de los municipios sino de una tienda privada.

Lo filtrado merece detalle porque determina el tipo de riesgo siguiente. Según el comunicado, incluye nombre, dirección, teléfono, sexo, fecha de nacimiento, correo electrónico, número de cliente, identificador de acceso, número de puntos y la contraseña guardada en un formato no reversible. Para quienes hicieron solicitudes de Furusato Nozei incluye también la dirección registrada en el registro de residentes. Sobre las tarjetas, la empresa dice que no conserva el número completo ni el código de seguridad, y que lo filtrado son los dos primeros dígitos, los últimos tres o cuatro y la fecha de caducidad.

El punto sobre las contraseñas es el más importante en la práctica, porque afecta a personas a las que la tienda no afecta. Una contraseña guardada en formato no reversible no se lee directamente, pero se adivina si es débil, y va acompañada de un correo electrónico. Quien usa la misma contraseña en su correo o en otra tienda se convierte en objetivo de una cadena que empieza en una tienda de artículos de viaje y termina en su cuenta bancaria.

La empresa anunció medidas que merecen leerse como una confesión: la autenticación en dos pasos pasó a ser obligatoria después de ser opcional, el mínimo de la contraseña subió de ocho a doce caracteres, se cerró la sesión de todos los usuarios, quien guardó una tarjeta debe introducir sus datos de nuevo, y una parte grande del sitio siguió detenida después de reabrir la tienda y parte de la página de cuenta el 18 de diciembre. Cada una de esas medidas podía haber existido antes del incidente, y su precio era conocido.

La decisión que necesita un responsable de tienda electrónica se resume en cinco pasos. El primero, inventariar cada función que acepta un archivo del visitante, porque son los puntos de escritura en el servidor. El segundo, asegurar que los archivos se guardan donde no se ejecuta nada, y que los tipos aceptados están definidos por una lista y no por una regla general. El tercero, vigilar lo que sale del servidor y no solo lo que entra, porque la salida de cuatro millones de registros no es un evento silencioso si hay alguien mirando. El cuarto, hacer obligatoria la autenticación en dos pasos antes del incidente y no después. El quinto, que la tienda publique una explicación clara del tipo de vulnerabilidad después del arreglo, porque ocultarla deja a otras tiendas en la misma oscuridad.

Hay una lección sobre los municipios pequeños. Una pasarela de donaciones de una tienda privada se convirtió en camino hacia los datos de los vecinos de un municipio, y el municipio no tiene contrato con la tienda ni sabe cómo guarda sus datos. Es un modelo que se repite: una institución pública pequeña usa una plataforma privada para recoger datos de ciudadanos, y queda responsable de informar e incapaz de controlar.

Lo que no se sabe: si se usaron las contraseñas filtradas, si alguien conoce con precisión la causa de la vulnerabilidad, y cuántos solicitantes de Furusato Nozei resultaron afectados. Lo establecido es que una función de subida de archivos fue la entrada, que pasaron cuatro días entre el robo y el descubrimiento, que medidas que podían estar en pie antes del incidente se hicieron obligatorias después, y que datos de municipios rurales estaban guardados en una tienda privada.

Más en este sitio: la multa de 2,7 millones a una empresa de reparto, las ocho fallas de MiCollab y el backdoor de los routers.

También en árabe: النسخة العربية.
