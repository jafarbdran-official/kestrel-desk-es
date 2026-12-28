---
title: "Una aplicación cerrada hace años cuyos datos siguen en un proveedor anterior: la lección de Koufu de que cerrar un servicio no es borrarlo"
date: "2026-12-15"
category: "Tecnología"
slug: "una-aplicacion-cerrada-hace-anos-cuyos-datos-siguen-en"
summary: "El 15 de diciembre, el operador de foodcourts singapurense Koufu confirmó que una brecha el 26 de mayo afectó a su descontinuada EAT App, y que un tercero no autorizado accedió a una copia de seguridad archivada alojada por un antiguo proveedor externo de TI, según The Straits Times."
cover: "/assets/covers/una-aplicacion-cerrada-hace-anos-cuyos-datos-siguen-en.webp"
tags: ["Tecnología"]
---

El 15 de diciembre, el operador de foodcourts singapurense Koufu confirmó que una brecha el 26 de mayo afectó a su descontinuada EAT App, y que un tercero no autorizado accedió a una copia de seguridad archivada alojada por un antiguo proveedor externo de TI, según The Straits Times. El diario informó de que los registros expuestos incluían nombres, direcciones de correo, números de móvil y contraseñas cifradas, que no había datos de tarjetas, y que el servidor no contenía datos posteriores a abril de 2022. La empresa dijo que el incidente estaba "completamente contenido", que la base de datos fue borrada antes del 30 de septiembre y que había notificado a la Comisión de Protección de Datos Personales.

El incidente es pequeño en número y grande en lección. La aplicación ya no existe, y un usuario no puede abrir una cuenta para cambiar una contraseña, comprobar algo o ver si su nombre está en el archivo. Cuando un servicio cierra, la interfaz que conectaba al usuario con la empresa desaparece, pero los datos se quedan en otro lugar: con el proveedor, en una copia de seguridad o en un archivo del que ya nadie es responsable.

La condición técnica aquí es que el fin de la relación con un proveedor no significa el fin de los datos en el proveedor. El antiguo proveedor alojaba la copia y siguió guardándola después de que el contrato terminara y de que la aplicación cerrara. Normalmente nadie sigue ese archivo, porque el equipo del proyecto se disolvió, el responsable cambió y la aplicación salió de la lista de prioridades. Así es como una copia archivada llega a ser más importante que el sistema mismo: nadie la vigila, nadie la actualiza y nadie sabe que sigue accesible.

Los expuestos aquí son un grupo concreto: quienes usaron una aplicación que ya no existe. Normalmente no reciben un aviso, porque la empresa puede no tener su dirección actual, y la dirección que registraron en 2021 puede estar abandonada. Las contraseñas cifradas de entonces pueden ser débiles hoy y pueden estar reutilizadas en otros sitios, y ese es el riesgo real: no datos de tarjeta, sino una llave vieja para una puerta nueva.

La decisión para una empresa que cierra cualquier servicio se reduce a cuatro puntos. El primero es un registro de servicios descontinuados y sus datos, no solo de los activos. El segundo es que el contrato establezca el borrado al final de la relación y no "a petición", con prueba escrita del borrado. El tercero es decir a los usuarios al cerrar que sus datos se borrarán y cuándo, porque es el único momento en que tienen ocasión de cambiar sus contraseñas. El cuarto es una revisión un año después del cierre, porque las copias de seguridad sobreviven a los proyectos.

El momento de la divulgación merece una pausa, porque es parte de la historia. El incidente ocurrió en mayo y la confirmación pública llegó en diciembre. El diario dice que la empresa lo confirmó ahora y que la base de datos se borró en septiembre. No sé por lo publicado cuándo lo supo la empresa por primera vez, y esa es una diferencia material: una cosa es descubrirlo tarde y otra notificarlo tarde. El lector debe separar ambas y hacer la pregunta correcta: cuándo se supo y cuándo se informó al regulador.

Una nota sobre el proveedor también está justificada, porque se repite cada vez. Un proveedor comprometido años después de que termine un contrato no ha sido comprometido "ahora": una puerta lleva abierta desde entonces. Una empresa que cierra un servicio y cree que la relación terminó con una firma descubre que los datos están en el proveedor y no en su propio almacén, y que la responsabilidad sigue siendo suya ante el regulador y ante las personas cuyos datos se llevaron.

Lo que un usuario debe hacer es limitado pero útil. Lo primero es cambiar la contraseña en cualquier otro sitio donde se reutilizara, porque el cifrado no protege para siempre una contraseña débil. Lo segundo es aceptar que el aviso puede no llegar nunca y buscar noticias sobre servicios usados en el pasado. Lo tercero es tratar como sospechoso cualquier mensaje que mencione la aplicación descontinuada, porque quien leyó el archivo conoce su nombre y sabe que el usuario puede haberlo olvidado.

Lo que no se sabe debe decirse: la empresa no ha revelado el número de usuarios afectados, cómo se llegó a la copia, cuánto tiempo estuvo expuesta ni si las contraseñas han sido descifradas. Lo establecido es que una aplicación descontinuada dejó sus datos en un proveedor anterior, que el incidente se hizo público siete meses después, que la empresa dice haberlo contenido y borrado la base de datos, y que la lección más amplia es que el borrado debe exigirse, documentarse y verificarse, porque los servicios terminan y las copias de seguridad no terminan solas. Un usuario no tiene hoy forma de comprobar nada por sí mismo.

Traducción automática; no revisada por un editor. La versión en árabe es la de referencia.
