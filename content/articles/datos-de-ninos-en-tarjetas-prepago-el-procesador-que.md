---
title: "Datos de niños en tarjetas prepago: el procesador que nadie quiere nombrar"
date: "2026-12-17"
category: "Tecnología"
slug: "datos-de-ninos-en-tarjetas-prepago-el-procesador-que"
summary: "El 12 de diciembre, un procesador de tarjetas externo dijo a HyperJar, que emite tarjetas prepago para menores de 16 años vinculadas a la cuenta de un progenitor, que sus datos de clientes habían sido comprometidos. La empresa suspendió los pagos y las transferencias con tarjeta y el 14 de diciembre envió un correo a todos sus clientes."
cover: "/assets/covers/datos-de-ninos-en-tarjetas-prepago-el-procesador-que.webp"
tags: ["Tecnología"]
---

El 12 de diciembre, un procesador de tarjetas externo dijo a HyperJar, que emite tarjetas prepago para menores de 16 años vinculadas a la cuenta de un progenitor, que sus datos de clientes habían sido comprometidos. La empresa suspendió los pagos y las transferencias con tarjeta y el 14 de diciembre envió un correo a todos sus clientes. No ha dicho cuántas personas están afectadas ni ha nombrado al procesador comprometido.

Los datos implicados, según confirmó la empresa a The Register y según las copias del correo que tienen los clientes: nombres, direcciones postal y electrónica, teléfonos y algunos datos de tarjeta que, según el correo, incluyen el número y la fecha de caducidad. HyperJar dice que no encontró pruebas de que se accediera a los CVV ni a los PIN, y que la fecha de nacimiento del niño no estaba entre los datos.

Esa última tranquilidad merece una segunda mirada. El correo argumenta que, como no se accedió a la fecha de nacimiento, los datos de un niño «no pueden identificarse como pertenecientes a un niño». Eso puede sostenerse dentro de algunos sistemas, pero significa poco cuando el dato es el nombre de un niño, su dirección y un número de tarjeta emitido bajo un producto hecho para niños. El vínculo está en la naturaleza del producto, no en un campo de fecha de nacimiento.

### Cuánto vale todavía un número de tarjeta sin CVV

La falta del CVV baja el riesgo; no lo reduce a cero. Un número de tarjeta con fecha de caducidad basta para algunos intentos sin tarjeta presente en comercios que no exigen el código, y basta para una selección convincente: un mensaje con el nombre y el número que pide «confirmar» más datos. Y como aquí los titulares son niños, la persona realmente atacada es el progenitor, que tiene la cuenta y el correo.

El lado del dinero es distinto del lado de los datos, y esa distinción importa. Los fondos en las cuentas de HyperJar están en una entidad de dinero electrónico regulada y no se ven afectados, dice la empresa, y cualquier pago no autorizado se reembolsa íntegro. Un reembolso no devuelve datos que ya salieron.

### Cómo cae un procesador

Un procesador no es una sola caja. Detrás hay API de comercios, paneles administrativos, ficheros de pago por lotes movidos con horario y subprocesadores que ejecutan un componente de la cadena. Cada eslabón es una puerta, y la mayoría nunca recibe la revisión de seguridad que sí recibe la superficie que ve el cliente. Cuando se compromete un procesador, el atacante no recibe los datos de un comercio. Recibe una tabla que une la tarjeta con el comercio y con la fecha.

El caso español también tiene media historia buena. Redsys dijo que no detectó actividad fraudulenta derivada del incidente, mientras la prensa informó de que se detectaron y bloquearon intentos de pago fraudulento por valor de entre 200 y 300 millones de euros. Detectar y bloquear es la diferencia entre una brecha gestionada y una que se convierte en pérdidas directas.

### Un procesador, todo lo que hay detrás

El aviso no nombra al procesador, y no hay razón técnica para ocultarlo. Pero el incidente no está solo esta semana. El 11 de diciembre, tres aerolíneas revelaron brechas causadas por una intrusión en un proveedor de pagos compartido, APEXX: Ryanair con unos 500.000 clientes, Jet2 con unos 75.000 y Virgin Atlantic con unos 100. En España, Redsys, el principal procesador de pagos del país, reveló un ataque que detectó el 30 de noviembre, y la prensa local situó la cifra en torno a 500.000 tarjetas, 397.000 nacionales y 103.000 internacionales.

Ese es el patrón. El comercio endurece su propia puerta, el procesador guarda datos de miles de comercios, y cuando cae un procesador caen con él marcas que no tienen nada en común. El consumidor recibe entonces tres o cuatro correos de disculpa en la misma semana de empresas que no puede relacionar entre sí.

### Los datos de menores en concreto

Los datos de menores pesan distinto porque el mal uso aparece años después. Un niño no vigila un extracto, no lee un informe de crédito y no nota que su nombre se usó para abrir una cuenta. El daño aparece cuando pide un préstamo o una línea de teléfono y encuentra un rastro que no creó. Por eso la línea más silenciosa del correo, la que dice que la fecha de nacimiento no se tocó, necesitaba una explicación más larga y no una cláusula.

### Divulgación sin cifras

HyperJar dijo lo que sabía: qué campos estaban implicados, cuáles no se tocaron y qué servicios restauró. Las transferencias y los pagos con chip y PIN han vuelto; las compras en línea seguían suspendidas al escribir esto. Pero no dijo cuántos clientes, qué procesador ni cómo entró el atacante. En un incidente con datos de niños, el silencio sobre la cifra no es un detalle administrativo.

El tiempo aquí fue bueno para el estándar habitual: dos días entre que el procesador informó a HyperJar y la empresa informó a los clientes. Pero la velocidad no fue del todo elección de HyperJar; la marcó el procesador que le informó. En este modelo un cliente sabe lo que sabe el último eslabón de la cadena, y es otra razón para insistir en las tres preguntas que nadie ha respondido aún.

Para los consumidores, tres pasos prácticos: tratar como hostil cualquier mensaje que pida datos de tarjeta o un código, vigilar el extracto en las próximas semanas y sustituir la tarjeta si está guardada en comercios en línea. Para las empresas, la pregunta que fuerza esta semana entera es: quién guarda los datos de nuestros clientes en nuestro nombre, bajo qué contrato y qué aviso nos llega si les comprometen.

La pregunta más difícil es estructural. Un servicio de pago que sirve a cientos de comercios convierte un solo incidente en un evento del sector. Hasta que las reglas de divulgación lleguen a un nivel que permita a un cliente saber quién tiene su tarjeta, las cartas seguirán llegando tarde y con las menos cifras posibles.

Más en este sitio: las reservas de Frontier en el servidor del atacante, la brecha de Pizza Hut Japón y la brecha de CDS Superstores.
