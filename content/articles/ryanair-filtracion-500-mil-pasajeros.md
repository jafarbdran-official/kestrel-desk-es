---
title: "Ryanair: los datos de medio millón de pasajeros se filtraron a través de un proveedor de pagos, y el riesgo no es la tarjeta sino la referencia de reserva"
date: "2026-12-12"
category: "Tecnología"
slug: "ryanair-filtracion-500-mil-pasajeros"
summary: "Ryanair informó de que una brecha en un proveedor externo de servicios de pago, APEXX, expuso los datos personales de unos 500.000 pasajeros, incluidos nombres, datos de contacto y números de referencia de reserva. La aerolínea dijo que no se vio afectada ninguna información de pago y que sus propios sistemas informáticos no fueron comprometidos, según The Irish Times y Al Jazeera."
cover: "/assets/covers/ryanair-filtracion-500-mil-pasajeros.webp"
tags: ["Tecnología"]
---

La compañía dijo que trabaja estrechamente con APEXX para entender la naturaleza y el alcance del incidente y evaluar su impacto en las personas, que está notificando a todos los clientes afectados y que está aplicando medidas para proteger esas reservas frente a interferencias no autorizadas. Añadió que APEXX no está procesando ningún pago de Ryanair hasta que el incidente se resuelva por completo.

La frase ante la que vale la pena detenerse no es el número de afectados sino «proteger esas reservas frente a interferencias no autorizadas». La pregunta que muchos harán es cuál es el peligro si no se robaron los datos de la tarjeta. La respuesta es que lo que se filtró es la llave administrativa de la reserva, no el medio de pago. En la mayoría de las aerolíneas una reserva se gestiona con una referencia corta más un apellido, y quien tiene ambas puede abrir la reserva, cambiar un asiento, un vuelo o los datos de contacto y, a veces, pedir un reembolso o añadir servicios. La referencia de reserva es en la práctica una contraseña, pero no se trata como tal: es corta, permanente, nunca se cambia y se comparte por correo con todos los vinculados al viaje.

Eso no es teórico. En la mayoría de las webs de aerolíneas, introducir la referencia y el apellido abre la página de gestión de la reserva, desde la que se cambian asientos y equipaje, se añaden datos de contacto y se piden servicios de pago. Ahí no se pide un segundo factor, porque el diseño asume que quien tiene la referencia y el nombre es el pasajero. Ese supuesto era razonable cuando la referencia iba impresa en un papel entregado en mano; ya no lo es cuando la referencia pasa por proveedores de pago, intermediarios y correo electrónico.

Como los datos filtrados incluyen nombre, contacto y referencia de reserva a la vez, un atacante no necesita adivinar. Puede construir un mensaje que parezca venir de la aerolínea, con el nombre del pasajero, la fecha del viaje y la referencia, y pedirle que «confirme los datos de pago», «pague una diferencia de tarifa» o «actualice su información de viaje». Con esos datos, el mensaje de fraude se lee menos como un intento y más como un aviso oficial.

Eso produce la segunda capa de riesgo, que llega antes del propio vuelo: un pasajero que sabe que sus datos se filtraron se vuelve más dispuesto a colaborar con cualquiera que diga proteger su reserva. Las campañas que siguen a cada filtración explotan exactamente eso, no solo en los primeros días sino semanas después, cuando la gente ya olvidó el incidente y los datos filtrados siguen siendo válidos.

Ayuda separar quién está realmente expuesto. No todos los que alguna vez volaron con la aerolínea, sino quienes tienen una reserva actual o reciente hecha por la vía de pago afectada. Los de mayor riesgo son quienes tienen un vuelo en las próximas semanas, quienes reservaron para otros (y por tanto tienen varias reservas a nombre de terceros) y cualquiera que pagó por esa vía y aún no ha viajado. Quien ya viajó y tiene la reserva cerrada está menos expuesto, pero sus datos siguen en la filtración.

El reportaje de Al Jazeera añade que otras empresas informaron de incidentes similares en los mismos días, lo que sugiere que lo ocurrido no es un error aislado en un proveedor concreto sino presión sobre la propia capa de proveedores de pago. Esa capa en particular reúne una mezcla distinta de datos sensibles: ve nombres, contactos y referencias de pedido, puede ver parte de los datos de la tarjeta y opera en la unión de muchos sistemas que no controla.

La pregunta que hay que plantear a las aerolíneas no es «¿nos afectó?» sino «qué autoriza la referencia de reserva a quien la tiene». Si la referencia por sí sola basta para cambiar un vuelo o pedir un reembolso, entonces es una credencial y debería tratarse como tal: verificación adicional para cualquier cambio sensible, aviso inmediato al pasajero de cualquier cambio y capacidad de reemitir la referencia. Son medidas técnicas sencillas, pero chocan con una vieja costumbre del sector de tratar la referencia como información y no como autoridad.

Hay una lección más amplia sobre la cadena de pagos. La aerolínea dijo que sus propios sistemas no fueron vulnerados, lo cual es probablemente cierto, y no ayuda al pasajero. Desde el punto de vista del viajero, los datos sobre él estaban en manos de un tercero que trabajaba para la aerolínea, una parte con la que no tenía relación ni forma de evaluarla. Los pagos de viajes están llenos de esas partes: pasarelas, proveedores de servicios de viaje, intermediarios de distribución. A una empresa grande se la juzga ahora por lo que hace en sus bordes, no solo en sus propios servidores.

Lo que un viajero afectado debería hacer: no usar nunca un enlace de un mensaje que diga venir de la aerolínea, abrir la aplicación de la aerolínea o escribir su dirección a mano, revisar la reserva por sí mismo, denunciar de inmediato cualquier cambio que no hizo y negarse a cualquier llamada que pida un código de verificación o datos de tarjeta. Y si pagó por una vía compartida con otras reservas, debería revisar sus extractos en lugar de fiarse del relato de la aerolínea.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
