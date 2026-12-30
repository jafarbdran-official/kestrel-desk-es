---
title: "Frappe Cloud: agentes de inteligencia artificial robaron claves de API de miles de sitios"
date: "2026-12-30T19:34:21+03:00"
category: "أمن الشركات"
slug: "frappe-cloud-ai-agents-api-keys"
summary: "El 23 de diciembre la empresa Frappe, que opera la plataforma de alojamiento Frappe Cloud, descubrió un incidente en el que se explotaron vulnerabilidades en su software para acceder a sistemas internos, a su infraestructura en la nube y a sitios de clientes. En su informe la emp"
cover: "/assets/covers/frappe-cloud-ai-agents-api-keys.webp"
tags: ["Frappe Cloud", "claves de API", "agentes de IA", "alojamiento compartido", "rotación de claves", "brecha", "desarrolladores"]
---

El 23 de diciembre la empresa Frappe, que opera la plataforma de alojamiento Frappe Cloud, descubrió un incidente en el que se explotaron vulnerabilidades en su software para acceder a sistemas internos, a su infraestructura en la nube y a sitios de clientes. En su informe la empresa dice que el atacante recogió información sensible, incluidas credenciales guardadas en los sitios de clientes, que el incidente está contenido, y pide a todos los clientes que traten su sitio como afectado y completen las medidas de seguridad aunque no hayan visto actividad extraña.

El objetivo declarado no es habitual. La empresa escribe que el fin principal parece haber sido descubrir, extraer y explotar claves de interfaz de programación, sobre todo de proveedores de modelos de lenguaje como OpenAI y Anthropic. Añade que el ataque fue muy automatizado y que sus hallazgos indican que estuvo impulsado en gran medida por agentes de inteligencia artificial, aunque no ha identificado a los responsables.

Ese detalle merece atención. El robo no busca registros de clientes ni archivos financieros sino tokens que se consumen por minuto. Una clave robada significa una factura a fin de mes, uso de modelos que puede ser caro y, a veces, peticiones enviadas con tu cuenta. En un entorno donde los desarrolladores guardan claves dentro de archivos de configuración, la clave está a una consulta de distancia.

La lista de elementos expuestos muestra la escala: credenciales en site_config.json, variables de entorno, contraseñas, claves, secretos y tokens dentro de los sitios, la clave de cifrado que protege el resto de credenciales, tokens de GitHub asociados a la plataforma y credenciales de integraciones externas, incluidas proveedores de IA, pasarelas de pago, correo y almacenamiento en la nube.

En un número limitado de sitios la empresa encontró actividad adicional: inicios de sesión no autorizados, creación de nuevas claves de API y adición de scripts en el servidor. Esta última señal es la más grave, porque un script añadido al servidor puede seguir funcionando después del incidente y después de rotar las claves.

La condición técnica fue la naturaleza del alojamiento compartido. Una plataforma gestiona miles de sitios, cada sitio tiene su archivo de configuración y la plataforma debe leerlos para funcionar. Quien entra en la capa de control no necesita atacar cada sitio por separado, sino leer lo que la plataforma ejecuta. Por eso la empresa dice que el atacante escaneó bases de datos de sitios en varias regiones y pide a todos rotar claves, no solo a los confirmados.

¿Quién cree estar fuera de alcance? El dueño de una tienda pequeña o de un sitio informativo montado sobre una plataforma lista, que piensa que sus datos no valen nada. Lo que vale no son sus datos sino sus claves: una clave de modelo de IA, una de pasarela de pago, un token de almacenamiento o una cuenta de correo con la que envía facturas.

La decisión para un desarrollador o administrador es concreta. Primero, tratar cada secreto del archivo de configuración como expuesto y empezar la rotación por lo más valioso: claves de proveedores de IA, pasarelas de pago, tokens de GitHub y cuentas de correo. Segundo, revisar los registros de acceso de cualquier cuenta ligada al sitio y buscar claves creadas en ese periodo que no creó él. Tercero, inspeccionar los scripts del servidor, porque ahí deja el atacante una puerta trasera. Cuarto, revisar las facturas, porque el primer rastro de una clave de IA robada puede aparecer en el consumo y no en el registro de seguridad.

La lección amplia es que las claves de programación se han vuelto activos como el dinero, pero nadie las guarda en una caja fuerte. Viven en archivos, se copian en variables de entorno, se comparten en conversaciones y se quedan en repositorios. Quien construye una plataforma de alojamiento sabe que esas claves son lo primero que se llevará un atacante, porque son más fáciles de vender que los datos de clientes.
