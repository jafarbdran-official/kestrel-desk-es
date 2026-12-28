---
title: "Electrolux: un script malicioso estuvo tres meses y medio activo, y la empresa lo descubrió el día de Navidad"
date: "2026-12-27"
category: "Filtraciones de datos"
slug: "electrolux-australia-checkout-skimming"
summary: "La sueca Electrolux, fabricante de electrodomésticos, dijo el domingo 27 de diciembre que unos 18.000 clientes podrían estar afectados por un ciberataque que robó sus datos, incluidos datos de tarjetas de pago, en cinco de sus tiendas en línea en Australia, según informó Reuters y recogió la agencia australiana AAP."
cover: "/assets/covers/electrolux-australia-checkout-skimming.webp"
tags: ["Tecnología", "Filtraciones de datos"]
---

La empresa dijo en un comunicado que investiga un incidente «con un script malicioso» colocado sin autorización «usando un acceso en poder de uno de nuestros proveedores», que el script redirigía a los clientes a un formulario no autorizado que pedía nombre, correo y dirección postal, teléfono y datos de tarjeta, y que los datos podrían haber sido «recogidos fraudulentamente por el tercero malicioso» entre el 1 de septiembre y el 25 de diciembre.

La empresa dijo que resolvió el problema, que afectó sobre todo a tiendas de repuestos y accesorios, el sábado, que las tiendas funcionan desde entonces incluido el pago, que añadió medidas de seguridad y aumentó la vigilancia, que empezará a contactar a los clientes que puedan estar afectados en cuanto tenga claridad sobre sus datos de contacto, y les aconsejó revisar los extractos de sus tarjetas y hablar con sus bancos sobre cualquier operación sospechosa.

El número más importante de la noticia no es 18.000 sino la duración: del 1 de septiembre al 25 de diciembre. El script estuvo activo unos tres meses y medio, atravesó una temporada de compras completa y se descubrió solo el día de Navidad, un día en que los equipos trabajan con menos gente. Eso lleva a la pregunta que debe hacerse cualquier responsable: ¿qué estaba vigilando el pago todo ese tiempo?

La condición técnica aquí no es una falla del software de la tienda sino de la relación con un proveedor. El comunicado dice que el script se colocó usando un acceso en poder de una empresa proveedora, es decir que la puerta no se rompió desde fuera sino que se abrió desde dentro de la cadena de suministro. Ese acceso no aparece en registros de inicios de sesión extraños, porque es un inicio legítimo con una cuenta legítima, y no aparece en la revisión del cortafuegos, porque no es un ataque al cortafuegos. Aparece solo si alguien vigila lo que se carga en la página de pago, no quién entra en la red.

Lo que hace el caso más grave que su tamaño es que el script no robó una base de datos, interceptó lo que el cliente escribía en ese momento. La diferencia importa: una base se roba una vez y se cierra la puerta, mientras un formulario falso sigue funcionando mientras alguien escriba en él, recogiendo tarjeta tras tarjeta.

¿Quién está realmente expuesto? Quien compró en una de las cinco tiendas y pagó con tarjeta en ese periodo, muy probablemente un cliente que busca un repuesto para un aparato viejo, alguien que llega a la tienda por una búsqueda y no por publicidad, que puede no haber comprado nunca a la empresa y no volverá. ¿Quién cree estar expuesto y no lo está? Quien compró un aparato Electrolux en otro comercio, y quien leyó «Electrolux» y supuso que toda la empresa global estaba afectada, cuando el comunicado se refiere a las tiendas australianas y al servicio de repuestos.

Merece nota que el incidente se sitúa en una ola australiana conectada: Reuters informó de que Kmart y Aldi comunicaron ataques separados en la misma semana, de que el ministerio del Interior fue atacado en varios servicios en línea, y de que Woolworths sufrió ataques a principios de diciembre que alteraron su distribución y sus tiendas y le obligaron a cerrar su servicio en línea. Una empresa que trata un incidente así como algo aislado pierde el punto de que los atacantes prueban el mismo script en muchos sitios a la vez.

La decisión que debe tomar un responsable de una tienda en línea árabe se reduce a cuatro puntos. Primero, vigilar lo que se carga en la propia página de pago, no solo quién entra en la red, porque este tipo de ataque funciona desde dentro de la página. Segundo, limitar el acceso de proveedores al mínimo y revocarlo al terminar el trabajo, porque una cuenta antigua de proveedor aún activa es una puerta abierta con nombre legítimo. Tercero, revisar automáticamente cada cambio en la página de pago contra una copia de referencia, porque un script que redirige a otro formulario es un cambio detectable si alguien compara. Cuarto, probar el pago desde fuera con regularidad, es decir comprar como compra un cliente y observar a dónde van los datos, porque una prueba interna no ve lo que ve el navegador. A ello se añade una cláusula contractual con cada proveedor: quién tiene acceso, a qué parte, cuándo se revoca y quién asume el coste de un incidente si su acceso se usa, porque una empresa que no sabe quién abre su puerta no puede cerrarla.

Para el cliente, los pasos concretos son: revisar el extracto de los últimos cuatro meses buscando una operación que no reconozca, avisar al banco de inmediato, pedir una tarjeta nueva si pagó en una de estas tiendas en ese periodo, y desconfiar de un mensaje que cite detalles de un pedido antiguo, porque quien recogió la tarjeta recogió con ella el nombre, la dirección y el teléfono.

Lo que no sabemos todavía: cuántos de los 18.000 pagaron realmente, si los datos se publicaron o siguen con el atacante, qué proveedor tenía ese acceso y si se le ha dicho que su cuenta fue usada. La empresa dice que la investigación continúa.
