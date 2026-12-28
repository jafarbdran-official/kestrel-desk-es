---
title: "Japón: un portal para consultar ahorros de jubilación guardaba números de cuenta y 850 PIN, y el número pequeño es el riesgo grande"
date: "2026-12-25"
category: "Tecnología"
slug: "japon-un-portal-para-consultar-ahorros"
summary: "El banco Sumitomo Mitsui Trust anunció el 21 de diciembre que su portal Sumitomo Mitsui Trust Life Guide y sistemas relacionados sufrieron un acceso no autorizado y que la información de clientes puede haberse filtrado, según ASCII.jp el 22 de diciembre y Japanities el mismo día, citando el anuncio japonés."
cover: "/assets/covers/japon-un-portal-para-consultar-ahorros.webp"
tags: ["Tecnología"]
---

El banco Sumitomo Mitsui Trust anunció el 21 de diciembre que su portal Sumitomo Mitsui Trust Life Guide y sistemas relacionados sufrieron un acceso no autorizado y que la información de clientes puede haberse filtrado, según ASCII.jp el 22 de diciembre y Japanities el mismo día, citando el anuncio japonés. Los datos afectados alcanzan unos 3,77 millones de registros: unos 3,6 millones de planes de pensiones de aportación definida y cerca de 170.000 solicitudes de planes de ahorro.

El banco dijo que detectó el acceso no autorizado el 18 de diciembre y desconectó el sitio afectado de las redes externas, que el 19 de diciembre encontró rastros de que un tercero había visto datos de clientes, y que investiga si los datos salieron. Indicó que los registros de pensiones incluyen nombres, fechas de nacimiento y números básicos de pensión, y que para unas 210.000 personas que reciben prestaciones los datos incluyen también los importes y los números de las cuentas bancarias a las que se pagan. Los registros de ahorro incluyen nombres, fechas de nacimiento e importes ahorrados, y en 850 casos el PIN de la tarjeta de efectivo puede haberse filtrado. El banco dijo que tomó medidas de protección para las cuentas cuyos PIN pueden haberse filtrado, que contacta directamente con sus titulares y que hasta el anuncio no se había confirmado ningún uso indebido ni daño financiero.

La noticia puede leerse como un incidente grande o como un incidente preciso, y la diferencia entre ambas lecturas merece una pausa. Quien lee 3,77 millones supone que el riesgo está repartido por igual, pero el riesgo real se concentra en tres campos pequeños: los números de cuenta de quienes reciben prestaciones, los números básicos de pensión y el PIN de 850 tarjetas. El incidente grande no está en los números grandes sino en los campos que abren dinero o prueban identidad.

La condición técnica que lo hizo posible no es compleja: un portal que el titular de una pensión usa para ver su saldo y presentar una solicitud de ahorro, de modo que datos de identidad y datos financieros se reúnen en un lugar al que el usuario llega desde fuera. El error estructural es que un campo como el PIN de una tarjeta no debería estar en la base de datos de un portal de consulta, porque el portal necesita mostrar un saldo, no dispensar efectivo. Que ese campo esté donde no hace falta significa que cualquier fallo en ese lugar se convierte en un fallo en el dinero directamente.

¿Quién está realmente expuesto? El titular que recibe prestaciones, porque su número de cuenta y el importe de su prestación son conocidos por quien leyó el registro, una combinación que se usa en un mensaje de phishing convincente que dice: somos el banco, hay una actualización de tus datos de transferencia. Luego los 850 titulares de tarjeta, porque el PIN junto al número permite un retiro antes de que nadie lea un aviso. Para los millones restantes el riesgo es de marketing y phishing, no de retiro directo, lo que no los hace seguros sino distintos.

¿Quién cree estar expuesto y no lo está? Todo cliente del banco que no usa este portal concreto. El portal concierne a miembros de pensiones de aportación definida y a solicitantes de planes de ahorro, y el banco tiene otros servicios no mencionados en el anuncio. Confundir un banco cuya portal fue vulnerado con todas las cuentas del banco expuestas daña más la confianza que el dinero y aparta a la gente de la acción correcta.

La frase que merece más atención del anuncio es que no se ha confirmado ningún daño financiero. Es una frase sobre el tiempo, no sobre la seguridad: significa que hasta el 21 de diciembre no había aparecido rastro, no que no vaya a aparecer. En incidentes con PIN y números de cuenta, el rastro suele aparecer semanas después, cuando los datos se usan en un intento de retiro o transferencia, y por eso la respuesta correcta no termina con el anuncio.

La decisión que debe tomar un responsable de una institución financiera árabe ante un caso semejante se reduce a cuatro puntos. Primero, separar los datos de movimiento de los datos de visualización: el PIN y los números de cuenta completos no se guardan en un sistema desde el que se muestra un saldo. Segundo, determinar qué no necesita realmente el portal y enmascararlo o eliminarlo, porque cada campo extra es una obligación permanente. Tercero, vigilar patrones y no solo incidentes: que un tercero vea grandes volúmenes de datos en poco tiempo es una señal visible antes de que llegue la reclamación. Cuarto, un plan de notificación que separe a quien debe cambiar un PIN hoy de quien debe vigilar su cuenta, porque un aviso general único produce pánico o indiferencia.

Queda un punto sobre el sector financiero de la región: muchos portales que permiten ver un saldo o presentar una solicitud almacenan más datos de los que muestran, porque se construyeron sobre una base de datos en lugar de dos sistemas. La diferencia entre ambos no es un coste adicional grande sino una decisión de diseño tomada antes del incidente, no después.

Lo que no sabemos: si los datos salieron realmente, cuántas personas abarcan los PIN tras la verificación, si se usaron y quién entró. El banco dijo que investiga, y esa es la respuesta honesta en esta etapa.

### Artículos relacionados

Emiratos: el plazo de los SMS termina el 31 de diciembre, y el falsificador del remitente trabajaba desde un intermediario, no desde la red

Egipto: 7,76 millones de registros de seis universidades públicas, y la pregunta parlamentaria correcta no es si la filtración es cierta

DIAS, el sistema interbancario griego: salieron números fiscales y cuentas bancarias, y la empresa califica la filtración de limitada
