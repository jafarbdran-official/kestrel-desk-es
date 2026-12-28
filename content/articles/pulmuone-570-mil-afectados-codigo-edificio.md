---
title: "Pulmuone informa de 570.000 afectados dos días después de Lotte On: el código de entrada del edificio no es un dato, es un secreto que nunca debería guardarse"
date: "2026-12-12"
category: "Tecnología"
slug: "pulmuone-570-mil-afectados-codigo-edificio"
summary: "La empresa alimentaria coreana Pulmuone ha dicho que los datos de unas 570.000 personas podrían haberse visto expuestos, entre ellos 162.000 clientes registrados, 14.000 personas que recibieron regalos a través de su servicio de obsequios y 393.000 miembros inactivos."
cover: "/assets/covers/pulmuone-570-mil-afectados-codigo-edificio.webp"
tags: ["Tecnología"]
---

La empresa alimentaria coreana Pulmuone ha dicho que los datos de unas 570.000 personas podrían haberse visto expuestos, entre ellos 162.000 clientes registrados, 14.000 personas que recibieron regalos a través de su servicio de obsequios y 393.000 miembros inactivos. La compañía dijo que un intruso externo llegó a su sistema hacia las 20:32 del 9 de diciembre y consultó datos de clientes sin autorización, según SBS y Financial News.

La lista publicada por la empresa abarca nueve tipos de datos: identificadores de usuario, contraseñas cifradas, nombres, números de teléfono, direcciones de correo, fechas de nacimiento, sexo, direcciones y contraseñas compartidas de entrada al edificio. Pulmuone anunció el incidente en un aviso firmado por el consejero delegado Lee Woo-bong en la web de Shop Pulmuone y envió mensajes de texto individuales, y dijo que enumeró todos los campos que podrían haberse expuesto porque no puede determinar exactamente qué se filtró para cada cliente.

Es el segundo incidente de este tipo en tres días. Dos días antes Lotte On informó de una brecha que afectaba a 7,14 millones de socios, y el mismo campo, la contraseña compartida de entrada, estaba en aquella lista. Que el mismo campo aparezca en dos grandes empresas no es casualidad sino señal de una práctica común en el comercio electrónico coreano: se pide el código de la puerta del edificio para facilitar el reparto, de modo que el repartidor pueda abrir la entrada y llevar el pedido a la puerta en lugar de dejarlo en la calle.

La pregunta técnica ante la que vale la pena detenerse es por qué las contraseñas se guardan «cifradas» mientras el código de entrada se guarda en forma legible. La respuesta es que la empresa sabe proteger un secreto que nunca necesita leer, así que guarda la contraseña de una forma que no se puede revertir. El código de entrada es inútil si el repartidor no puede leerlo, así que debe guardarse de una forma que se pueda leer, lo que convierte cada copia de seguridad y cada brecha en una filtración directa de un secreto físico.

Ese es el punto central: algunos datos solo se protegen no recogiéndolos. El código de entrada puede cifrarse, pero cifrar significa que existe una llave en algún sitio, y quien llega al sistema y a su llave lee el código como lo lee el repartidor. Puede aplicarse un hash, pero el hash impide leerlo y con ello destruye su función. El campo en sí es el defecto, no la forma de guardarlo.

Eso hace que la decisión de gestión sea clara y más difícil de lo que parece: las plataformas deben rediseñar el camino de entrega para no necesitar el código de entrada en absoluto, mediante entrega en el portal, una llamada al llegar, taquillas de paquetería o un código temporal de un solo uso que el cliente emita para un envío concreto en lugar de un código permanente que pertenece a todo el edificio. Cualquier solución que acepte guardar el código permanente en la base de datos de la plataforma reproduce el mismo problema.

Aquí importa quién está realmente expuesto. El primero es el titular de la cuenta: nombre, teléfono, dirección, quizá correo. El segundo grupo, y más amplio, es todo el que vive en el mismo edificio, porque un código de entrada compartido no pertenece a quien hizo el pedido. Una empresa que recogió el código «para facilitar el reparto» repartió el riesgo a personas que nunca se registraron con ella ni aceptaron nada, y ese daño no aparece en el recuento de afectados a los que la empresa envía mensajes.

La escala del problema se ve en un pequeño detalle del anuncio: la empresa dijo que enumeró todos los campos posibles porque no puede determinar qué se filtró para cada cliente. Eso significa que guarda registros que no le permiten saber qué se leyó realmente, una debilidad de registro no menos importante que la brecha. Una organización que sabe qué guarda pero no quién leyó qué no puede decir a la gente contra qué protegerse, así que le entrega una lista completa para que se defienda sola.

El daño práctico no se detiene en el robo directo. Quien tiene una dirección de casa y el código de entrada sabe cómo llegar a la puerta del piso, y sabe cuándo va en camino un paquete si también se exponen los datos del pedido. Con el nombre y el teléfono del residente se puede construir una llamada convincente en la puerta o por teléfono. Eso es lo que hace que estos datos sean más peligrosos que una dirección de correo robada, aunque lo primero parezca «un dato menor» y lo segundo «un dato sensible».

Lo que se exige del regulador coreano, después de dos incidentes idénticos en tres días, no son campañas de concienciación ni una multa a una empresa sino una regla clara: un código de entrada compartido no es un dato personal que se recoge con consentimiento, es un secreto físico que pertenece a un grupo de residentes y no debería guardarse en sistemas de comercio electrónico. Esas reglas ya existen en otros ámbitos donde hay secretos de acceso físico, y no hay razón para eximir las compras.

Para una persona afectada los primeros pasos son prácticos: cambiar el código del edificio si es posible, avisar a la administración si no lo es, cambiar la contraseña de la cuenta de compras y de cualquier otra cuenta que use la misma, vigilar cualquier envío o solicitud de reembolso a su nombre y desconfiar de los mensajes que citen los detalles de su pedido y le pidan confirmar datos. Sobre todo, debería saber que el campo «código de entrada» de su perfil es lo que hay que borrar, no solo actualizar.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
