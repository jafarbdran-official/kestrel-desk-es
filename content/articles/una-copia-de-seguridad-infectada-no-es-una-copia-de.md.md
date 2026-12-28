---
title: "Una copia de seguridad infectada no es una copia de seguridad: qué reveló el expediente coreano sobre el ataque a LG"
date: "2026-12-18"
category: "Seguridad corporativa"
slug: "una-copia-de-seguridad-infectada-no-es-una-copia-de"
summary: "El 17 de diciembre se hizo público un informe de incidente de KISA presentado por LG Electronics, obtenido por el diputado Kim Jang-kyom, de la Comisión de Ciencia, TIC, Radiodifusión y Comunicaciones de la Asamblea Nacional. El informe dice que el ataque de ransomware alcanzó no solo servidores internos sino también las copias de seguridad destinadas a restaurarlos."
cover: "/assets/covers/una-copia-de-seguridad-infectada-no-es-una-copia-de.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

El 17 de diciembre se hizo público un informe de incidente de KISA presentado por LG Electronics, obtenido por el diputado Kim Jang-kyom, de la Comisión de Ciencia, TIC, Radiodifusión y Comunicaciones de la Asamblea Nacional. El informe dice que el ataque de ransomware alcanzó no solo servidores internos sino también las copias de seguridad destinadas a restaurarlos. Esa sola frase merece un artículo, porque desmonta el supuesto sobre el que muchos directivos construyen su estrategia: tenemos copia de seguridad, así que estamos protegidos.

No es el incidente de LG Energy Solution que detuvo la producción en 15 plantas hace dos semanas. Es un caso distinto que afecta a LG Electronics, y el Ministerio de Ciencia y TIC de Corea consideró relacionados los incidentes en LG Electronics, LG CNS y LG Energy Solution, formando el 11 de diciembre un equipo conjunto de investigación público-privado.

Según el informe, el ransomware se propagó a través de PC en la nube de una filial hacia servidores internos y hacia los PC en la nube de trabajo de la propia LG Electronics, que son escritorios virtuales servidos desde un centro de datos central. El informe afirma que las copias de seguridad de recuperación también fueron infectadas.

La cronología es precisa. LG Electronics registró el incidente a las 20:43 del 7 de diciembre y lo detectó a las 21:54, una diferencia de una hora y 11 minutos. Esa misma mañana la empresa había comunicado a directivos y empleados que los servicios de PC en la nube se suspenderían por inspecciones de seguridad. LG CNS, que opera los PC en la nube de trabajo en las filiales del grupo LG, vio actividad inusual en un servidor de gestión a las 11:42 del 6 de diciembre, unas 33 horas y un minuto antes de que LG Electronics registrara daños. Tras descubrir que las contraseñas de administrador de servidores de gestión y dispositivos de almacenamiento habían sido cambiadas, bloqueó y aisló los sistemas afectados. El 7 de diciembre LG CNS dijo que los sistemas de algunas filiales se habían restaurado y funcionaban; esa tarde LG Electronics sufrió el daño del ransomware.

Treinta y tres horas entre una anomalía en un servidor de gestión y un daño registrado en una filial. Esa brecha no es un detalle administrativo; ahí está el fallo. En redes que comparten una capa de gestión, el riesgo no está en cada empresa por separado sino en la capa desde la que se gestionan todas. Un servidor de gestión que guarda las contraseñas de servidores de gestión y de almacenamiento es la llave que abre todas las puertas, y quien llega a él no necesita vulnerar cada empresa, solo cambiar contraseñas y moverse.

Aquí importan los PC en la nube. Un escritorio virtual parece al usuario una máquina separada, pero es una sesión en un servidor central. Si esas sesiones se administran al mismo nivel que los propios servidores, pasar de una máquina a otra no necesita un nuevo phishing, solo un permiso. Por eso el informe describe propagación a través de PC en la nube de una filial: el camino no fue una falla en una aplicación sino una confianza excesiva en una capa compartida.

El hallazgo más práctico es que las copias de seguridad estaban dentro del alcance de la infección. Eso ocurre cuando las copias están en la misma red, se administran con las mismas cuentas y se guardan en dispositivos accesibles desde la misma consola. En ese caso la copia no es una red de seguridad sino una segunda copia del problema.

La prueba que separa los dos estados es simple: ¿puede un atacante con derechos de administrador en la red borrar o cifrar las copias? Si la respuesta es sí, la copia no es una copia en ningún sentido de seguridad. Una que funciona vive bajo autenticación separada, en una cuenta que no se usa para el trabajo diario, idealmente inmutable durante un periodo o totalmente fuera de línea. Y la prueba real no es «¿tenemos una copia?» sino «¿hemos restaurado desde ella, desde cero, cuánto tardó, y evitamos usar la cuenta de administrador para hacerlo?».

El expediente deja dos preguntas abiertas, según el relato de DFIR Wire: si LG Electronics estaba entre las filiales cuyos sistemas se restauraron el 7 de diciembre, y si el propio proceso de restauración ayudó a propagar el ransomware. La segunda es del todo legítima. Volver a poner en línea un sistema cifrado o comprometido puede reconectarlo a la infraestructura compartida, y si la copia desde la que se restauró estaba infectada, la restauración se convierte en reinfección.

Un plan de recuperación no es por tanto un paso técnico sino una decisión sobre el orden: qué sistema vuelve primero, a qué red se conecta, quién verifica que está limpio antes de conectarlo y quién tiene autoridad para detener la restauración si aparecen nuevas señales. Las empresas que planifican la recuperación solo por importancia de negocio descubren a mitad del incidente que el orden correcto es por limpieza, no por importancia.

### Qué debe hacer una organización que corre escritorios virtuales

Cinco pasos, todos posibles antes de un incidente. Primero, separar la capa de gestión de escritorios virtuales de la red de trabajo y llegar a ella solo desde una red de gestión dedicada con autenticación fuerte. Segundo, no guardar las contraseñas de los servidores de almacenamiento en el mismo sistema desde el que se gestiona todo, porque eso convierte una brecha en una brecha total. Tercero, hacer copias bajo autenticación separada, con una copia inmutable o fuera de línea. Cuarto, correr una prueba de restauración documentada con tiempo medido, porque un plan no probado no es un plan. Quinto, vigilar el cifrado masivo, ya que el ransomware suele detectarse por un patrón: archivos que cambian rápido, extensiones nuevas, servicios que se detienen.

Este incidente no es coreano ni de una sola empresa. La región árabe avanza rápido hacia escritorios virtuales y computación en la nube en bancos, telecomunicaciones y gobierno, y muchos de esos proyectos se ejecutan con un presupuesto centrado en rendimiento y coste, dejando la capa de gestión como último punto del contrato. El caso coreano dice que la capa de gestión es el primer punto: quien la controla no necesita vulnerar a todos, solo administrar a todos. Y una copia de seguridad administrada desde el mismo lugar no es una copia sino una promesa que se rompe en el peor momento posible.

Más en este sitio: la Protección Avanzada de Google, el Redmi Note 18 y el intento ruso contra cuentas de Signal.

También en árabe: النسخة العربية · y en inglés: English version.
