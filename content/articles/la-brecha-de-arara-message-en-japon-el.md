---
title: "La brecha de Arara Message en Japón: el recuento final alcanza 82 millones de direcciones de correo en 369 empresas, a partir de una falla de inyección SQL"
date: "2026-12-06"
category: "Tecnología"
slug: "la-brecha-de-arara-message-en-japon-el"
summary: "La japonesa Paycloud Holdings, en una divulgación presentada el 4 de diciembre, anunció los resultados de una investigación externa sobre la brecha de Arara Message, un servicio de correo masivo gestionado por su filial Arara."
cover: "/assets/covers/la-brecha-de-arara-message-en-japon-el.webp"
tags: ["Tecnología"]
---

### Paycloud determina que 82 millones de direcciones de correo fueron sustraídas en la brecha de Arara Message

La japonesa Paycloud Holdings, en una divulgación presentada el 4 de diciembre, anunció los resultados de una investigación externa sobre la brecha de Arara Message, un servicio de correo masivo gestionado por su filial Arara. Dijo que el recuento final de datos sustraídos es de 82.035.384 direcciones de correo electrónico pertenecientes a 369 empresas clientes, y que el punto de partida fue una falla de inyección SQL (comandos maliciosos introducidos en un campo que una base de datos lee y luego ejecuta).

### Cómo ocurrió la brecha

Según la empresa, un tercero explotó una falla de inyección SQL en los servidores del servicio y obtuvo las credenciales de conexión de cada servidor, luego las usó para entrar en los entornos de las empresas clientes y extraer el contenido de las bases de datos. El sitio japonés Cybersecurity.com, citando la divulgación, dio una cronología: accesos sospechosos de ser reconocimiento fueron detectados el 27 de octubre; mensajes sospechosos enviados a través de la plataforma de entrega y la extracción de datos se confirmaron el 28 de octubre, día en que se cerró el entorno compartido. Los datos fueron extraídos de los entornos de los clientes entre el 29 y el 30 de octubre, y el servicio se suspendió por completo el 31 de octubre según el sitio, mientras que la divulgación de la empresa dice que la suspensión comenzó el 28 de octubre.

### Cuántos datos

Según el sitio, las direcciones sustraídas incluían 47.044.397 direcciones con datos adicionales y 34.990.987 direcciones sin otros datos. Los campos de datos varían según la empresa e incluyen nombres, géneros, fechas de nacimiento, números de teléfono, números de membresía y direcciones, y la empresa dijo que registros como los destinatarios de envíos también se vieron afectados. El sitio explicó que la cifra cuenta direcciones, no personas, y que los números de tarjetas de crédito no están incluidos porque la empresa no los guarda. El recuento subió de los 81.329.467 anunciados en el informe del 6 de noviembre a 82.035.384 hoy, un aumento de unas 710.000. Nikkei dijo que la empresa anunció que, al 6 de diciembre, la cifra quedaba fijada.

### Después de la brecha

La empresa dijo que descartará los servidores afectados y no los reutilizará, reconstruirá todos los servidores desde cero y separará los sistemas de gestión de los entornos de los clientes. Se emitirán nuevas cuentas para la consola de administración y las API, se reforzará la verificación de identidad al iniciar sesión, las listas de destinatarios se conservarán solo en el momento del envío y se eliminarán después, y se acortará el período de retención de los registros de errores de entrega. Planea reiniciar el servicio gradualmente en un nuevo entorno a partir del 8 de diciembre. Según el sitio, se enviaron hasta unos 7,13 millones de mensajes sospechosos que suplantaban a empresas de tarjetas de crédito entre el 28 y el 30 de octubre, y no se ha anunciado ningún otro daño secundario hasta donde se ha podido confirmar.

Mi opinión: El incidente recuerda que los servicios de correo masivo reúnen datos de decenas de empresas en un solo lugar, por lo que cualquier falla en sus servidores se convierte en una filtración amplia. Si eres cliente de una empresa japonesa que usó este servicio, trata cualquier mensaje que se haga pasar por una institución financiera como sospechoso hasta verificarlo a través del sitio web oficial.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
