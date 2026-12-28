---
title: "La vulnerabilidad «NemesIIS»: servidores Windows comprometidos con una sola petición horas después del parche"
date: "2026-12-10"
category: "Vulnerabilidades"
slug: "nemesiis-aspnet-iis-critical-flaw"
summary: "Lea este artículo en árabe: versión árabe de este informe…"
cover: "/assets/covers/nemesiis-aspnet-iis-critical-flaw.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

La Agencia de Seguridad de Infraestructuras y Ciberseguridad de Estados Unidos (CISA) emitió el 10 de diciembre una alerta urgente en la que pide a las organizaciones que parcheen una vulnerabilidad crítica en servidores Windows que ejecutan sitios antiguos basados en ASP.NET, después de que se observara su explotación real en ataques que comenzaron en las mismas horas en que Microsoft publicó su actualización de seguridad el 8 de diciembre. La falla lleva el número CVE-2026-142748, se llama «NemesIIS» y su gravedad se clasifica en 9,8 sobre 10.

La descripción técnica breve es que el atacante no necesita contraseña, ni cuenta, ni interacción del usuario: una sola petición HTTP cuidadosamente diseñada basta para ejecutar código en el servidor con los permisos de la aplicación web. Eso significa que cualquier servidor con Windows Server y ASP.NET clásico activado puede estar expuesto, incluso si solo aloja una página por defecto.

### Por qué es tan grave

El peligro no viene de una aplicación concreta sino de una capa compartida: la falla está en la canalización de compilación dinámica dentro del propio ASP.NET, el componente que convierte las páginas web en código ejecutable. Por eso cualquier aplicación que dependa de esa capa queda expuesta, incluidos productos muy extendidos como Exchange con Outlook en la web, SharePoint, el portal RD Web Access para escritorio remoto, los servidores de actualización de Windows (WSUS) y las pasarelas de Citrix.

Palo Alto Networks estimó, en un análisis publicado por su unidad Unit 42, que el escaneo que realizó en la semana previa al parche, entre el 2 y el 8 de diciembre, detectó más de 1,2 millones de instancias de ASP.NET expuestas a internet repartidas en unos 869.000 direcciones IP, y que más del 90 por ciento de ellas corrían el servicio IIS de Microsoft. Esas cifras no significan que todos esos servidores estén comprometidos, pero sí que la superficie potencial de daño es enorme.

### Cómo funciona

La vulnerabilidad es una cadena de tres fallas lógicas en IIS y ASP.NET, según los análisis publicados por las empresas de seguridad. Empieza con una ruta en la dirección que supera los 259 caracteres y contiene segmentos con varios puntos, lo que empuja la comprobación de ruta antigua del marco .NET hacia una rutina de reserva que no impide salir de la carpeta del sitio hacia archivos de sistema dentro de Windows. Después se usa un identificador de sesión sin cookies junto con una secuencia de dos puntos para crear un desajuste de punteros dentro de un módulo de filtro de IIS, con lo que la interpretación de IIS y la de ASP.NET sobre dónde acaba la ruta y empieza la consulta dejan de coincidir. Y por último se introducen de contrabando comillas y separadores de línea codificados en Unicode en el compilador de ASP.NET, que construye código VB.NET y lo ejecuta dentro del proceso de trabajo de IIS con los permisos de la cuenta del grupo de aplicaciones.

La ironía práctica es que el éxito del ataque no aparece necesariamente en los registros del servidor: el servidor puede devolver un código de error 500 o 404 y aun así la ejecución haber ocurrido. Por eso las empresas de análisis advirtieron contra tomar el código de error como prueba de que el servidor está protegido.

### Qué ocurrió después del parche

Microsoft publicó la actualización el 8 de diciembre y dijo en su aviso que no había observado explotación en el momento de la publicación, pero que la consideraba probable. Horas después, el servicio GreyNoise detectó intentos de explotación reales, y el 9 de diciembre CISA añadió la falla a su catálogo de vulnerabilidades explotadas conocidas y fijó para las agencias federales civiles una fecha límite de parcheo el 12 de diciembre.

