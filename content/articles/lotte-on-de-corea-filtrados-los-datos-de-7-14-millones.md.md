---
title: "Lotte On de Corea: filtrados los datos de 7,14 millones de socios, incluidas contraseñas de entrada compartidas y códigos de despacho aduanero"
date: "2026-12-13"
category: "Tecnología"
slug: "lotte-on-de-corea-filtrados-los-datos-de-7-14-millones"
summary: "Lotte On, la plataforma de comercio electrónico operada por Lotte Shopping en Corea del Sur, ha informado de que los datos de unos 7,14 millones de socios quedaron expuestos en un incidente que comenzó el 5 de diciembre, según Yonhap, Chosun y Financial News."
cover: "/assets/covers/lotte-on-de-corea-filtrados-los-datos-de-7-14-millones.webp"
tags: ["Tecnología"]
---

En un aviso en su web el 10 de diciembre, la empresa dijo que confirmó la filtración de datos de clientes hacia las 10:00 del 5 de diciembre mediante acceso externo no autorizado, y que el ataque usó «llamadas al sistema anómalas» desde fuera de la compañía para realizar inicios de sesión ilegales. Afirmó que el número de socios afectados identificados hasta ahora es de unos 7,14 millones, que 3,36 millones de ellos solo tenían expuesta su Información de Conexión, usada para identificar a una persona, y que 3,78 millones tenían además información de membresía expuesta.

Ahí se ve la diferencia entre brechas, porque la lista de campos expuestos es más amplia de lo que un lector esperaría: nombre, número de móvil, correo electrónico, identificador de usuario, fecha de nacimiento, sexo, número de cliente de LOTTE Members, código personal de despacho aduanero, información de entrega y dirección de envío con números de contacto, la contraseña compartida de entrada del edificio, información de cuenta de reembolso y detalles de pedidos.

Dos campos de esa lista merecen atención especial. El primero es la contraseña compartida de entrada, el código que abre la puerta de un edificio o complejo residencial y que normalmente comparten todos los residentes. Su filtración no afecta solo a su titular sino a todos los que viven en el mismo edificio, porque entrega el conocimiento del código que se supone que protege una entrada física. El segundo es el código personal de despacho aduanero, un identificador usado en trámites aduaneros y aprovechado para suplantar a alguien al importar envíos o actuar en su nombre.

Lotte On dijo que supo del incidente hacia el 7 de diciembre, bloqueó de inmediato la dirección IP y la vía de acceso del atacante, lo denunció ante organismos como la Agencia de Internet y Seguridad de Corea y la Comisión de Protección de Datos Personales, y pidió a la policía investigar la causa y si hubo más daños. Añadió que está notificando a los clientes en su web y enviando avisos individuales, y que realiza una investigación completa de las interfaces de programación usadas para conectarse con sistemas externos.

En un comunicado recogido por los periódicos coreanos, Choo Dae-sik, consejero delegado de Lotte E-commerce, dijo: «Pido disculpas sinceramente por no haber podido proteger la valiosa información personal de nuestros clientes», y añadió que la empresa evitaría más filtraciones y la propagación del daño y reforzaría su sistema de seguridad para que el incidente no se repita.

La empresa señaló que limitaciones técnicas le impiden identificar qué campos se filtraron para cada cliente concreto, así que notificó a todos todos los campos que podrían haberse expuesto. Esa elección es comprensible en nombre de la transparencia, pero pone la carga sobre el socio: a quien recibe una lista de diez campos no sabe cuáles le aplican, así que tiene que tratarlos todos como expuestos.

La pregunta que se impone aquí es por qué una plataforma de comercio electrónico guarda siquiera el código de entrada compartido de un edificio residencial. La respuesta habitual es que se pide para facilitar el reparto, para que el repartidor pueda abrir la puerta del edificio y entregar el pedido. Es un ejemplo claro de un intercambio hecho por una pequeña comodidad, cuyo precio resulta ser datos de personas que nunca aceptaron que se guardaran en un sitio que no controlan. Las plataformas que piden ese campo saben que no es dato de pago ni de identidad, así que lo archivan como «información de entrega», cuando en realidad es una llave de una casa.

El momento también merece atención: la filtración ocurrió en la mañana del 5 de diciembre y la empresa lo supo hacia el 7. Dos días completos antes de bloquear la vía de acceso. No es necesariamente negligencia, porque la detección depende de lo que vean los sistemas de vigilancia, pero explica por qué el volumen de datos expuestos es mayor en incidentes descubiertos por casualidad o por una queja externa que por una alerta interna.

En términos de daño real, la parte más peligrosa de esta filtración no es el correo ni la fecha de nacimiento sino la combinación de datos de identidad, dirección de casa, código de entrada y cuenta de reembolso. Esa combinación basta para construir una llamada convincente, para pedir un reembolso a una cuenta que la víctima no posee, o para presentarse ante un vecino como alguien que conoce el código de la puerta.

En cuanto a la respuesta, lo primero que debería hacer una persona afectada es cambiar el código de entrada compartido si es posible, avisar a la administración del edificio si no lo es, cambiar la contraseña de Lotte y de cualquier otra cuenta que use la misma, vigilar cualquier solicitud de reembolso o envío a su nombre, y desconfiar de los mensajes que le pidan confirmar datos de pago en las próximas semanas.

La pregunta que se repite en los incidentes coreanos y en otros sigue siendo: ¿cómo se leen registros de este tamaño a través de «llamadas anómalas»? La respuesta habitual es que una interfaz interna confió en su origen sin verificarlo lo suficiente, y que la vigilancia miraba el número de peticiones y no su forma. La investigación completa de las interfaces que anunció la empresa apunta a esa misma posibilidad.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
