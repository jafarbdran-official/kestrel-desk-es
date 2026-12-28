---
title: "La contraseña se capturó mientras navegabas: qué dice realmente el aviso de Cdiscount"
date: "2026-12-18"
category: "Tecnología"
slug: "la-contrasena-se-capturo-mientras-navegabas-que-dice"
summary: "El 15 de diciembre la empresa francesa de comercio electrónico Cdiscount envió a sus clientes una carta avisando de que su sitio había sufrido un ciberataque que provocó el robo de datos personales. La carta, vista por franceinfo de Radio France, dice que los servicios de ciberseguridad de Cdiscount detectaron que el sitio «fue objeto de un acto malicioso externo», y que «los datos que introdujiste al navegar por…"
cover: "/assets/covers/la-contrasena-se-capturo-mientras-navegabas-que-dice.webp"
tags: ["Tecnología"]
---

El 15 de diciembre la empresa francesa de comercio electrónico Cdiscount envió a sus clientes una carta avisando de que su sitio había sufrido un ciberataque que provocó el robo de datos personales. La carta, vista por franceinfo de Radio France, dice que los servicios de ciberseguridad de Cdiscount detectaron que el sitio «fue objeto de un acto malicioso externo», y que «los datos que introdujiste al navegar por nuestro sitio pueden haber sido capturados por un tercero».

Los datos afectados, según la carta: nombres, apellidos, fechas de nacimiento, direcciones postales, direcciones de correo y contraseñas. La empresa dice que «tus datos bancarios no se ven afectados por este incidente» pero no indica cuántos clientes hay. Añade que «todas las acciones de seguridad necesarias se desplegaron de inmediato: el incidente está resuelto y el sitio está asegurado. Ya hemos restablecido tu contraseña». Dice que los datos «podrían usarse para intentos de fraude y phishing», y que el incidente «se notificará» a la CNIL, la autoridad francesa de protección de datos.

La frase más importante de la carta no es la lista de datos sino cómo se describe el hecho: los datos introducidos al navegar por el sitio pueden haber sido capturados por un tercero. Eso describe una captura en el momento de la introducción, no una extracción de una base de datos. La diferencia importa para el análisis, aunque para el cliente parezca lo mismo.

En una brecha de base de datos, un atacante llega a una tabla de nombres y contraseñas almacenadas, y las preguntas son sobre el almacenamiento y el hash. En la captura en la entrada, código malicioso que corre dentro de las páginas del sitio registra lo que el usuario escribe antes de que se envíe al servidor. Esto se conoce como web skimming o skimming de pago, es común en sitios de comercio electrónico, y suele llegar por un script externo, un plugin comprometido o una falla en la página de pago.

Si esa lectura es correcta, las preguntas que la empresa debe hacerse son más amplias que «¿quién entró?». ¿Cuántos días estuvo corriendo el código? ¿Qué páginas exactamente: solo el inicio de sesión, la creación de cuenta o el pago? ¿Y se capturaron los datos al escribirlos o al enviarlos, porque eso decide si los datos de tarjeta pasaron por la página? Cdiscount dice que los datos bancarios no se ven afectados, lo cual es del todo posible si el pago ocurre en la página de un proveedor externo, pero necesita confirmación y no inferencia.

### Por qué una contraseña importa más que un nombre y una dirección

Tu nombre, dirección y fecha de nacimiento tienen valor en el phishing, pero una contraseña tiene valor en todo lo demás. La gente reutiliza contraseñas, y muchos usan una sola para el correo, para una tienda y para el banco. Cuando la contraseña de una tienda sale con una dirección de correo, el primer movimiento del atacante no es fraude contra la tienda sino probar la misma contraseña contra correo y servicios financieros, un proceso automático y rápido.

Restablecer la contraseña es por tanto correcto pero no suficiente. La respuesta completa incluye invalidar las sesiones abiertas, porque quien entró en la cuenta antes del restablecimiento puede seguir dentro, y decir al usuario qué hacer con las otras cuentas donde usa la misma contraseña. La carta no dice si se invalidaron las sesiones.

### El correo de restablecimiento es en sí una oportunidad para el phishing

Hay un detalle práctico que casi toda la cobertura omite: cuando una empresa anuncia una brecha y pide a los clientes cambiar contraseñas, los criminales envían correos imitando el mensaje de la propia empresa y pidiendo «confirmar la cuenta» o «cambiar la contraseña desde este enlace». Como el usuario espera un mensaje de la empresa, hace clic.

La regla aquí es una línea: nunca cambies una contraseña desde un enlace de un mensaje, solo desde el sitio escrito en el navegador o desde la app oficial. Y una segunda: si un mensaje pide datos de tarjeta o un código con el pretexto de «asegurar tu cuenta tras la brecha», no es de la empresa, porque ninguna empresa legítima pide datos de tarjeta por correo.

No da número de clientes, ni duración del código, ni relato de cómo se encontró, ni declaración sobre si el regulador fue notificado dentro del plazo legal. La notificación a la CNIL está en futuro («se notificará»), lo que significa que la carta a los clientes llegó antes de la notificación formal. Eso está permitido por la ley europea cuando el retraso se justifica, pero vale la pena seguirlo.

El número que falta no es una formalidad. Determina la escala del riesgo, si el incidente merece una declaración en el sitio de la empresa y no solo un correo, y si los reguladores abren una investigación. Una empresa que no da número deja al cliente juzgar sin información.

Cinco pasos en orden. Primero, cambia la contraseña de Cdiscount desde el propio sitio, no desde un enlace. Segundo, cambia la misma contraseña en todos los demás sitios donde la uses, sobre todo en el correo. Tercero, activa la verificación en dos pasos en el correo y en la cuenta bancaria. Cuarto, espera phishing que lleve tu nombre y quizá un número de pedido, y no hagas clic en nada. Quinto, revisa los extractos de tarjeta en las próximas semanas y denuncia cualquier operación que no reconozcas.

El incidente recuerda que la página de pago no es una página cualquiera. Cualquier script externo cargado ahí es una puerta, cualquier plugin viejo de la tienda es una puerta, y cualquier acceso al gestor de contenidos puede poner código en la página. Los comercios que quieren proteger a sus clientes necesitan tres prácticas: inventariar los scripts que corren en la página de pago y revisarlos con regularidad, vigilar las páginas por cambios inesperados y fijar una política de seguridad de contenido que bloquee scripts de fuentes desconocidas. Nada de esto evita un incidente, pero lo acorta de semanas a horas, y la diferencia entre una semana y una hora es la diferencia entre unos cientos y unos cientos de miles de contraseñas.

Más en este sitio: la oleada de The Gentlemen, la Protección Avanzada de Google y el Redmi Note 18.

También en árabe: النسخة العربية · y en inglés: English version.
