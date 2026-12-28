---
title: "Una llamada del «soporte informático»: cómo un intruso entró en el gobierno de Nueva Escocia"
date: "2026-12-18"
category: "Ransomware"
slug: "una-llamada-del-soporte-informatico-como-un-intruso"
summary: "El 17 de diciembre el gobierno de la provincia canadiense de Nueva Escocia publicó un comunicado diciendo que un actor no autorizado se hizo pasar por personal de soporte informático y convenció a un empleado del sector público de hacer clic en un enlace, obteniendo acceso a un sistema interno del gobierno."
cover: "/assets/covers/una-llamada-del-soporte-informatico-como-un-intruso.webp"
tags: ["Tecnología", "Ransomware"]
---

El 17 de diciembre el gobierno de la provincia canadiense de Nueva Escocia publicó un comunicado diciendo que un actor no autorizado se hizo pasar por personal de soporte informático y convenció a un empleado del sector público de hacer clic en un enlace, obteniendo acceso a un sistema interno del gobierno. El comunicado dice que fue un error humano, que los equipos de ciberseguridad del gobierno respondieron, investigaron y contuvieron la intrusión, y que el método usado para obtener acceso ya se ha cerrado.

El comunicado dice que, según la investigación hasta la fecha, no se tomó información personal, incluida información de salud, y que los documentos accedidos eran datos operativos del gobierno. Pero añade que Nova Scotia Health e IWK Health trabajan con el gobierno y con especialistas en ciberseguridad para determinar si se accedió o copió información de salud, y que si la investigación concluye que se comprometió información de salud personal, los afectados serán notificados lo antes posible.

La línea más importante se refiere al atacante: «Personas que dicen representar a un grupo de ransomware se han puesto en contacto con el gobierno. La Provincia toma en serio sus afirmaciones, y forma parte de la investigación. El gobierno no negocia con actores de ransomware». El comunicado señala que el departamento trabajó con el Centro Canadiense de Ciberseguridad y que el incidente se denunció a la policía regional de Halifax.

No fue un exploit de día cero ni una falla en un programa. Alguien contactó a un empleado del gobierno, dijo ser del soporte informático y lo convenció de hacer clic en un enlace. La técnica es la suplantación del servicio de ayuda, y es de las más eficaces del mundo porque no ataca un dispositivo sino una costumbre: el empleado que ha aprendido a colaborar con informática, a abrir lo que le envía y a seguir instrucciones.

Como el gobierno lo llama error humano, el primer impulso es culpar al empleado. La culpa no es análisis. La pregunta correcta es cómo pudo un externo convencer a un empleado de que era del soporte informático. La respuesta suele estar en tres huecos de procedimiento: no hay una forma estándar de verificar la identidad de quien llama antes de una solicitud, se permite que un enlace externo abra una página de inicio de sesión interna, y hay autenticación insuficiente en la cuenta a la que se llegó.

Primero, verificar la identidad antes del soporte. Cualquier organización que reciba una llamada del «soporte informático» necesita un procedimiento conocido: un número interno para devolver la llamada, una referencia de ticket, una solicitud del autenticador. El procedimiento debe estar escrito y enseñado, no improvisado por el empleado.

Segundo, enlaces que abren páginas de inicio de sesión. Cuando un empleado hace clic en un enlace que abre una página de acceso parecida a la de la organización, la contraseña sale. La respuesta no es solo «no hagas clic en enlaces» sino un inicio de sesión resistente al phishing: llaves físicas o estándares FIDO, que no envían un secreto que un sitio falso pueda capturar.

Tercero, separación de redes. El gobierno dice que los datos alcanzados eran operativos, y que ahora comprueba si se tocó información de salud. Eso implica que el acceso desde un sistema administrativo a los sistemas de salud o no está del todo cortado o aún no se entiende. En cualquier gobierno debe haber una frontera entre la red administrativa y los sistemas de salud que se cruce solo con permisos concretos y registrados.

### Transparencia: qué acertó el comunicado y qué llegó tarde

El comunicado acierta en un punto: separa lo conocido de lo que no, no dice «sin riesgo» sino «ninguna información personal tomada según la investigación hasta la fecha», y explica qué pasará si la conclusión cambia. Es la forma correcta de manejar un incidente que no ha terminado.

Pero llegó el 17 de diciembre, y el acceso ocurrió el 30 de noviembre. Diecisiete días entre la intrusión y el comunicado público. Parte de ese tiempo es necesario para contener e investigar, pero otra parte se puede recortar con un comunicado inicial breve: ocurrió un incidente, estamos trabajando, publicaremos lo que sepamos. Un ciudadano que lee sobre un incidente diecisiete días después tiene derecho a preguntar qué pasó en el medio.

### «No negociamos»: una decisión correcta que necesita explicación

Que el gobierno diga que no negocia con actores de ransomware es política estándar en muchos organismos públicos, y es lógico: pagar no garantiza el borrado y anima ataques en otros lugares. Pero anunciarlo necesita una explicación compañera de qué pasa en su lugar: ¿hay un plan de recuperación desde copias de seguridad, cuánto tardará restaurar servicios, y se avisó por adelantado a los posibles afectados para que vigilen sus cuentas?

Una pregunta que el comunicado no responde: ¿ofreció el grupo que contactó al gobierno alguna prueba de que está dentro de los sistemas? La afirmación de un grupo de ransomware no es prueba, y el contacto no significa que existan datos robados. El gobierno trata la afirmación como parte de la investigación, lo cual es correcto, pero el público debe entender que «un grupo de ransomware dice» no es «se robaron datos».

### Qué deben hacer los organismos públicos de la región

La región atraviesa una transformación digital amplia de los servicios públicos, y lo que pasó en Nueva Escocia se repite palabra por palabra en árabe: alguien llama, dice que es del soporte técnico del ministerio y pide a un empleado abrir un enlace para actualizar sus datos. Cuatro pasos recortan el riesgo: un procedimiento estándar para verificar la identidad de quien llama, llaves de acceso resistentes al phishing para todo el personal, límites de permiso claros entre los sistemas administrativos y los servicios sensibles, y un primer comunicado listo para publicarse en 24 horas. Un Estado que espera dos semanas para decir que algo pasó pierde una confianza que habría conservado con dos frases.

Más en este sitio: la página falsa de reserva de invitados, la oleada de The Gentlemen y la Protección Avanzada de Google.

También en árabe: النسخة العربية · y en inglés: English version.
