---
title: "Corea del Sur: 80.000 usuarios en dos webs públicas de empleo, y el fallo fue un salto de autenticación"
date: "2026-12-28"
category: "Filtraciones de datos"
slug: "korea-hrd-authentication-bypass"
summary: "El Servicio de Desarrollo de Recursos Humanos de Corea, organismo dependiente del Ministerio de Trabajo, anunció el 20 de diciembre que los datos de 80.839 usuarios de sus webs de Estándares Nacionales de Competencia y Banco de Competencias Laborales se habían filtrado tras un ataque externo a los dos sitios."
cover: "/assets/covers/korea-hrd-authentication-bypass.webp"
tags: ["Tecnología", "Filtraciones de datos"]
---

El detalle técnico del comunicado es lo más importante: el 18 de diciembre, hacia las 9:42 de la mañana, el organismo detectó indicios de un intento externo de acceder a datos personales de usuarios «sin pasar por los procedimientos normales de autenticación». El problema no fue una contraseña robada, sino una ruta del sistema que permite leer datos sin preguntar al lector quién es. El organismo bloqueó la ruta anómala de inmediato, lo comunicó a las autoridades competentes, creó un centro de respuesta de emergencia y avisó a los afectados por mensaje de texto y correo el 20 de diciembre.

Eso significa que es el tipo de fallo que no deja rastro en los registros de acceso de usuarios, porque el usuario nunca formó parte de la operación. Por eso detectarlo depende de vigilar patrones, no de una queja de usuario ni de una alerta por contraseña filtrada.

¿Quién está realmente expuesto? No quien perdió su contraseña, sino quien apareció en una lista. Los nueve campos no contienen un número secreto, pero bastan para construir una imagen completa de una persona: nombre, edad, sexo, dirección, teléfono y puesto de trabajo. Ese último campo es el más peligroso en este contexto, porque estas dos webs existen para quienes buscan empleo y para quienes tienen certificados profesionales. La filtración no dice «esta es una persona», dice «esta persona busca trabajo y trabaja ahora en tal sitio».

Vale la pena saber por qué importan estas webs: los Estándares Nacionales de Competencia son un marco que las instituciones públicas usan al contratar, y el Banco de Competencias reúne certificados, cursos y el historial de formación de una persona. El expediente no es solo una identificación personal; es un historial profesional completo que puede usarse para suplantar una titulación o para afirmar que alguien tiene un certificado que nunca obtuvo.

Este tipo de datos es más peligroso en un contexto laboral que una contraseña, porque toca lo que su dueño ya no puede ocultar: quien buscaba trabajo en silencio, sin que su empleador lo supiera, ha quedado expuesto; y quien ocupa un puesto público concreto tiene ahora su nombre y su cargo al alcance de quien quiera suplantarlo o construir un mensaje de phishing convincente.

La decisión que necesita un responsable técnico de un organismo público empieza en un punto: la autenticación no es la pantalla de acceso. Primero: inventariar cada ruta que devuelve datos personales y preguntar de cada una si verifica quién pregunta o confía en que el enlace es desconocido. Segundo: vigilar las peticiones que llegan sin sesión autenticada, porque su aumento o su repetición con un mismo patrón es una señal que no se lee en los registros de acceso. Tercero: reducir los campos que devuelve cada ruta a lo que la pantalla necesita, porque un campo que no se devuelve no se roba. Cuarto: el momento del aviso, y el organismo lo hizo bien al avisar en dos días, porque la rapidez es la diferencia entre un usuario preparado para un mensaje sospechoso y uno que lo abre.

Una distinción importa: los datos filtrados no son credenciales y no bastan por sí solos para tomar una cuenta. Pero sí bastan para construir un mensaje que parezca del organismo y pida «completar tu perfil profesional» o «actualizar tu certificado». El organismo dijo que avisó a todos por texto y correo, lo que significa que cualquier mensaje posterior que pida algo más no es suyo.

Un usuario afectado puede hacer hoy una cosa útil: esperar un mensaje que nombre su puesto con precisión. Un mensaje que conoce tu cargo actual y te pide «actualizar tu certificado» o «completar tu expediente» es el que hay que detener, no el que se abre rápido porque parece familiar. Un organismo que avisó por texto y correo no necesita ningún otro canal después.

El contexto que convierte esto en un patrón: dos webs públicas de un país, en una semana, atacadas de dos formas distintas, una por borradores de solicitudes nunca presentadas y otra por una ruta de lectura sin autenticación. Ambas comparten una causa: una capa de interfaz que devuelve más datos de los que necesita, con más confianza de la que merece.

Y hay que decir lo que el comunicado no dice: nada sobre quién atacó, nada sobre cuánto tiempo estuvo, nada sobre cuántos intentos previos fallaron y nada sobre cuánto tiempo llevaba abierta la ruta antes del 18 de diciembre. El organismo dice que sigue investigando si hay daños adicionales.

La lección práctica para quien construye hoy un servicio público: toda ruta que devuelve datos personales debe responder dos preguntas antes de salir, quién eres y por qué necesitas este campo. Una ruta que responde a la primera con «nadie» es una vulnerabilidad que aún no se ha encontrado.
