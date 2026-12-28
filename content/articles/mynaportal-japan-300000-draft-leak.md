---
title: "Japón: se filtran datos de 300.000 personas de Mynaportal y la mayoría son solicitudes nunca presentadas"
date: "2026-12-27"
category: "Filtraciones de datos"
slug: "mynaportal-japan-300000-draft-leak"
summary: "La Agencia Digital de Japón anunció el 25 de diciembre que los datos de unas 300.000 personas podrían haberse filtrado del portal gubernamental Mynaportal, tras un acceso no autorizado al sistema de solicitudes en línea y al servicio de ventanilla única para constituir empresas."
cover: "/assets/covers/mynaportal-japan-300000-draft-leak.webp"
tags: ["Tecnología", "Filtraciones de datos"]
---

El detalle que merece una pausa es el origen de los datos filtrados. La agencia dice que lo que pudo filtrarse es parte de los datos de solicitudes de servicios municipales y de constitución de empresas, concretamente «cuando la solicitud se interrumpió sin completarse». Es decir, datos que sus titulares introdujeron y luego abandonaron, cerraron la página o no terminaron en el último paso, permanecieron guardados en el servidor, y el tercero no autorizado llegó a ellos.

Las cifras publicadas: unos 300.000 nombres y direcciones, el número de identidad nacional My Number de unas 9.000 personas y un número de cuenta bancaria de unas 11.000, con correos y teléfonos aún en recuento. Señaló que información como el importe del depósito no se filtró y que las cuentas para recibir dinero público no se vieron afectadas.

Conviene leer esas cifras en contexto: hay unos 87 millones de personas registradas en el sistema, según la agencia France-Presse citando al ministro de Transformación Digital, Toshiharu Furukawa, así que los afectados son una parte pequeña de una base enorme. Eso no reduce el incidente, pero muestra que el daño no está en el volumen sino en el tipo de campo: un número de identidad nacional y una cuenta bancaria en un expediente que nunca se completó.

La condición técnica aquí no es una vulnerabilidad oscura sino una decisión de diseño. El sistema guarda el borrador de la solicitud en el servidor para que el usuario vuelva a él, lo que en sí es una ventaja. El problema es que el borrador contiene campos sensibles, el número de identidad y el número de cuenta, y que su plazo de conservación no depende ni de la voluntad de su titular ni de una necesidad real. Un atacante no necesita entrar en la base central si rutas antiguas abiertas llevan las mismas copias.

Lo que no fue alcanzado es la parte tranquilizadora del comunicado: el portal, el sistema de la tarjeta de seguro médico y el sistema de información fiscal y de pensiones no fueron vulnerados según la agencia, y la separación de red entre el sistema de solicitudes y aquellos aparece en el diagrama publicado. Eso significa que el diseño segmentado limitó la propagación y que lo que se rompió fue la capa frontal y las solicitudes.

¿Quién está realmente expuesto? Tres tipos. El solicitante que no terminó: sus datos están guardados sin su conocimiento y puede no saber que está afectado porque, en su visión, nunca presentó nada. El que completó: sus datos están en el sistema principal y el riesgo es menor mientras la protección allí se mantenga. Y la autoridad local que recibe las solicitudes: los datos se recogieron en su nombre y el daño aparece en la confianza pública en sus servicios, no solo en sus sistemas.

Un paso práctico para cualquier afectado: los datos filtrados no permiten extraer expedientes fiscales o de pensiones con el número de identidad solo, según la agencia, pero sí permiten un correo convincente que suplante a la agencia. La agencia dijo claramente que no pide contraseñas ni datos de tarjetas por correo o teléfono, y esa frase es lo que debe recordar quien reciba una llamada pidiendo «actualizar sus datos».

La decisión que necesita un responsable de un servicio público digital cabe en cinco puntos. Primero: ¿guardamos campos sensibles en los borradores de solicitud o los recogemos solo en el último paso, cuando la solicitud está completa, porque un campo que no se guarda no se filtra? Segundo: ¿tenemos plazo de borrado para borradores abandonados, 24 horas o siete días, o se quedan para siempre? Tercero: ¿está el camino frontal aislado de las bases sensibles o basta una consulta para llegar a ellas? Cuarto: ¿vigilamos anomalías en las solicitudes, porque varios errores en un solo día eran una señal disponible antes de descubrir la brecha? Quinto: ¿notificamos a los realmente afectados y a quienes no saben que lo están, porque la notificación incluye a alguien que cree que nunca presentó nada?

Una dimensión de esto afecta a la región árabe más que a Japón: muchos gobiernos árabes trasladaron sus servicios a portales unificados en los últimos años, muchos de esos portales guardan borradores, y muchos recogen el número de identidad en el primer paso antes de comprobar si la solicitud es siquiera elegible. La pregunta que plantea Mynaportal es: ¿sabemos cuántos borradores abandonados con números de identidad hay ahora en nuestros servidores y quién puede llegar a ellos?

Y hay que decir lo que el comunicado no dice: la agencia no ha explicado cómo entró el atacante, quién era, ni si fue una vulnerabilidad conocida o credenciales robadas. El comunicado cita una investigación en curso y promete actualizaciones, y no da una cifra definitiva de afectados. Lo establecido es que los servicios están caídos desde el 19 de diciembre, que la admisión llegó seis días después del apagado y que las cifras publicadas son preliminares.

La lección más allá de Japón: lo peor de una filtración no es lo robado sino lo conservado sin motivo. Una solicitud que nunca se presentó no es un expediente público y no debería tratarse como tal.
