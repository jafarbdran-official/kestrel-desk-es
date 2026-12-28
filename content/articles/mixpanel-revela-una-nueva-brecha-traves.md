---
title: "Mixpanel revela una nueva brecha a través de una falla en software de código abierto de terceros"
date: "2026-12-06"
category: "Tecnología"
slug: "mixpanel-revela-una-nueva-brecha-traves"
summary: "La plataforma de analítica Mixpanel ha revelado un nuevo incidente de seguridad en el que atacantes explotaron una vulnerabilidad en software de código abierto de terceros para obtener acceso no autorizado a sus sistemas, según BleepingComputer. En una actualización de seguridad publicada el viernes, la empresa dijo que el incidente comenzó a principios de esta semana y afectó a un subconjunto de clientes."
cover: "/assets/covers/mixpanel-revela-una-nueva-brecha-traves.webp"
tags: ["Tecnología"]
---

### Lo que hizo la empresa

Mixpanel corrigió la falla, bloqueó a los atacantes, cerró las sesiones de todos los usuarios y rotó las credenciales internas como precaución. También desactivó la autenticación con secreto de API de proyectos para sus API de exportación y consulta, que ahora solo aceptan cuentas de servicio, revocó el acceso de aplicaciones de terceros conectadas mediante OAuth y purgó el contenido en caché.

### Lo que no se sabe

La empresa no ha nombrado la vulnerabilidad, el número de clientes afectados ni los datos expuestos, y declinó responder a las preguntas de BleepingComputer. Dice que notificó directamente a los clientes afectados y les advirtió sobre correos de phishing que piden credenciales o pagos.

El incidente ocurre poco más de un año después de una brecha anterior en noviembre de 2025, que siguió a un ataque de phishing por SMS y afectó a empresas como OpenAI y CoinTracker.

Mi opinión: los clientes de la plataforma deberían rotar sus claves de API y secretos de integración y revisar las aplicaciones conectadas por OAuth, incluso sin un aviso directo.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
