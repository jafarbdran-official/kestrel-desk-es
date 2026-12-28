---
title: "La puerta trasera se descarga de nuevo en cada arranque: cómo el router se volvió el peor aparato de la red"
date: "2026-12-20"
category: "Vulnerabilidades"
slug: "la-puerta-trasera-se-descarga-de-nuevo-en-cada"
summary: "El 18 de diciembre, los laboratorios FortiGuard de Fortinet publicaron un análisis de una campaña dirigida a pasarelas DCN DCME-720 y routers Tenda AC18, y dijeron que la observaron en octubre contra objetivos en Vietnam, Brasil, India, Sudáfrica e Indonesia, y que los atacantes instalaron una puerta trasera llamada VShell escrita en Go, según el propio análisis y lo recogido por la plataforma Defender Daily."
cover: "/assets/covers/la-puerta-trasera-se-descarga-de-nuevo-en-cada.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

La idea técnica que hace distinta esta campaña no es la puerta trasera sino su forma de permanecer. Según el análisis, un script llamado canary.sh descarga la versión adecuada para el procesador del aparato, la guarda en un archivo oculto y la ejecuta, y luego añade una orden al archivo rc.local del sistema, el archivo que ejecuta sus órdenes en cada arranque. La nueva orden descarga el script mismo por TFTP cada vez que el aparato se enciende.

Eso significa que reiniciar no es un remedio sino parte del ciclo de infección. El administrador que ve un aparato sospechoso y lo reinicia para volver a un estado limpio le da al atacante una oportunidad de descarga nueva. El archivo que lleva la orden es pequeño, y la orden misma no parece extraña en un aparato de red, porque los aparatos de red antiguos dependen de verdad de TFTP para actualizar y configurar. Esa es la diferencia entre una puerta trasera normal y una que usa las herramientas legítimas del aparato contra su dueño.

Las vulnerabilidades usadas son conocidas, y son la segunda lección. La campaña empezó explotando CVE-2025-9387 en las pasarelas DCN, y luego pasó a CVE-2023-30135 en los routers Tenda. La segunda merece una pausa porque, según Fortinet, es la misma vulnerabilidad registrada bajo otros siete números en muchos modelos Tenda. Es decir, la organización que comprueba «¿he parcheado este número?» puede responder que sí y no haber parcheado la vulnerabilidad, porque lleva ocho nombres.

Las funciones que ofrece la puerta trasera describen lo que el atacante quiere de verdad: una shell de órdenes remota, acceso a archivos y el desvío de tráfico HTTP, TCP y UDP hacia servicios dentro de la red interna. Es decir, del router no se roba algo, se usa como puente. Y es un lugar ideal para un puente: conoce cada red interna, nadie vigila su tráfico y nadie le pregunta a dónde va.

El análisis dijo que la herramienta está cifrada y ofuscada con la herramienta garble, que oculta los detalles de los programas Go, que su configuración está cifrada con AES, y que lleva 27 órdenes, entre ellas ejecutar comandos, tomar capturas de pantalla, cargar complementos en memoria, cambiar marcas de tiempo, borrarse a sí misma y subir datos a almacenamiento en la nube. Esa lista no es una lista de capacidades sino de prioridades: quien escribe 27 órdenes invierte tiempo, y quien invierte tiempo planea quedarse.

Los sectores objetivo, según el análisis, incluyen tecnología, manufactura, construcción, gobierno, proveedores de servicios de seguridad gestionados, salud, transporte, logística y agricultura. Esa distribución dice que la campaña no fue un ataque a un sector concreto sino una búsqueda de aparatos expuestos. Y los aparatos expuestos existen en todos los sectores, porque todos compran routers baratos y dejan su panel de administración abierto a internet.

El grupo que cree estar a salvo es la organización que considera el router «una caja del proveedor de servicio». Muchas empresas pequeñas alquilan una línea y reciben un aparato con la configuración del proveedor, y no conocen la contraseña del panel de administración, ni la responsabilidad de actualizarlo, ni quién es su dueño. Cuando el aparato se infecta, no hay en la empresa quien sepa que es un aparato suyo.

La decisión que necesita un responsable de red se reduce a cinco pasos. El primero, inventariar los aparatos que están en la frontera y no son de un modelo conocido dentro de un ciclo de actualización, y determinar quién es responsable de actualizarlos. El segundo, sacar los paneles de administración de internet, una medida que frena la mayoría de estas campañas más que cualquier parche. El tercero, revisar el archivo rc.local en busca de cualquier orden que descargue un archivo por TFTP, porque esa es la firma más clara de la campaña. El cuarto, no conformarse con reiniciar como remedio, sino sustituir el aparato o reinstalar su sistema desde una copia limpia. El quinto, considerar los aparatos que no reciben actualizaciones como aparatos que hay que sustituir, no como aparatos que se pueden aplazar. Y el sexto, bloquear los dominios y direcciones de los servidores que publicó el análisis, y registrarlo en la base de bloqueo antes de que se olvide, porque la campaña no termina en un solo aparato.

Hay una lección sobre la medición. La organización que cuenta sus vulnerabilidades por números creerá que tiene tres, y en realidad está ante una sola con ocho nombres. La medida correcta no es el número de identificadores sino el número de productos que ya no reciben actualización, porque esa es la lista que crece sola.

Lo que no se sabe: cuántos aparatos están infectados, quién está detrás de la campaña, si sigue activa y si DCN o Tenda publicaron una actualización. El análisis no dice nada de eso y se limita a mencionar las versiones de firmware que vio atacadas. Lo establecido es que routers y pasarelas antiguas se han convertido en puentes hacia redes internas, que la puerta trasera se descarga de nuevo en cada arranque, y que quien tiene un aparato sin actualización tiene una vulnerabilidad sin final.

Más en este sitio: las 22 fallas de CISA, el escape del sandbox de ServiceNow y la pasarela de LiteLLM.

También en árabe: النسخة العربية.
