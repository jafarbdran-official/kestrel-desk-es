---
title: "Una página falsa de reserva de invitados: cómo se ataca a los think tanks en el idioma de las invitaciones de prensa"
date: "2026-12-18"
category: "Seguridad corporativa"
sections: ["Ciberguerra"]
slug: "una-pagina-falsa-de-reserva-de-invitados"
summary: "El 17 de diciembre la firma de ciberseguridad Iru publicó un informe sobre una campaña de espionaje que atribuye con confianza moderada a un grupo vinculado al gobierno iraní, dirigida a investigadores y antiguos funcionarios mediante sitios que imitan a CBS News y al Atlantic Council, incluidos formularios falsos de reserva de invitados y de inscripción a reuniones."
cover: "/assets/covers/una-pagina-falsa-de-reserva-de-invitados.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

El 17 de diciembre la firma de ciberseguridad Iru publicó un informe sobre una campaña de espionaje que atribuye con confianza moderada a un grupo vinculado al gobierno iraní, dirigida a investigadores y antiguos funcionarios mediante sitios que imitan a CBS News y al Atlantic Council, incluidos formularios falsos de reserva de invitados y de inscripción a reuniones. El informe, cubierto por CyberScoop y DFIR Wire, describe una campaña que la firma llama RandApp y dice que entregó una puerta trasera conocida como DotNetAgent, con fechas de entrega que se remontan a julio.

Lo que merece atención no es el malware sino el anzuelo. A un investigador de un think tank, o a un antiguo funcionario que aparece en televisión, se le invita con regularidad a comentar en medios. En tiempo de guerra, las redacciones y los centros de política buscan expertos en Irán, así que las invitaciones reales llegan a menudo. Entre ellas llega una de un sitio que parece CBS News y pide al destinatario rellenar un formulario de reserva de invitado. Nada en su forma difiere de las invitaciones que recibe cada semana.

Según el informe, la campaña construyó páginas que imitaban CBS News y el Atlantic Council, y después usó la primera para alojar un formulario falso de invitación de invitados. El investigador de Iru Cristian Molina escribió que la firma evalúa «con alta confianza que la campaña se construyó para llegar a fellows de think tanks, antiguos funcionarios y expertos externos a los que los medios piden comentario», y que ambos anzuelos se centraron en invitaciones a invitados. CBS News, el Atlantic Council y la RAND Corporation confirmaron que no tienen relación con la campaña, según la firma.

El nombre RandApp viene de un archivo que los sitios falsos sirven a los Mac. No es una elección al azar: los investigadores y los fellows de política usan Mac de forma intensa, y el software de vigilancia en macOS es menos común que en Windows, así que la expectativa de riesgo del objetivo es menor.

### La cronología: la infraestructura sigue el calendario de la guerra

La parte más importante del informe son sus fechas. El registro de los dominios de la campaña empezó el 17 de febrero, poco antes de que comenzaran los ataques estadounidenses e israelíes contra Irán, y continuó hasta finales de julio. Hubo más actividad el 20 de mayo, mientras un bloqueo naval estadounidense de los puertos iraníes y un alto el fuego estaban ambos en vigor. VirusTotal vio por primera vez una compilación de RandApp el 5 de julio, tres días antes de que el alto el fuego se rompiera. Molina escribió que «la infraestructura de la campaña sigue el calendario de la guerra».

Esa frase es el análisis. Una campaña criminal ordinaria elige objetivos por dinero; una campaña de espionaje atada a un servicio de inteligencia los elige por la necesidad de ese servicio en un momento político concreto. Registrar dominios antes de los ataques implica preparación, y construir en julio implica que alguien quería acceso a expertos en el momento en que su opinión se volvía valiosa. El patrón no prueba quién está detrás, pero explica por qué esto merece más seriedad que un incidente de phishing ordinario.

### Por qué «pega este comando» es peor que «haz clic en este enlace»

La técnica usada aquí se conoce como ClickFix, o «pega para arreglar». La página de reserva de invitados no pide una contraseña. Pide algo que parece técnico y necesario: abre Terminal, o el cuadro Ejecutar de Windows, y pega el siguiente comando para confirmar la reserva o habilitar la reunión. Lo que ocurre después es que el comando descarga la puerta trasera y la ejecuta con los privilegios del propio usuario.

Este método salta buena parte de la protección construida alrededor de los enlaces: no se descarga ningún archivo con un clic, no aparece aviso del navegador, no se escanea ningún adjunto. El comando le parece al usuario un paso técnico legítimo, y por eso funciona. El consejo de Iru es explícito: los equipos de seguridad de think tanks, organizaciones de política y medios que trabajan sobre la política hacia Irán deberían tratar cualquier página de reunión o de reserva de invitados que pida pegar un comando en Terminal o en Ejecutar como maliciosa.

La campaña, tal como se describe, apunta a un entorno de habla inglesa, pero el modelo se copia directamente al árabe. Centros de investigación en Beirut, Amán, Doha y El Cairo, periodistas que cubren Irán y la región, y antiguos funcionarios que aparecen en televisión reciben invitaciones a entrevistas y formularios de inscripción. Lo que los separa del objetivo estadounidense es el idioma, no la lógica.

En esta región hay una capa extra: muchas de estas instituciones trabajan con presupuestos pequeños, sin equipo de seguridad dedicado, con dispositivos compartidos y con investigadores que usan cuentas personales para el trabajo. Eso hace el anzuelo más eficaz, porque quien recibe la invitación es también quien decide si el enlace es seguro.

Cuatro medidas sirven a un centro de investigación pequeño igual que a una institución grande. Primero, una regla escrita de que cualquier invitación de invitado o de reunión se verifica por un canal conocido de antemano, no por el enlace mismo: el teléfono del coordinador, el sitio oficial de la organización, una dirección de correo conocida. Segundo, prohibir pegar comandos como política, y formar a los investigadores en que cualquier página que pida un comando en la terminal es un ataque. Tercero, separar los dispositivos de trabajo sensible de la navegación diaria, y correr protección en Mac igual que en Windows. Cuarto, vigilar dominios sospechosos con nombres de medios y think tanks, porque registrarlos con semanas de antelación es lo que hace posible el anzuelo.

Aquí no se vulneró ningún servidor ni hubo robo masivo de contraseñas; la profesión de la víctima se usó como arma. Quien está acostumbrado a que le inviten a comentar no encontrará extraña otra invitación. La defensa en este tipo de ataque no viene de un cortafuegos sino de una costumbre: verificar por un canal conocido antes de cualquier clic o pegado. Quien crea que el peligro empieza cuando ve un archivo raro debería saber que hoy empieza cuando ve una invitación que parece normal.

Más en este sitio: la Protección Avanzada de Google, las cámaras de Apple Home y el Galaxy S26 Defence.

También en árabe: النسخة العربية · y en inglés: English version.
