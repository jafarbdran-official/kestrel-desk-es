---
title: "Japón: un portal para consultar ahorros de jubilación contenía números de cuenta y 850 PIN, y la cifra pequeña es el riesgo grande"
date: "2026-12-25"
category: "Filtraciones de datos"
slug: "japan-sumitomo-mitsui-trust-portal-850-pins"
summary: "Sumitomo Mitsui Trust Bank anunció el 21 de diciembre que su portal en línea Sumitomo Mitsui Trust Life Guide y sistemas relacionados sufrieron un acceso no autorizado y que información de clientes pudo filtrarse. Los datos alcanzan unos 3,77 millones de registros."
cover: "/assets/covers/japan-sumitomo-mitsui-trust-portal-850-pins.webp"
tags: ["Japón", "banca", "ahorro para la jubilación", "PIN", "sector financiero"]
---

Sumitomo Mitsui Trust Bank anunció el 21 de diciembre que su portal en línea Sumitomo Mitsui Trust Life Guide y sistemas relacionados sufrieron un acceso no autorizado y que información de clientes pudo filtrarse —según ASCII.jp el 22 de diciembre y Japanities el mismo día, citando el anuncio japonés—. Los datos implicados alcanzan unos 3,77 millones de registros: unos 3,6 millones relativos a pensiones de aportación definida y unas 170.000 solicitudes de planes de ahorro.

El banco dijo que detectó el acceso no autorizado el 18 de diciembre y desconectó el sitio afectado de las redes externas, que el 19 de diciembre encontró rastros de que un tercero había visto datos de clientes, y que investiga si los datos fueron extraídos. Los registros de pensiones incluyen nombres, fechas de nacimiento y números básicos de pensión, y para unas 210.000 personas que reciben pagos también los importes y los números de las cuentas en las que se abonan. Los registros de ahorro incluyen nombres, fechas de nacimiento e importes ahorrados, y en 850 casos el PIN de la tarjeta pudo filtrarse. El banco dijo haber tomado medidas de protección para las cuentas afectadas, contactar directamente a sus titulares, y que hasta el anuncio no se había confirmado uso indebido ni daño financiero.

La noticia puede leerse como un incidente enorme o como uno preciso, y la diferencia entre ambas lecturas merece una pausa. Quien lee 3,77 millones supone un riesgo repartido por igual, pero el riesgo real se concentra en tres campos pequeños: los números de cuenta de los beneficiarios, los números básicos de pensión y el PIN de 850 tarjetas. El incidente grande no está en las cifras grandes sino en los campos que abren dinero o prueban identidad.

La condición técnica no es compleja: un portal donde un titular ve un saldo y presenta una solicitud de ahorro, de modo que datos de identidad y datos financieros se reúnen en un lugar accesible desde fuera. El error estructural es que un campo como el PIN de una tarjeta no debería estar en la base de datos de un portal de consulta, porque el portal debe mostrar un saldo, no dispensar efectivo. Que ese campo esté donde no se necesita hace que cualquier fallo en ese lugar sea un fallo sobre el dinero.

¿Quién está realmente expuesto? El beneficiario de pagos, porque su número de cuenta y el importe son conocidos por quien leyó el registro, una combinación que sirve para un mensaje de phishing convincente: aquí el banco, hay una actualización de sus datos de transferencia. Luego los 850 titulares de tarjetas, porque el PIN junto al número de tarjeta significa un reintegro antes de que nadie lea un aviso. Para los otros millones el riesgo es publicidad y phishing más que reintegro directo, lo que no los hace seguros, sino con un riesgo distinto.

¿Quién cree estar expuesto sin estarlo? Todo cliente del banco que no usa este portal concreto. El portal afecta a miembros de pensiones de aportación definida y solicitantes de planes de ahorro, y el banco tiene otros servicios no mencionados en el anuncio. Confundir «un banco cuyo portal fue comprometido» con «todas las cuentas del banco están expuestas» daña más la confianza que el dinero y aleja de la acción correcta.

La frase que más atención merece del anuncio es «no se ha confirmado daño financiero». Es una frase sobre el tiempo, no sobre la seguridad: significa que no había aparecido rastro al 21 de diciembre, no que no vaya a aparecer. En incidentes con PIN y números de cuenta el rastro suele aparecer semanas después, cuando los datos se usan en un reintegro o una transferencia, y por eso la respuesta correcta no termina con el anuncio.

La decisión que un responsable de una institución financiera árabe ante un caso similar debería tomar se reduce a cuatro puntos. Primero separar los datos de movimiento de los de consulta: el PIN y los números de cuenta completos no se guardan en un sistema desde el que se muestra un saldo. Segundo determinar qué no necesita el portal y enmascararlo o eliminarlo, porque cada campo extra es una obligación permanente. Tercero vigilar patrones y no solo incidentes: un tercero que consulta grandes volúmenes en poco tiempo es una señal visible antes de la reclamación. Cuarto un plan de notificación que distinga quién debe cambiar un PIN hoy de quién debe vigilar una cuenta, porque un aviso general único produce o pánico o indiferencia.

Queda un punto sobre el sector financiero de la región: muchos portales que permiten ver un saldo o presentar una solicitud guardan más datos de los que muestran, porque se construyeron sobre una sola base en lugar de dos sistemas. La diferencia no es un coste extra grande sino una decisión de diseño tomada antes del incidente, no después.

Lo que no sabemos: si los datos fueron realmente extraídos, a cuántas personas afectan los PIN tras la verificación, si se usaron y quién entró. El banco dice que investiga, y esa es la respuesta honesta en esta fase.
