---
title: "Diecisiete horas desde un fallo en una herramienta de compilación hasta las bases de datos de clientes: qué pasó dentro de ScyllaDB Cloud"
date: "2026-12-24"
category: "Seguridad corporativa"
slug: "diecisiete-horas-desde-un-fallo-en-una"
summary: "Entre el 16 y el 19 de diciembre de 2026 un atacante entró en los entornos de desarrollo, integración continua y producción de la plataforma ScyllaDB Cloud, llegó a las contraseñas de bases de datos de clientes almacenadas y leyó datos de varias de ellas. El balance publicado: once clientes afectados, exfiltración observada en un conjunto pequeño de clústeres y ninguna prueba de manipulación de datos."
cover: "/assets/covers/diecisiete-horas-desde-un-fallo-en-una.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

La entrada no fue un fallo en la base de datos sino en un servicio interno de monitorización. Según NebuSec, la firma que investigó, el atacante explotó una vulnerabilidad de falsificación de peticiones del lado del servidor (SSRF) en un punto de un servicio de monitorización de compilaciones accesible desde internet, obtuvo con ella un token de administrador de Jenkins y de ese token extrajo todas las credenciales almacenadas allí.

Antes había probado la vía más fácil: intentos de acceso a servicios de terceros que usa la empresa, como su CRM, su plataforma de soporte y su proveedor de inicio de sesión único. Fracasaron, lo que empujó la intrusión hacia el servicio interno, el tipo de componente que suele estar menos vigilado porque se da por hecho que está dentro.

Desde el token de Jenkins el atacante se movió lateralmente, clonó repositorios privados de GitHub y alcanzó el plano de control de producción en 17 horas desde el inicio. Allí estaban las contraseñas de bases de datos de los clústeres de clientes, la llave que abre los datos.

Como los clústeres de ScyllaDB solo aceptan conexiones desde direcciones aprobadas, leerlos no era inmediato. El atacante añadió reglas de cortafuegos que admitían únicamente sus propios servidores en cada clúster objetivo por separado. El control funcionó exactamente como fue diseñado; el atacante estaba dentro del diseño.

El incidente se descubrió el 18 de diciembre, cuando la empresa notó las nuevas reglas en la cuenta en la nube de un cliente. Desactivó la clave de producción usada, bloqueó sus direcciones y retiró los accesos, las reglas y las credenciales tomadas de Jenkins.

El 19 de diciembre el atacante volvió, usando credenciales que habían sido retiradas de Jenkins pero nunca revocadas en otro lugar. Ese detalle es la lección más importante: retirar una credencial del sistema del que fue robada no es revocarla. ScyllaDB ejecutó una segunda ronda de contención y rotó secretos del plano de control, de servicios, contraseñas SSH, credenciales de usuarios de la plataforma, de bases de datos, de CRM y soporte, y las máquinas virtuales que ejecutan nodos.

El 20 de diciembre redesplegó una versión corregida del host de monitorización, ya no expuesto a internet, y afirmó que solo Scylla Cloud se vio afectado y que ningún archivo de publicación fue manipulado. El 21 de diciembre NebuSec confirmó que el usuario IAM de puerta trasera creado por el atacante quedó neutralizado, con su única clave inactiva y políticas de denegación total.

Lo alcanzado va mucho más allá de datos de clientes: credenciales, código fuente privado, contraseñas y secretos de clientes, claves de producción, archivos de estado de Terraform, datos de negocio y tokens de integración continua. Esa cosecha significa que el incidente no termina rotando una contraseña, sino revisando todo lo que ese token podía tocar.

La segunda lección es que interno no es una propiedad de seguridad. El servicio de monitorización nunca estuvo pensado para el público, pero uno de sus puntos era accesible, y bastó. La mayoría de las grandes intrusiones de los últimos años no empezaron en la puerta que todos vigilan, sino en una herramienta pequeña instalada para vigilar otra cosa.

La tercera lección concierne a los clientes. El consejo de la empresa fue concreto: rotar las credenciales de todas las bases de datos, revisar cómo se usaron desde el 16 de diciembre, eliminar direcciones IP desconocidas de las listas de permitidos y borrar cualquier permiso, rol o usuario que el cliente no haya creado.

El caso deja una pregunta mejor que si un proveedor fue vulnerado: a qué podía llegar la brecha. Un proveedor de bases de datos en la nube no guarda registros civiles ni números de tarjeta, pero guarda lo que abre los datos de sus clientes: contraseñas, claves y archivos de estado. Ese es el precio real de cualquier plataforma gestionada por otro.
