---
title: "Una falla con nota 10 en cortafuegos Cisco: el aparato que vigila la puerta es la puerta"
date: "2026-12-18"
category: "Vulnerabilidades"
slug: "una-falla-con-nota-10-en-cortafuegos-cisco-el-aparato"
summary: "El 16 de diciembre Cisco emitió un aviso de seguridad diciendo que atacantes habían explotado una falla crítica en sus aparatos Secure Firewall, tanto la línea ASA como la FTD, seguida como CVE-2026-131524 y con nota 10 sobre 10, según SecurityWeek."
cover: "/assets/covers/una-falla-con-nota-10-en-cortafuegos-cisco-el-aparato.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

El 16 de diciembre Cisco emitió un aviso de seguridad diciendo que atacantes habían explotado una falla crítica en sus aparatos Secure Firewall, tanto la línea ASA como la FTD, seguida como CVE-2026-131524 y con nota 10 sobre 10, según SecurityWeek. La empresa dijo que la causa es un manejo inadecuado de un búfer interno, y que una solicitud HTTP fabricada puede tumbar el aparato o ejecutar código con privilegios de root.

Lo que distingue esta falla de cientos similares no es su nota sino su posición. El aparato afectado es el mismo que termina las conexiones VPN, la puerta por la que los empleados pasan para llegar a la red interna. Cuando la falla está en el servicio VPN de ese aparato, el atacante no necesita buscar un camino hacia dentro; está de pie en el umbral que todos construyeron para poder entrar.

La empresa definió la exposición de forma estrecha, y eso merece atención: solo aparatos en una versión vulnerable con ciertas configuraciones activas, en concreto VPN de acceso remoto IKEv2 con servicios de cliente, o la función SSL VPN. Dijo que no hay solución alternativa que evite parchear. Eso significa que la primera tarea no es parchear sino inventariar: ¿ofrece nuestro aparato ese servicio? Muchas organizaciones compran un cortafuegos con funciones que nunca usan, y no saben cuáles están activas hasta que alguien pregunta.

Cisco dijo en su aviso que su equipo de respuesta a incidentes de seguridad de producto «tuvo conocimiento de explotación activa de esta vulnerabilidad» en noviembre de 2026. La brecha entre la fecha en que lo supo y la fecha en que lo anunció es de un mes completo, y esa brecha merece leerse en vez de pasarse por alto. La empresa no dijo quién está detrás del ataque, cuántas organizaciones fueron golpeadas ni cuándo empezaron las intrusiones. Un lector debe entender que el silencio sobre esos detalles en un aviso técnico no es un descuido; es parte de un aviso técnico.

La CISA añadió la falla a su catálogo de vulnerabilidades explotadas conocidas el mismo día, y ordenó a las agencias federales parchear antes del 19 de diciembre, con «triaje forense», es decir una comprobación de si un atacante entró de verdad antes del parche. La diferencia entre parchear y comprobar es la diferencia entre cerrar la puerta y saber quién pasó por ella, y la nueva directiva estadounidense exige ahora ambas.

La falla se corrigió en septiembre, en las versiones ASA 9.16.4.103, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 y 9.24.1.26, y en las versiones FTD de 7.0.10 a 10.1.0. Cisco dijo que el aparato Firewall Management Center no está afectado. Aquí aparece el error práctico más común: una organización parcheó en septiembre, sintió que había terminado, y luego llegó la explotación en noviembre. El parche de dos meses antes no fue el error; la sensación de que resolvía el asunto sí lo fue.

La parte más peligrosa del aviso es la que pocos leen: las versiones de endurecimiento de septiembre no protegen contra otras cuatro fallas halladas por investigadores de Armadin y WatchTowr, que afectan a aparatos con SSL VPN activo y un grupo de túnel configurado con autenticación interactiva. La primera permite obtener una conexión SSL VPN y conectarse sin autenticarse, CVE-2026-131525. La segunda permite secuestrar el intento de inicio de sesión en curso de otro usuario y conectarse sin contraseña, CVE-2026-131527. La tercera permite cancelar el inicio de sesión de otro usuario, CVE-2026-131526. La cuarta permite secuestrar una sesión VPN pendiente de otro usuario, CVE-2026-131529.

Esas cuatro significan que un aparato con una falla de ejecución de código tiene además fallas de salto de autenticación en la misma puerta. La segunda es la peor en uso práctico, porque no necesita contraseña ni secreto, solo esperar a que un empleado empiece a iniciar sesión y quedarse con el intento. El resultado es que parchear a la versión de septiembre deja a una organización diciéndose que está protegida cuando no lo está.

La empresa emitió correcciones para esas cuatro en ASA 9.20.4.54, 9.22.3.50 y 9.24.10.3, y hotfixes para FTD numerados 7.4.12-HZ-3, 7.6.10-ES-1, 10.1.1-F-2 y 10.1.1-E-1, y dijo que también parcheó el servicio en la nube Secure Access y que no tiene conocimiento de que ninguna de ellas haya sido explotada. Heise señaló que los ataques apuntaron a una falla de SSL VPN en cortafuegos Cisco hacia octubre, lo que une esta cadena de fallas en el tiempo.

La decisión que necesita un responsable de red cabe en cinco puntos. Primero, no parchear a la primera versión corregida sino a la más nueva, porque la primera se emitió antes de que se hallaran las otras cuatro. Segundo, inventariar quién usa de verdad la VPN de acceso remoto, porque una configuración sin uso puede estar activa por defecto. Tercero, examinar el aparato y no la falla, buscando sesiones VPN extrañas, cuentas de usuario nuevas y huecos en los registros de autenticación. Cuarto, restablecer cada contraseña y cuenta de servicio que pasó por ese aparato, porque un aparato con tanta autoridad sabe mucho. Quinto, fijar una fecha permanente para revisar versiones, porque las fallas de borde no llegan una sola vez.

El grupo que cree estar a salvo es probablemente el más expuesto: la organización que depende de una sola VPN para todo su personal remoto y no tiene camino alternativo. Esa organización no tiene opción de apagar el servicio hasta parchear, porque apagarlo es apagar el trabajo. Las empresas con alternativa, como una pasarela de acceso moderna o una ruta temporal, pueden decidir rápido; las que no la tienen deciden tarde.

La nota merece una pausa. Un 10 significa el máximo posible, pero no que todo aparato esté expuesto, porque la empresa dijo que configuraciones específicas son condición. Esta contradicción aparente recorre toda falla de este tipo: el número habla del peor caso, el texto habla de uno más estrecho. Un buen lector lee ambos y pregunta si su configuración cae dentro del rango, y no responde de memoria.

Lo que sigue siendo desconocido debe decirse: quién explotó la falla, cuántas organizaciones fueron golpeadas y si las otras cuatro se usaron en el mundo real. Lo establecido es que un cortafuegos con un 10 en su servicio VPN fue explotado un mes antes del anuncio, que el parche de septiembre no bastaba, y que el aparato que vigila la puerta era la puerta.

Más en este sitio: el regreso de ZTE a Siria, la Protección Avanzada de Google y el cifrado resistente a la cuántica.

También en árabe: النسخة العربية · y en inglés: English version.
