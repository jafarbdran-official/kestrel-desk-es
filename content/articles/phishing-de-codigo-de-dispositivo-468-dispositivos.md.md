---
title: "Phishing de código de dispositivo: 468 dispositivos fantasma en 305 organizaciones de Microsoft 365, y cambiar la contraseña no expulsa al atacante"
date: "2026-12-13"
category: "Seguridad corporativa"
slug: "phishing-de-codigo-de-dispositivo-468-dispositivos"
summary: "Atacantes registraron 468 dispositivos fantasma dentro de entornos de Microsoft 365 en 305 organizaciones durante una campaña de phishing en noviembre que tocó 326 identidades de usuario, según investigadores de Huntress, cuyos hallazgos publicó IANS el 10 de diciembre. Lo importante de la campaña no es su tamaño, sino que cambiar la contraseña no bastó para expulsar a los atacantes."
cover: "/assets/covers/phishing-de-codigo-de-dispositivo-468-dispositivos.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

Esos detalles pequeños son los que hacen posible la detección: un dispositivo con un nombre extraño aparece en la lista de dispositivos, el departamento de TI nunca lo registró, no se usa desde una oficina conocida, y empieza a alcanzar archivos que su propietario nunca abrió. Pero detectar exige que alguien esté mirando y que exista una lista de referencia de dispositivos permitidos.

Wolfgang Goerlich, de IANS, explica por qué la técnica se extiende: a medida que las organizaciones adoptan factores resistentes al phishing como FIDO2, los atacantes se desplazan hacia vías de inicio de sesión legítimas alternativas, y el flujo de código de dispositivo es una de las más destacadas. Jeff Brown, también de IANS, añade que el empleado realmente inicia sesión en la página auténtica de Microsoft y aprueba sin saberlo una sesión que inició otra persona, y que restablecer la contraseña devuelve al empleado a su trabajo mientras el dispositivo del atacante sigue registrado, de modo que el empleado cree que el incidente terminó mientras el equipo de seguridad no tiene ninguna prueba de él.

IANS recomienda tres medidas: restringir la autenticación por código de dispositivo donde no sea necesaria, auditar los registros de dispositivos sospechosos e incluir la eliminación de dispositivos fantasma en los procedimientos de respuesta a incidentes. La tercera es la más desatendida en la práctica, porque la mayoría de los equipos tratan la cuenta y no el dispositivo.

Lo que hace inquietante a este tipo de ataque es que no necesita ninguna vulnerabilidad. No hay una falla de Microsoft que parchear ni un servidor mal configurado que corregir; el flujo funciona como fue diseñado y el usuario hizo lo que se le pidió. La única defensa es la política: quién puede usar este flujo y quién no. Una organización que hoy no sabe si lo permite está expuesta sin saberlo. Y una campaña que alcanzó a 305 organizaciones en un solo mes es un mecanismo automatizado, no una operación manual dirigida a una sola empresa.

En la práctica, cualquier organización que use Microsoft 365 debería hacer una cosa esta semana: abrir la lista de dispositivos registrados en Entra ID y compararla con lo que sabe. Todo dispositivo cuyo titular y propósito no pueda explicar merece escrutinio. Luego conviene revisar la política de acceso condicional para restringir el flujo de código de dispositivo a las aplicaciones que realmente lo necesitan y bloquear el resto.

Para un usuario común la regla es simple: no introduzcas un código que te envió otra persona en una página de inicio de sesión, y no apruebes una sesión que no iniciaste. La página de Microsoft puede ser completamente auténtica, y precisamente por eso funciona la campaña. La seguridad aquí no viene solo de la cautela con los enlaces, sino de una pregunta: ¿quién inició este proceso?

La lección de fondo es que la verificación en dos pasos ya no es una garantía suficiente por sí sola. El atacante ahora se beneficia del segundo factor, porque no roba la contraseña: pide a la víctima que la use en su nombre. Por eso el pensamiento serio de seguridad va más allá de la contraseña: vincular la sesión a un dispositivo conocido, acortar la vida de los tokens y vigilar lo que ocurre después del inicio de sesión, no solo antes.

Traducción automática; no revisada por un editor. La versión en árabe es la de referencia.