La empresa Huntress detectó una escalada rápida de la explotación: 532 servidores afectados hasta las 16:37 del 9 de diciembre, luego 1.579 servidores en unas 1.437 organizaciones hasta las 21:00, y después 2.261 hosts hasta las 02:30 del 10 de diciembre. La empresa dice que la mayoría de los servidores comprometidos solo fueron sondeados, con atacantes ejecutando comandos de reconocimiento simples como el nombre de usuario, el nombre del equipo y la configuración de red, y que una minoría registró actividad posterior: webshells, intentos de robo de credenciales, minería de criptomonedas y programas maliciosos.

Lo más grave que observaron los analistas es el robo de la clave de máquina (machineKey) de ASP.NET en algunos casos, ya que se carga un archivo pequeño en la memoria del servicio IIS sin escribirlo en el disco y se extrae la clave que protege el «ViewState». Eso significa que parchear el servidor por sí solo puede no ser suficiente, porque quien tiene la clave podría volver al entorno mediante peticiones que parecen legítimas.

### Qué hacer ahora

El primer paso es instalar las actualizaciones de .NET Framework publicadas el 8 de diciembre y reiniciar el servidor. El énfasis en reiniciar es deliberado: los componentes afectados permanecen en memoria hasta que se reinicia el sistema, y no basta con que una herramienta de gestión de parches muestre la actualización como «instalada» mientras el reinicio está pendiente. La prioridad son los servidores conectados a internet en los puertos 443 y 80, y después los servidores internos para impedir el movimiento lateral.

Tras la instalación hay que rotar las claves de máquina de ASP.NET y luego reiniciar IIS o el servidor para aplicar el cambio, lo que CISA y las empresas de análisis describen como la mejor medida de remediación para los entornos que puedan haber sido afectados. Y si el parcheo inmediato no es posible, las reglas de cortafuegos de aplicaciones web (WAF) se usan solo como medida temporal, no como sustituto de la actualización.

A eso se añade la búsqueda en los registros de señales de explotación: rutas largas con segmentos de varios puntos, identificadores de sesión sin cookies, delimitadores Unicode codificados y llamadas inesperadas al compilador vbc.exe desde dentro del proceso de trabajo w3wp.exe. Esta última señal es precisamente lo que buscan los investigadores en el propio servidor.

Y hay un detalle que debe conocer quien administra sistemas antiguos: la empresa de seguridad Kudelski publicó que Microsoft no incluyó una actualización para Windows Server 2012 y 2012 R2, lo que significa tratarlos como sistemas afectados sin parche disponible y pasar a un servidor más reciente o aislar el servicio.

### El contexto más amplio

Esta falla llega en una semana cargada de advertencias de seguridad: la Agencia de Seguridad Nacional de Estados Unidos pidió el 2 de diciembre acelerar el paso a la criptografía resistente a la computación cuántica, después de que Anthropic y OpenAI revelaran hallazgos sobre debilidades en algunos sistemas de cifrado usados hoy. Los dos asuntos son técnicamente distintos, pero el mensaje es el mismo: la infraestructura de la que depende internet se parchea más despacio de lo que se explota.

### Mi opinión

Creo que la noticia real de esta vulnerabilidad no es la cifra de gravedad 9,8, sino la diferencia temporal: una actualización publicada el día 8, explotación registrada ese mismo día y una fecha límite federal cuatro días después. Esa diferencia se ha convertido en la nueva norma, y a las organizaciones no les queda tiempo para probar las actualizaciones por etapas como hacían hace años.

Y lo más importante, en mi opinión, es que la falla vive en un componente que muchas organizaciones no saben que tienen funcionando. Una aplicación antigua construida hace diez años, o un portal de correo que ya nadie recuerda quién instaló, basta para ser un punto de entrada. Lo que más me preocupa en nuestra región es que muchos de estos sistemas se administran sin un registro claro de lo que corre en ellos, así que se quedan sin parchear no por negligencia sino porque nadie sabe que existen.

Y aconsejo a los responsables dos cosas simples antes de que acabe la semana: inventariar todo lo que corre sobre IIS en su red, y actualizar primero lo que mira a internet. Ese inventario les sirve para esta falla y para toda falla futura, y cuesta menos que cualquier herramienta de protección que compren después.

Traducción automática del original árabe; no revisada por un editor humano. La edición árabe es la versión de referencia.
