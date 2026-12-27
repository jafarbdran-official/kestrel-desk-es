---
title: "WhatsApp en iPhone: una cuenta que envía mensajes en tu nombre, una lista de dispositivos vinculados limpia y ningún aviso"
date: "2026-12-27"
category: "Vulnerabilidades"
slug: "whatsapp-zero-click-ios16"
summary: "En unos pocos días de mayo de 2026, varias personas en Italia empezaron a recibir mensajes de conocidos que les preguntaban: ¿por qué me pides una transferencia bancaria? La pregunta era pertinente, porque los mensajes salían de sus números, de sus propias cuentas de WhatsApp, y ellos no habían escrito nada. Lo más extraño es que al abrir la sección de dispositivos vinculados de la aplicación no e"
cover: "/assets/covers/whatsapp-zero-click-ios16.webp"
tags: ["WhatsApp", "iPhone", "cero clics", "Apple", "seguridad de teléfonos", "fraude financiero"]
---

En unos pocos días de mayo de 2026, varias personas en Italia empezaron a recibir mensajes de conocidos que les preguntaban: ¿por qué me pides una transferencia bancaria? La pregunta era pertinente, porque los mensajes salían de sus números, de sus propias cuentas de WhatsApp, y ellos no habían escrito nada. Lo más extraño es que al abrir la sección de dispositivos vinculados de la aplicación no encontraban ningún aparato desconocido, ni una sesión nueva, ni rastro de quien había entrado. Una cuenta que funciona desde otro lugar y una pantalla que dice que todo es normal.

Esos casos llegaron a Forenser, la empresa italiana de informática forense, que publicó su análisis el 22 de mayo de 2026, y después fueron recogidos por organismos nacionales de respuesta: el centro nacional de ciberseguridad de España publicó un análisis el 28 de agosto de 2026, una agencia tailandesa emitió una advertencia el 26 de mayo de 2026, y medios especializados en el seguimiento de vulnerabilidades siguieron el caso.

### Lo que encontró la investigación

Forenser reunió casos similares hasta un punto llamativo. Todos eran iPhone, del 8 al 14, incluidos X, XR, XS, 11, SE, 12 y 13, y todos con alguna versión de iOS 16. Los atacantes escribieron solo a contactos recientes, es decir a quienes el titular había hablado en el periodo anterior, y no llegaron a conversaciones antiguas ni archivadas. Pidieron transferencias bancarias. Y ninguno de los titulares relató haber hecho algo que permitiera el acceso: ni un código escaneado, ni un código de verificación compartido, ni un dispositivo emparejado.

Eso es lo que separa el caso de la técnica conocida como emparejamiento fantasma, en la que el atacante convence a la víctima de escanear un código o de enviar un código de verificación. Aquí no hay acción de la víctima en absoluto, y por eso el análisis concluyó que era un ataque de cero clics, es decir que la explotación ocurre antes de que el usuario vea algo que pueda rechazar.

La prueba técnica vino de los registros del sistema en una copia forense de uno de los aparatos. Los analistas encontraron en los registros de WhatsApp una secuencia continua de eventos de resincronización, como si la aplicación renegociara su sesión con los servidores de WhatsApp una y otra vez. No es un comportamiento normal, es el rastro de dos extremos que compiten por la misma sesión, el teléfono de su dueño y otra sesión que intenta mantenerse abierta. Junto a eso aparecieron errores relacionados con el procesamiento de imágenes, un detalle que llevaría a la primera vulnerabilidad.

### La cadena en la que se basa la hipótesis

La investigación vinculó los casos a una cadena de dos vulnerabilidades conocidas, ambas corregidas en 2025, aunque los aparatos que quedaron en una versión antigua de iOS 16 siguieron expuestos.

La primera es de Apple, conocida como CVE-2025-43300, un error de escritura fuera de los límites de memoria dentro del componente ImageIO encargado de procesar imágenes, es decir que una imagen construida con cuidado puede corromper la memoria del aparato. Apple dijo en su aviso que tenía conocimiento de un informe según el cual el problema podría haberse explotado en un ataque muy sofisticado contra personas concretas. Se corrigió en actualizaciones de agosto y septiembre de 2025, incluida una versión para aparatos antiguos que no pueden pasar a versiones más recientes del sistema.

La segunda es de WhatsApp, conocida como CVE-2025-55177, que el aviso de WhatsApp describe como una autorización incompleta de los mensajes de sincronización de dispositivos vinculados en la aplicación para iPhone anterior a la versión 2.25.21.73, y anterior a la 2.25.21.78 en la aplicación de empresa y en la de Mac, y que podría haber permitido a un usuario sin relación con la cuenta provocar el procesamiento de contenido desde una dirección elegida por el atacante en el aparato objetivo. WhatsApp añade que estima que esta vulnerabilidad, combinada con una vulnerabilidad a nivel de sistema operativo en plataformas Apple, podría haberse explotado en un ataque sofisticado contra usuarios concretos.

