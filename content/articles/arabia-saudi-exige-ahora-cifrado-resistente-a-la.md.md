---
title: "Arabia Saudí exige ahora cifrado resistente a la computación cuántica: qué significa eliminar P-256"
date: "2026-12-18"
category: "Privacidad"
slug: "arabia-saudi-exige-ahora-cifrado-resistente-a-la"
summary: "El 13 de diciembre la Autoridad Nacional de Ciberseguridad de Arabia Saudí publicó una versión actualizada de sus Estándares Nacionales de Criptografía, un documento de 52 páginas que sustituye a la edición de 2020 y fija los requisitos mínimos de cifrado que las entidades nacionales deben cumplir para fines civiles y comerciales. El documento no es un aviso sobre una vulnerabilidad ni un informe de incidente."
cover: "/assets/covers/arabia-saudi-exige-ahora-cifrado-resistente-a-la.webp"
tags: ["Tecnología", "Privacidad"]
---

El 13 de diciembre la Autoridad Nacional de Ciberseguridad de Arabia Saudí publicó una versión actualizada de sus Estándares Nacionales de Criptografía, un documento de 52 páginas que sustituye a la edición de 2020 y fija los requisitos mínimos de cifrado que las entidades nacionales deben cumplir para fines civiles y comerciales. El documento no es un aviso sobre una vulnerabilidad ni un informe de incidente. Cambia la regla misma: el cifrado resistente a la computación cuántica es ahora un requisito, no una opción futura.

El mismo día, Egipto anunció su primera estrategia nacional de tecnología cuántica para 2027-2030, con el objetivo de operar al menos el 30 por ciento de los sistemas designados de gobierno e infraestructura crítica con cifrado resistente a la cuántica para finales de 2030, con una transición más amplia hasta 2035. Juntos, los dos movimientos muestran que la región empieza a tratar la computación cuántica como un asunto regulatorio y de compras, no como un tema de conferencia.

Cuatro cambios merecen explicación, porque cada uno crea trabajo de ingeniería y no una actualización de software.

Primero, el cifrado resistente a la cuántica es obligatorio. Todo cifrado debe ser seguro frente a computadoras cuánticas, usando uno de tres enfoques: algoritmos post-cuánticos, claves precompartidas o distribución cuántica de claves. De forma crucial, los algoritmos nuevos deben combinarse con algoritmos clásicos aprobados en un diseño híbrido; no pueden simplemente sustituirlos.

Segundo, se eliminan curvas de uso extendido. Los estándares borran las curvas de 256 bits, incluidas P-256 y Curve25519, entre las más usadas hoy en internet y en aplicaciones, y el mínimo pasa a curvas de 384 bits.

Tercero, los algoritmos heredados sobreviven solo por compatibilidad. Algunos algoritmos antiguos se mantienen para funcionar con sistemas existentes, el documento dice que se retirarán en versiones próximas, y el nivel avanzado no los acepta.

Cuarto, la distribución cuántica de claves recibe requisitos por primera vez: cumplimiento de estándares internacionales reconocidos, despliegue híbrido con algoritmos post-cuánticos, un mecanismo de validación independiente y monitoreo continuo para detectar interferencias en el canal. Todos los certificados digitales deben firmarse con algoritmos resistentes a la cuántica, con validez máxima de dos años para certificados finales en el nivel básico y de un año en el avanzado.

La razón de que esto sea urgente y no académico es lo que la industria llama cosechar ahora, descifrar después. Un atacante capaz de interceptar tráfico cifrado hoy no necesita romperlo hoy; puede guardarlo hasta que las computadoras cuánticas puedan. Los datos que se conservan años son los expuestos: historiales médicos, archivos de identidad, secretos de Estado, registros de infraestructura, contratos que siguen confidenciales una década. Si la vida del secreto es más larga que la vida de la protección, retrasarse no es una opción.

Para ser claros: las computadoras cuánticas que rompen el cifrado actual a escala todavía no existen. Pero los estándares de los nuevos algoritmos se publicaron en 2024, y migrar lleva años porque el cifrado no es un programa. Es una capa presente en todo: conexiones web, redes privadas, certificados, dispositivos de firma, tarjetas de identidad, dispositivos del internet de las cosas y firma de código.

