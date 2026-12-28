---
title: "GL.iNet admite haber usado shells inversas en routers de clientes durante la respuesta a una brecha"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "glinet-admite-haber-usado-shells"
summary: "GL.iNet ha confirmado que abrió conexiones de shell inversa a routers de clientes mientras respondía a una brecha de seguridad de noviembre, usando una dirección IP que los investigadores habían marcado antes como sospechosa, según BleepingComputer."
cover: "/assets/covers/glinet-admite-haber-usado-shells.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

### Contexto

En noviembre, hackers explotaron una falla en la plataforma de gestión remota GoodCloud para infectar routers y dispositivos KVM de clientes con malware a medida. Clientes e investigadores encontraron infecciones y shells inversas con nivel de root hacia 170.39.226.219, que se creía pertenecía a los atacantes.

Investigadores de RemoteToHome Consulting reportaron actividad sospechosa en 152 de 183 routers examinados, incluidos 24 con shells inversas con nivel de root, 47 con una puerta trasera persistente más antigua y 81 con evidencia de ejecución remota de comandos.

### La admisión de la empresa

En una actualización del 4 de diciembre, GL.iNet dijo que las conexiones a la misma dirección entre el 20 de noviembre a las 19:13 UTC y el 21 de noviembre a las 12:57 UTC, incluidas las shells inversas, formaban parte de su propia investigación y remediación, y que el puerto 5088 se usó para reparar dispositivos. Reconoció que las conexiones pueden haber activado alertas de seguridad.

La revelación plantea preguntas sobre cómo la empresa accedió de forma remota a dispositivos propiedad de los clientes, si los usuarios lo autorizaron y si expuso los dispositivos a riesgo adicional.

Mi opinión: aunque el objetivo fuera la reparación, el acceso con nivel de root sin un consentimiento claro debilita la confianza. Los propietarios de estos dispositivos deberían revisar sus registros y actualizar el firmware.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