Lean las dos frases juntas: una falla que empuja al aparato a procesar contenido y una falla en el procesamiento de imágenes que se convierte en corrupción de memoria. Eso es lo que significa cadena en esta clase de ataques, donde una sola falla no basta y se combinan dos para superar un paso que antes protegía al usuario.

### Por qué no apareció un aparato desconocido

Este es el punto que confunde a la víctima y facilita negar el incidente. La sección de dispositivos vinculados está hecha para mostrar sesiones emparejadas de forma conocida, y aquí la sesión no se registró como dispositivo vinculado en el sentido habitual, apareció en los registros como una competencia por la misma sesión. Por eso la ausencia de un aparato desconocido no es prueba de inocencia, es parte de cómo funciona el ataque, y la lección práctica es que la ausencia de rastro no es seguridad.

### Quién está realmente expuesto

El primero expuesto es quien tiene un iPhone del 8 al 14 con iOS 16 y no ha actualizado ni el sistema ni la aplicación. No es un grupo pequeño: aparatos como el iPhone 8 y el iPhone X no pueden pasar a versiones más recientes del sistema de Apple y se quedan en la rama 16, que es exactamente por lo que Apple publicó una actualización para esa rama en septiembre de 2025. Un aparato viejo no es solo un aparato lento, es uno que deja de recibir correcciones salvo que su dueño decida instalarlas.

El segundo grupo es quien cree que esto es asunto de Italia. Los casos se registraron en Italia porque una empresa italiana de investigación es la que los reunió, no porque el ataque sea italiano. Las vulnerabilidades eran conocidas en todo el mundo, y la situación de los aparatos antiguos en la región árabe no es distinta de la de cualquier otro lugar.

Quienes no están expuestos en el mismo sentido son los usuarios de un iPhone reciente con sistema y aplicación actualizados, y los usuarios de Android, porque la cadena descrita afecta a la plataforma de Apple y a la aplicación en ella. Eso no hace a Android seguro frente a todo, solo que este ataque concreto no le aplica.

### Lo que hace el usuario hoy

Primero y sobre todo, actualizar el sistema y la aplicación. Actualizar WhatsApp solo no basta si la primera falla está en el sistema, y actualizar el sistema solo no basta si la segunda está en la aplicación, y por eso se repite el consejo de actualizar ambos.

Segundo, activar la verificación en dos pasos con un PIN dentro de WhatsApp. No impide este tipo de explotación, pero impide la consecuencia más peligrosa después: que el número se vuelva a registrar en otro aparato.

Tercero, bloquear conversaciones. El equipo de Forenser observó que las conversaciones bloqueadas no pudieron ser leídas por el atacante ni escritas a sus dueños, y eso basta para bloquear las que llevan información sensible o de trabajo.

Cuarto, expulsar la sesión no autorizada. Forenser dice que lo que pareció eficaz en los casos que examinó fue actualizar la aplicación o instalarla en un aparato nuevo con una autenticación nueva. Por esa puerta entra la medida que circula entre la gente: iniciar sesión en la cuenta desde un teléfono Android y luego volver al iPhone, que en esencia es una autenticación nueva en otro aparato. Lo importante es decirlo con claridad: WhatsApp no ha publicado esta medida como solución confirmada, y la fuente que la describe es una investigación forense sobre un número limitado de casos, así que se recomienda como precaución y no como garantía, mientras que actualizar el sistema y la aplicación sigue siendo la medida confirmada.

Quinto, avisar a los contactos. La víctima normalmente no sabe quién recibió los mensajes, y lo mejor que puede hacer es un mensaje claro: si os llega un mensaje de mi número pidiendo dinero, no es mío.

Sexto, para quien recibe la petición: cualquier petición de transferencia por WhatsApp se verifica con una llamada telefónica directa, no respondiendo en la misma conversación, porque la respuesta puede leerla el atacante sin que llegue al titular. Ese punto solo evita mucho daño, porque toda la cadena termina en una transferencia.

### Lo que sigue siendo desconocido

Hay tres cosas que las fuentes disponibles no pueden resolver. La primera, que WhatsApp no ha emitido un comunicado que confirme que los casos de mayo de 2026 son la misma cadena corregida en 2025, y el vínculo es por ahora una hipótesis técnica construida por una investigación forense y asumida por un centro nacional de respuesta, no una confirmación de la empresa. La segunda, que no se ha identificado a quien está detrás del ataque y no hay atribución oficial. La tercera, que lo ocurrido después de la entrada no está documentado del todo: si se limitó a las conversaciones recientes, si se leyeron mensajes que nunca se escribieron y si quedó algún rastro tras la actualización.

En 2025, cuando se corrigió la falla, WhatsApp dijo haber notificado a menos de doscientos usuarios que creía podrían haber sido afectados, y Apple dijo que la explotación era sofisticada y estaba dirigida a personas concretas. Eso sitúa el ataque en la categoría de la selección y no de la difusión amplia, una distinción que importa al lector común: no todo usuario es un objetivo, pero todo usuario puede cerrar la puerta con una actualización que cuesta minutos.
