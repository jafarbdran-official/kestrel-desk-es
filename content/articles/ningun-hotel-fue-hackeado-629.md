---
title: "Ningún hotel fue hackeado: 629 establecimientos y 210 empresas en una sola falla de un proveedor de formularios de reserva"
date: "2026-12-25"
category: "Tecnología"
slug: "ningun-hotel-fue-hackeado-629"
summary: "La empresa japonesa Activalues, que opera los formularios de reserva y consulta que usan los hoteles, anunció el 8 de diciembre y actualizó su aviso el 23 de diciembre que se confirmó un acceso no autorizado el 5 de diciembre a una función que muestra los resultados de las solicitudes en su servicio talkappi, y que el impacto alcanzó 210 empresas y 629 establecimientos, según lainyzine el 25 de diciembre y el aviso…"
cover: "/assets/covers/ningun-hotel-fue-hackeado-629.webp"
tags: ["Tecnología"]
---

La empresa japonesa Activalues, que opera los formularios de reserva y consulta que usan los hoteles, anunció el 8 de diciembre y actualizó su aviso el 23 de diciembre que se confirmó un acceso no autorizado el 5 de diciembre a una función que muestra los resultados de las solicitudes en su servicio talkappi, y que el impacto alcanzó 210 empresas y 629 establecimientos, según lainyzine el 25 de diciembre y el aviso oficial de Toyoko Inn del 17 de diciembre. La empresa dijo que no se confirmó intrusión en el servidor ni acceso al panel de administración ni a sus otros servicios, y que la falla que permitía mostrar los datos de las solicitudes fue corregida.

La información que pudo quedar expuesta es lo que un huésped escribe en el formulario: nombre, teléfono, correo electrónico, dirección y el resto de las respuestas, y algunos establecimientos añadieron campos sensibles, con JR West Hotels señalando que un identificador de membresía y el identificador de una tarjeta de transporte registrada en esa membresía pueden estar incluidos, y Kyoritsu Maintenance indicando que la información sobre alergias alimentarias puede estar entre ellos. Algunos establecimientos publicaron cifras parciales: 16.766 casos en Kyoritsu, 1.303 en el Tokyo Dome Hotel, 489 en tres hoteles Miyako y hasta 67.916 en Orix en 15 establecimientos, mientras otros no publicaron cifra. Activalues dijo que al 23 de diciembre no había confirmado que un tercero obtuviera o almacenara la información pero no podía descartar una filtración, que presentó un informe preliminar a la Comisión de Protección de la Información Personal el 7 de diciembre, y que desactivó los enlaces afectados, reforzó la separación de datos y añadió bloqueo automático.

La idea que merece una pausa es que el huésped no eligió a este proveedor ni conoce su nombre, y aun así quedó expuesto por su causa. La pregunta que todo huésped se hace es la equivocada: ¿me alojé en un hotel que fue hackeado? La pregunta correcta: ¿usé un formulario gestionado por un proveedor compartido por cientos de hoteles? La diferencia entre ambas es la diferencia entre un incidente y una cadena de suministro.

La condición técnica aquí es concreta y precisa: la falla no estaba en el servidor ni en la red sino en una función que muestra resultados de solicitudes, es decir en la lógica de autorización dentro de la aplicación. El error común que produce este tipo de incidente es una aplicación que muestra un registro según un identificador que pasa el usuario en lugar de comprobar primero que el registro le pertenece. El atacante no necesita contraseña ni software malicioso, solo cambiar un número en la petición y ver el registro de otro.

¿Quién está realmente expuesto? El huésped que usó uno de los formularios en el periodo indicado, y lo que más importa no es su nombre sino el contenido de sus respuestas: una alergia alimentaria, una necesidad especial, un número de tarjeta de transporte registrada en una membresía o una dirección. No son datos de marketing sino detalles usados en un mensaje convincente que dice: somos el hotel, necesitamos confirmar su reserva. ¿Quién cree estar expuesto y no lo está? Quien reservó directamente en un hotel que no usa este proveedor, o pagó en efectivo a la llegada y nunca rellenó un formulario en línea: el incidente está en los formularios, no en todo el sistema de reservas.

Un detalle de los avisos merece atención: los periodos varían entre establecimientos, algunos empiezan en abril de 2026 y otros en julio de 2023. Eso significa que los datos acumulados en el formulario no se limpiaron al terminar el propósito y siguieron siendo mostrables durante años. La lección va más allá del incidente: un formulario que recoge respuestas libres se convierte en archivo si no se borra, y un archivo crece y se vuelve más peligroso con la edad.

La decisión que debe tomar un responsable de un grupo hotelero o de una empresa operadora se reduce a cuatro puntos. Primero, inventariar los proveedores por los que pasan datos de huéspedes: la pregunta no es con cuántos proveedores tratamos sino qué proveedor ve realmente los datos. Segundo, reducir campos en cada formulario, porque cada campo libre es un lugar donde el huésped pone lo que no querías: una alergia, un número de tarjeta, una dirección. Tercero, probar la autorización a nivel de registro y no de página, confirmando que un usuario no puede ver el registro de otro cambiando un identificador. Cuarto, borrar las respuestas cuando termina el propósito, porque los datos que no guardas no se filtran.

Para el huésped hay una decisión simple: no pongas en un formulario hotelero lo que tu estancia no requiere, no pongas un número de tarjeta ni una foto de un documento en un campo de notas, y considéralo expuesto en el momento de enviarlo. Un mensaje que te pide confirmar tus datos tras este incidente debe responderse llamando al hotel al número de su sitio oficial, no contestando.

Queda un punto sobre la divulgación: la empresa dijo que no había confirmado que un tercero obtuviera los datos, lo cual es cierto y a la vez limitado, porque la ausencia de prueba de que se tomaron no prueba que no se tomaran, y un incidente anunciado así deja al huésped esperando. Una organización que anuncia de este modo hace lo legalmente correcto, pero la honestidad exige decir al huésped qué hacer ahora, no solo qué no se ha confirmado.

Lo que no sabemos: si alguien leyó realmente los datos, cuántos huéspedes se vieron afectados en total, si los hoteles restantes publicarán sus cifras, y quién entró y por qué. Lo más importante: si la falla existía mucho antes del 5 de diciembre, porque los periodos indicados apuntan a datos antiguos que estaban siendo mostrables.

### Artículos relacionados

IIS2Bleed: un 7,5 que filtra una clave con la que un atacante puede firmar como usted

GhostBroker: 133 rutas de explotación dentro de una aplicación de inversión falsa, y un teléfono que se puede manejar a distancia

Una plataforma de reseñas y decenas de tiendas: cómo la brecha de Yotpo alcanza a la vez a clientes de Barnes & Noble y Rip Curl
