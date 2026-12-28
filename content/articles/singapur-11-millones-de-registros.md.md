---
title: "Singapur: 1,1 millones de registros salieron por una aplicación de encuestas, y el hallazgo llegó cuatro meses después"
date: "2026-12-24"
category: "Tecnología"
slug: "singapur-11-millones-de-registros"
summary: "NHG Health y Synapxe, la agencia que gestiona los sistemas informáticos de la sanidad pública de Singapur, informaron en un comunicado conjunto el jueves 24 de diciembre de 2026 de que se accedió sin autorización a los datos personales de cerca de 1,1 millones de personas a través del sistema de gestión de relaciones con clientes del grupo."
cover: "/assets/covers/singapur-11-millones-de-registros.webp"
tags: ["Tecnología"]
---

Lo alcanzado fueron nombres, datos de contacto, números de identidad nacional, edades y códigos administrativos que indican enfermedades crónicas. Los historiales médicos, los datos de tarjetas y la información bancaria están en sistemas separados y no se vieron afectados, según el comunicado.

El hallazgo no vino de dentro del sistema sanitario sino de la observación de patrones. El 22 de diciembre se detectó un acceso inusual durante una revisión rutinaria de amenazas, y el análisis de los registros históricos mostró actividad sospechosa que se remonta a agosto y septiembre, con indicios preliminares de acceso no autorizado en tres ocasiones en esos dos meses.

El punto de entrada no fue un portal de historiales, sino una aplicación de encuestas de satisfacción expuesta a internet y conectada al sistema. El ministro de Sanidad, Ong Ye Kung, dijo que la brecha entró al sistema a través de esa aplicación, que entró en servicio en junio y no había mostrado intrusiones desde una actualización de seguridad en octubre.

La debilidad estaba en un servicio de un proveedor usado para las encuestas de experiencia del cliente. El ministro citó entre los implicados a NTT, Avanade, Microsoft, Sitecore y Vercel. Esa dispersión forma parte del problema: cuantas más partes tocan una sola aplicación, más lento resulta establecer de quién era la falla explotada.

En un detalle técnico que explica la distancia entre la actividad y el descubrimiento, el comunicado señaló que el acceso usó una clave de sesión mal utilizada, lo que dificulta separar el acceso autorizado del no autorizado. Para los sistemas de vigilancia la sesión parecía legítima, porque la sesión lo era; la diferencia era quién estaba detrás.

El sistema afectado está alojado en una nube externa y separado físicamente de los sistemas clínicos críticos y de los historiales, lo que explica por qué estos quedaron fuera. La separación física no protege lo que recoge la capa administrativa: un nombre, un número de identidad, una edad y un código de enfermedad crónica, juntos, bastan para construir un mensaje de phishing convincente o un intento de suplantación.

El ministro dijo que no hay por ahora pruebas de que los datos fueran alterados, corrompidos, descargados o extraídos, que no se recibieron exigencias de rescate y que el incidente parece otro ataque oportunista con herramientas de inteligencia artificial. Las comprobaciones iniciales no mostraron brechas similares en los sistemas de SingHealth ni de NUHS.

El caso se notificó a la Agencia de Ciberseguridad y a la Comisión de Protección de Datos, se presentó una denuncia policial, se desactivó la cuenta afectada y se retiró la aplicación de encuestas. Un día antes, Singapur elevó su nivel nacional de alerta de amenaza cibernética a un estado de alerta reforzado tras el aumento de incidentes en los últimos meses.

Lo que muestra el caso no es la debilidad de un hospital, sino que la capa que recoge datos de pacientes para fines administrativos y encuestas de satisfacción es la menos protegida y la más acumulativa. El historial está detrás de un muro; la encuesta mira a internet; los mismos datos se encuentran en el medio. El comunicado aún no responde quién carga con los cuatro meses entre agosto y el 22 de diciembre.