### Qué significa borrar P-256 y 25519 en la práctica

Esas dos curvas son la columna vertebral de las comunicaciones seguras hoy. Cuando un estándar nacional las elimina, lo afectado no es un sitio web sino todo lo que depende de ellas: redes privadas virtuales, autenticación entre servicios, identidad de dispositivos, certificados internos, aplicaciones que llaman a sus servidores. Pasar a curvas de 384 bits significa certificados más grandes, más cálculo y posiblemente problemas de rendimiento en dispositivos pequeños y en tamaños de paquete.

Por eso los estándares eligieron el diseño híbrido en lugar de la sustitución directa: correr el algoritmo clásico y el post-cuántico juntos para que el sistema no se derrumbe si uno se rompe. El precio es ingeniería: claves mayores, certificados más largos, más tiempo de proceso y pruebas de compatibilidad con sistemas viejos. El beneficio es que la migración se vuelve gradual y corregible, en vez de un solo día en que los servicios se rompen.

### Vidas de certificado más cortas obligan a automatizar

Reducir la validez de los certificados finales a dos años en el nivel básico y uno en el avanzado no es una línea técnica menor. Los certificados gestionados a mano siempre caducan en el peor momento, y muchos incidentes grandes de los últimos años fueron causados por un certificado caducado y no por una intrusión. Vidas más cortas obligan a cada organización a automatizar la emisión, la renovación y el monitoreo. Quien no lo haga pagará en caídas.

### Dos instrumentos distintos: regulación saudí, estrategia egipcia

Arabia Saudí usó regulación vinculante: estándares que las entidades nacionales deben seguir, con dos niveles, un básico equivalente a 128 bits y un avanzado equivalente a 256, y cada entidad elige según la sensibilidad de sus datos. Egipto usó estrategia y compras: metas con plazos, una evaluación nacional de riesgo cuántico en el primer año, una hoja de ruta y un archivo de algoritmos aprobados, y un inventario de cifrado en al menos el 80 por ciento de las entidades de gobierno e instituciones estratégicas para el final del tercer año. Lo más importante: el lado egipcio incluye una condición de compra: las futuras adquisiciones TIC del gobierno exigirán agilidad criptográfica, la capacidad de cambiar el cifrado sin reconstruir el sistema, rutas de transición aprobadas y actualizaciones seguras, diseñadas desde el inicio para el 75 por ciento de los nuevos sistemas y compras estratégicos del gobierno.

Juntos, los dos cambian la relación entre un organismo público y su proveedor. La pregunta ya no es «¿usa tu sistema cifrado fuerte?» sino «¿puedes cambiar el cifrado de tu sistema dentro de dos años sin reemplazarlo?». Un proveedor que construyó sobre un solo algoritmo fijado en el producto se convierte en un problema para la entidad que lo compró.

Cinco pasos, los mismos en Riad, El Cairo, Dubái y Amán. Primero, inventariar el cifrado en la práctica: algoritmos, curvas, claves y certificados en cada sistema y aplicación, porque la mayoría de las organizaciones no sabe lo que tiene. Segundo, clasificar los datos por vida útil: un secreto que dura veinte años necesita otra protección que una sesión de navegación. Tercero, empezar por los sistemas que usan las curvas eliminadas, porque están más cerca del incumplimiento. Cuarto, probar el rendimiento antes de desplegar, porque las claves mayores muestran sus problemas en dispositivos pequeños y redes estrechas. Quinto, escribir la agilidad criptográfica en cada contrato nuevo, porque la migración real ocurre en el contrato, no en el anuncio.

La lección regional es que la computación cuántica ya no es tema de laboratorio universitario. Es una cláusula en estándares vinculantes y una línea en licitaciones públicas. Una organización que espere a que las computadoras cuánticas estén listas tendrá contratos firmados sobre algoritmos que no puede cambiar, y pagará todo el coste de la migración de una vez.

Más en este sitio: la Protección Avanzada de Google, la página falsa de reserva de invitados y la oleada de The Gentlemen.

También en árabe: النسخة العربية · y en inglés: English version.
